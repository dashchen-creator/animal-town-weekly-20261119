> 公网阅读副本。已有公开附件保留链接，工程内原件在对应项目档案查看。
> 原文 SHA-256 07d63b443fe87ffbb9427966c983feb22d581fce3fd06a071682fea2f2c0f6b3

# v106 OnePlus 7 Pro Android 9 启动闪退

2026-12-01 云测任务 `a263474180244cc7824bed50d4b81c8a` 使用 `com.tailwood.android` 0.7.10／106／r530 QA Fixed Production ARM。原包 SHA-256 为 `1ac2a2bffa63356958d128353e19b8271af864711e0b09db900170becb6d6ab1`。启动闪退展开列出三条 OnePlus 7 Pro／Android 9／Adreno 640，以及三条 Razer Phone 2／Android 9／Adreno 630。Razer Phone 2 的原始堆栈尚未取得。 [云测报表](http://iggcloudtest.skyunion.net/compatible/compatibledetail?taskId=a263474180244cc7824bed50d4b81c8a)

OnePlus 报告的原生崩溃摘要记录了多次启动时的 `GLThread` `SIGSEGV / SEGV_MAPERR`，故障地址 `0x18`，调用经 `libllvm-glnext.so` 的 `QGPUTargetObjGen::setSymbolTable`、`QGLCLinkProgram` 和 `libGLESv2_adreno.so`。系统为 OxygenOS 9.5.7，OpenGL ES Shader Compiler 为 `EV031.25.19.01`。v106 ARM64 release 对应的 Godot 符号将报告中的 `0x21ebee4` 定位到 `ShaderGLES3::_compile_specialization`，`0x121284c` 定位到 `GodotLib_step`。崩溃点与仓库停留闪退 `AT-DEF-20261126-25` 分别登记。 [Godot GLES3 着色器实现](https://github.com/godotengine/godot/blob/4.7.2-stable/drivers/gles3/shader_gles3.cpp)

候选从原 v106 APK 构建。Android 原生启动 Activity 在 Fragment 初始化引擎前传入渲染参数。Android API 28、制造商 OnePlus、硬件 qcom 且匹配 OnePlus 7 Pro 的设备标识，并且设备声明支持 Vulkan 1.1 时，尝试 Mobile + Vulkan。其他输入沿用原命令行。Vulkan 初始化与最终出帧由引擎及驱动决定。 [Godot Android 初始化入口](https://github.com/godotengine/godot/blob/4.7.2-stable/platform/android/java/lib/src/main/java/org/godotengine/godot/GodotFragment.java) · [Vulkan 要求](https://github.com/godotengine/godot/blob/4.7.2-stable/platform/android/java/lib/src/main/java/org/godotengine/godot/Godot.kt)

候选 SHA-256 为 `c890cc15cddb71517144e23186417b402f3f034cbf93b9751e30346887e77cab`，同包名、同版本，独立 QA 签名，需用干净 QA 安装环境。包内运行载荷仅改 `classes.dex`，其余 6,102 个文件逐一核对 SHA-256 一致。签名与 16 KiB ZIP 对齐通过，JVM 设备选择 18 项及参数行为 3 项通过。本地证据 `qa-oneplus-android9-20261202/receipt.json`。

同一候选 APK 在新建的 MuMu Android API 32 实例 1、ADB `127.0.0.1:16416`、Android 用户 0 冷启。日志确认 `gl_compatibility (ProjectSettings)` 与 OpenGL ES Compatibility，截图到达 Godot 启动画面，已取得引擎启动对照。随后卸载 `com.tailwood.android`，安装包列表和启动器查询均无对应条目，回看桌面无应用图标，销毁本次隔离实例。本地证据 `qa-oneplus-android9-20261202/mumu-runtime.txt` 和 `mumu-cleanup.json`。

目标验证待原 OnePlus 设备执行。先读取实际 Android build model、API 和 Vulkan 1.1 feature，再用同一候选包冷启、进入首个可操作界面、退出重启。确认 `TailwoodRenderer` 日志命中，Godot 实际后端为 Vulkan／Mobile，且无原生闪退、黑屏或首屏渲染异常。Razer Phone 2 的根因及修复范围待原始堆栈核对。

## FoodStar 主基线验证构建

从当前 `client/` 构建时，可在 `Build-Android.bat` 传入 `--oneplus-renderer-qa <锁定的 Smali JAR 目录>`。构建器在隔离快照中使用官方 Godot 4.7.2 调试模板派生的候选模板，复用 v106 QA 修复的启动策略。模板只替换启动类所在的 `classes13.dex`，最终 APK 再核对该 DEX 的 SHA-256。构建目录及最新索引位于 `LocalOnly/oneplus-android9-mainline/builds/android/`。包名为 `org.mego.animaltownreskin.oneplusqa`，使用独立存档和调试签名。省略该参数走常规构建。正式签名接线与原 OnePlus 真机验收仍待完成。 主线构建入口（工程内查阅）

本地构建 `20261202-124954-719af407` 已通过启动冒烟、棋盘排序与存档检查、APK 签名、ZIP 对齐和成品启动 DEX 指纹检查。成品为 `AnimalTown-OnePlus-Android9-QA.apk`，SHA-256 为 `c8ecc7175ceae482baafca2580f430183b0d29f7dcd6f15be45036bf7ba69313`，ABI 为 `arm64-v8a` 和 `x86_64`。构建快照包含本轮棋盘性能改动。设备判断和参数行为的 JVM 复测共通过 21 项。同一成品尚未安装或上传，真机验收待登记。

## 本地重建候选

从项目根用 Python 3.10 及以上、JDK 17、Android SDK Build Tools 36.0.0 和锁定的 Smali JAR 重建。`$outputDir` 应为项目 `LocalOnly` 下的新目录。构建会校验原 v106 APK 与工具指纹，生成独立 QA 签名包，并逐项比对包内载荷。 构建脚本（工程内查阅） · 依赖指纹（工程内查阅）

```powershell
python -B tools/build/android/oneplus_android9_qa/build_candidate.py `
  --base-apk $v106Apk --jdk-bin $jdkBin --build-tools $buildTools `
  --smali-tools $smaliJars --output-dir $outputDir
```
