# 08. iOS 16.7.16（20H392）移植评估

本文基于 2026-12-23 的 `adreno750` 分支（`5254fc6`，v0.2.2-alpha）与 Xcode 27.1 / iPhoneOS 27.1 SDK 交叉编译产物（run `51298989279`）。

## 1. 当前产物与最低系统版本

| 产物 | 大小 | 最低 OS | 链接 SDK |
|---|---|---|---|
| `addons/NativeAdrenoMetal.bundle/NativeAdrenoMetal` | 999,952 B | 27.0.0 | 27.1.0 |
| `libsnapmetal.dylib` | 3,760,176 B | 27.0.0 | 27.1.0 |
| `libhouji_display.dylib` | 110,032 B | 27.0.0 | 27.1.0 |
| `snapmetal-probe` | 157,536 B | 27.0.0 | 27.1.0 |

全部是 `arm64e`，`LC_BUILD_VERSION` minos=27.0，当前**不能直接装入 iOS 16.7.16**。需要把编译目标改为 `arm64e-apple-ios16.0`（或 16.7），并且 bundle 源码里按 iOS 27 SDK 声明的 `MTLDevice`/协议必须改成 iOS 16 SDK 能编过的集合。

## 2. 编译层：SDK 差异（代码改哪些）

以下为 `src/ios/snapmetal_metal_bundle.mm` 中引用、但在 iPhoneOS 16.x SDK 中**不存在**（或签名不同）的类/枚举/协议成员：

| 类别 | 出现次数 | 处理建议 |
|---|---|---|
| `MTL4*`（`MTL4BinaryFunction`、`MTL4RenderPipelineBinaryFunctionsDescriptor`、`MTL4PipelineDescriptor`、`MTL4RenderPipelineDescriptor`、`MTL4TileRenderPipelineDescriptor`、`SnapMTL4BufferRange` 等） | 19 | 用 `#if __IPHONE_OS_VERSION_MAX_ALLOWED >= 260000`（或按 SDK 版本宏）包住；iOS 16 下走返回 nil/空实现的 fallback |
| `MTLResidencySet`（iOS 18+） | 69 | 同上：类声明、`addResidencySet:`、`residencySets` 等全部条件编译；iOS 16 根本不调用 |
| `MTLFunctionHandle` / `MTLFunctionHandleType`（iOS 17+） | 59 | 条件编译；iOS 16 不需要 |
| `MTLBinaryArchive` 的 iOS 17+ 新方法、`MTLDynamicLibrary` 的部分方法 | 42 | 逐方法用 `respondsToSelector:` 或 SDK 宏裁剪 |
| `MTLCounterSampleBuffer` 的新增字段（`MTLCounterResultStageUtilization` 等） | 26 | 现有 `static_assert` 在 iOS16 SDK 上大概率还能过（结构体 5.x 就有），需验证 |
| `SnapMTLTexture -minLOD`、`SnapMTLComputePipeline -forwardProgressUsage` / `-recommendedPersistentThreadgroupsPerGridForThreadsPerThreadgroup:` | — | 本轮为 Xcode 27.1 SDK 新增，**iOS 16 不需要**，用 `#if` 包住即可 |
| `MTLDevice` 私有 SPI：`_MTLDevice`、`initLimits`/`initFeatureQueries`、`MTLDeviceSPI` | 多 | iOS 27 的 `_limits` 65 字段布局与 iOS 16 不同（iOS 16 少很多字段）。`populate_device_limits()` 用运行时 type-encoding 遍历（不是硬编码偏移），**部分自适应**，但 iOS 16 下 `_MTLDevice` 可能根本没有 `_limits` 这个 ivar → 需运行时检测后跳过 |
| `MTLTextureLayout` 私有协议 + `objc_getProtocol` 注入 | — | iOS 16 `Metal.framework` 中是否存在同名私有协议需在真机/模拟器上验证；若没有，`snapmetal_metal_bundle.mm` 的相关 `class_addProtocol` 是安全 no-op |
| `newLibraryWithStitchedDescriptor:error:`（iOS 26+） | 4 | iOS 16 没有 → 条件编译 |

编译层可行路径：**不改核心算法**，只在 `snapmetal_metal_bundle.mm` 用 `#if defined(__IPHONE_OS_VERSION_MAX_ALLOWED) && __IPHONE_OS_VERSION_MAX_ALLOWED >= ...` 包住 iOS 17+ 的 API，加 SDK 版本宏。核心运行时 `src/runtime.cpp`、`src/a750_3d.cpp`、`src/apple8_engines.cpp` 等纯 C++/PM4 代码不依赖 Metal SDK，**完全不动**。

## 3. 链接层：iOS 16 系统库符号

- `libsnapmetal.dylib` 依赖：`Foundation`、`IOSurface`、`CoreFoundation`、`Metal`（弱链接的是 `_MTLDevice` 类符号，`-Wl,-U`），以及 `IOKit`（dlopen 运行时加载，不静态链接）。
- iOS 16 都有这些框架；`Metal.framework` 里 `_MTLDevice` 类存在（iOS 16 的 Metal 实现同样继承 `_MTLDevice`）。
- 新增的 `Mtl4` 等符号通过条件编译移除后，链接应无新符号需求。

## 4. 真机运行层（iOS 16.7.16 / GT6 上的差异）

### 4.1 GPU 启用前提（内核侧，当前未完成）
SnapMetal 依赖内核已发布 `IOAcceleratorES`，按 NativeAdreno KMD ABI v2 通信（`open_type=0x4147`，18 个 selector）。当前 GT6 的 `DivoGPU`（`--gpu` 模块）还**没有**这个用户客户端；且 `gpu.status` 显示当前 v8 内核未编入 GPU（`not-compiled`）。需要：
1. `DivoGPU` 补齐 KMD ABI v2 的 `IOAcceleratorES`/`AGXDeviceUserClient` 发布（methods 1..18 对应 `src/kmd_houji.cpp` / `docs/04-houji-kmd-abi.md`）；
2. 打通 HFI START 的 `kind 5` 安全分配（`docs/GPU_STACK_FRAMEWORK.md` 已知阻塞：AQE 后 START 请求 `flags=0x1007, 0x37d000` 的安全上下文）；
3. 每个 client 的 GPU VA 窗口（SnapMetal 要求 `GetDeviceInfo` 返回 `va_start/va_size/gmem_base/gmem_bytes/highest_bank_bit/ubwc_version`）；
4. BO 管理（alloc/map/import/cpu_map/cpu_unmap/free）、submit、wait_fence、timestamp。

### 4.2 显示 / scanout 差异
- SnapMetal 内部有 `gop_scanout` 线程（`backboardd` 里启动），走 `kHandoffOpenType=0x4148` + `0x7000..0x7003` 与内核 handoff 接口（`NativeMobileDisplay` 类似的 GOP wire 协议）。
- 我们的 GT6 显示路径是 `SWEET FB`/`IOSurface`（`DivoGPU` 尚无 handoff 接口），**这层需要新写**（参考 `xlzdsad/xiaomi14` 的 `NativeAdrenoPublish.cpp` + `NativeMobileDisplay`）。
- 几何：SnapMetal 本身不写死 houji 分辨率（1200x2670 只出现在 `houji_display_hooks.mm` 的角半径/灵动岛；我们 GT6 是 1125x2436 UIKit canvas / 1264x2780 panel），**不该加载 `libhouji_display.dylib`**，我们的 bundle 只需 `NativeAdrenoMetal` + `libsnapmetal.dylib`。
- `houji_display_hooks.mm` 硬编码 iOS 27 24A446 的 `SpringBoard.framework` UUID 和 `_SBScreenDisplayCornerRadius` 偏移 → 对 iOS 16 完全无效（UUID 不匹配，自动跳过），可整体禁用。

### 4.3 gpuaddon / 加载机制差异
- xiaomi14（iOS 27）的做法：Loader 把 `gpuaddon.bin` 经 `/chosen/memory-map/GpuAddon` 交给内核，内核启动早期由 `HoujiNativeGpuAddonInstall` 解压 NGPUADD2，写到 `/private/var/ngpu/...`，再把 `/private/var/ngpu/addons` 叠加（union mount）到 `/System/Library/Extensions`；Metal 通过加速器的 `MetalPluginName`/`MetalPluginClassName` 去 `/System/Library/Extensions/NativeAdrenoMetal.bundle` 发现插件。
- 我们 GT6（iOS 16，RAM root 全量可写，`rootrw=1`）：**不需要内核解压 gpuaddon**——可以在制作根镜像时直接把 `NativeAdrenoMetal.bundle` + `NativeAdrenoMetal.publish` 写进根卷 `/System/Library/Extensions/`（纯离线 HFSX 修改），或走启动后写 RAM 根。`gpuaddon.bin` 只是打包格式，不需要原样走内核。
- Trust：`NativeAdrenoMetal.bundle` 的可执行文件需要 CDHash 进 AMFI 信任（我们的 `DivoAMFI` 是**只读** Apple trust catalog，没有 owner-trust 追加能力）。两条路：
  1. 根镜像里把 bundle 文件用 `amfi_get_out_of_my_way=1` 之类开发参数放行（看我们的内核是否支持，iOS 16 DEVELOPMENT kernel 可能支持）；
  2. 或 reference 的 `trust-append-module.py` 生成 owner-trust.bundle 挂进 `TrustCache` 内存映射 —— 但我们的 loader/ADT 是固定结构，需要改 loader 写 `TrustCache` 指针。
  - 另外我们的内核是 `DEVELOPMENT` 配置 + `unentitled_ios_sim_launch=1`，非平台签名检查路径可能比正常 iOS 宽松，**需要实机验证**。

### 4.4 iOS 16 Metal 私有 SPI 差异（最大未知）
- SnapMetal 的 `NativeAdrenoMetalDevice` 继承 `_MTLDevice`（iOS 内部类），并 `class_addProtocol(cls, @protocol(MTLDevice))`。iOS 16 的 `_MTLDevice` ABI/ivar 布局与 iOS 27 差异很大（65 个 `_limits` 字段是 iOS 27 的）。
- iOS 16 的 `Metal.framework` 发现第三方 GPU 的机制（`MetalPluginName` / `MetalPluginClassName` / `NativeAdrenoMetal.publish` 是否被尊重）需要实测；`-Wl,-U` 弱符号在 iOS 16 dyld 上是否按预期解析（`_OBJC_CLASS_$__MTLDevice`）也需实测。
- 结论：**编译层和运行逻辑大部分可复用，但 iOS 16 的 Metal SPI 面需要一轮真机对照实验**。

## 5. 建议执行顺序

1. **阶段 A（编译，1 个 CI run）**：加 SDK 宏裁剪 `snapmetal_metal_bundle.mm`，用 `--ios-target arm64e-apple-ios16.7`（或 16.0）+ iPhoneOS 16.x SDK 编译。问题是 GitHub runner 只有 Xcode 26/27（SDK 26/27）；iPhoneOS 16.7 SDK 不在 runner 上，要么下载 Xcode 14.x（只有 Intel macOS 12/13 支持），要么用“SDK 27 头文件 + `-target arm64e-apple-ios16.7`”编译（会使用 iOS 27 SDK 的 `API_AVAILABLE` 约束，minOS 16.7 编译出的二进制可以带 iOS 27 专属弱链接符号，运行时 iOS 16 上缺符号会在调用时崩，只要调用路径不触发即可）。**可行方案：保持 SDK 27 编译、只把 minOS 降到 16.7，同时对 iOS 17+ SDK 新增协议成员做 `respondsToSelector:` 或 `#if` 保护**。
2. **阶段 B（内核）**：给 `DivoGPU` 加 `IOAcceleratorES` KMD ABI v2（或直接参考 xiaomi14 的 `Adreno740` overlay 移植到我们的 0086/0085 补丁体系），并解决 HFI `kind 5`。
3. **阶段 C（根镜像/信任）**：把 bundle 装进 RAM root `/System/Library/Extensions`，验证 AMFI 放行；`gpuaddon.bin` 不需要。
4. **阶段 D（实机）**：先跑 `snapmetal-probe`（独立测试程序，不依赖系统 Metal 发现）验证 KMD ABI + PM4 通路；再启 `NativeAdrenoMetal.bundle` 让 backboardd 发现。

## 6. 参考

- `xlzdsad/xiaomi14`：`system/ios27/native/gpu/`（NativeAdreno KMD 源码）、`system/kernel/overlay/iokit/Kernel/houji-ufs-root/Adreno740/NativeAdrenoPublish.cpp`（IOAcceleratorES 服务）、`system/ios27/docs/gpu-runtime-assets.md`（gpuaddon/trust 装载）。
- 我们仓库：`docs/GPU_BRINGUP.md`、`docs/GPU_STACK_FRAMEWORK.md`、`docs/GPU_PLATFORM_ABI.md`、`ios16/gpu/DivoGPU.cpp`。
