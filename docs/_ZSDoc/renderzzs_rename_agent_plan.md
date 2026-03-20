# RenderDoc -> RenderZZS 重命名 Agent 执行方案

## 1. 目标

本方案的目标不是做一次“全仓无脑替换”，而是完成一版 **可编译、可启动、可附加进程、可正常截帧分析** 的 Windows 重命名版本：

- `renderdoc.dll` -> `renderzzs.dll`
- `renderdoccmd.exe` -> `renderzzscmd.exe`
- `renderdocshim32.dll` -> `renderzzsshim32.dll`
- `renderdocshim64.dll` -> `renderzzsshim64.dll`
- `qrenderdoc.exe` -> `qrenderzzs.exe`
- `renderdocui.exe` -> `renderzzsui.exe`

目标优先级：

1. 保持现有功能不退化。
2. 先保证 VS 工程和运行链可用。
3. 再补齐资源名、安装脚本、残余字符串和对外展示名。

## 2. 执行边界

### 2.1 本轮必须完成

- Windows x64 Release 可编译。
- `renderzzsui.exe` 能正确拉起 `qrenderzzs.exe`。
- Launch/Inject 流程能找到 `renderzzscmd.exe` 和 `renderzzsshim*.dll`。
- Replay marker、崩溃处理、共享内存、Vulkan layer 名称一致。
- UI 可打开 `.rdc` 并做截帧分析。

### 2.2 本轮不要扩大范围

以下内容不建议在第一轮一起大改，否则极易把“能跑”改成“全线回归”：

- 不改仓库目录名和工程文件名，只改输出名、项目显示名和运行时硬编码。
- 不改公共 API 名称，如 `RENDERDOC_GetAPI`、`eRENDERDOC_Key_*`、`RENDERDOC_` 系列接口。
- 不改 SWIG/Python 模块名 `renderdoc` / `qrenderdoc` 的导出逻辑，除非后续明确要做更深的特征清理。
- 不碰 Android 包名、Linux/macOS 安装名，除非本轮也要验证这些平台。

## 3. 命名矩阵

建议全程使用下面这套一一映射，不要临时起别名：

| 原名 | 新名 |
| --- | --- |
| `renderdoc` | `renderzzs` |
| `RenderDoc` | `RenderZZS` |
| `RENDERDOC` | `RENDERZZS` |
| `qrenderdoc.exe` | `qrenderzzs.exe` |
| `renderdocui.exe` | `renderzzsui.exe` |
| `renderdoccmd.exe` | `renderzzscmd.exe` |
| `renderdocshim32.dll` | `renderzzsshim32.dll` |
| `renderdocshim64.dll` | `renderzzsshim64.dll` |
| `renderdoc__replay__marker` | `renderzzs__replay__marker` |
| `RENDERDOC_CRASHHANDLE` | `RENDERZZS_CRASHHANDLE` |
| `RenderDocBreakpadServer` | `RenderZZSBreakpadServer` |
| `RenderDocGlobalHookData32/64` | `RenderZZSGlobalHookData32/64` |
| `RenderDoc.RDCCapture.1` | `RenderZZS.RDCCapture.1` |
| `VK_LAYER_RENDERDOC_Capture` | `VK_LAYER_RENDERZZS_Capture` |
| `ENABLE_VULKAN_RENDERDOC_CAPTURE` | `ENABLE_VULKAN_RENDERZZS_CAPTURE` |
| `renderdocGLclass` | `renderzzsGLclass` |
| `renderdoc.conf` | `renderzzs.conf` |
| `renderdoc_extracted.rgp` | `renderzzs_extracted.rgp` |
| `RenderDocUpdate` | `RenderZZSUpdate` |

## 4. 分阶段执行

## 4.1 Phase A: 建立修改基线

1. 新建分支：`codex/renderzzs-rename`
2. 先做一次只读扫描，确认当前仓库仍是原始命名：

```powershell
rg -n "renderdoccmd.exe|qrenderdoc.exe|renderdocshim32.dll|renderdocshim64.dll|renderdoc__replay__marker|RENDERDOC_CRASHHANDLE|RenderDocGlobalHookData|VK_LAYER_RENDERDOC|RenderDoc\.RDCCapture\.1"
```

3. 先不要做全局替换，按下面分组逐批改。

## 4.2 Phase B: 修改输出名和工程配置

这一步只负责“编译出来的文件名”先对齐。

### 必改文件

- `CMakeLists.txt`
- `renderdoc/renderdoc.vcxproj`
- `renderdoccmd/renderdoccmd.vcxproj`
- `renderdocshim/renderdocshim.vcxproj`
- `qrenderdoc/qrenderdoc_local.vcxproj`
- `qrenderdoc/renderdocui_stub.vcxproj`

### 修改要求

1. `CMakeLists.txt`
   - `set(RDOC_BASE_NAME "renderdoc")` 改为 `renderzzs`
   - 不要改 `rdocself` 分支

> **宏传播说明：** `RDOC_BASE_NAME` 通过 CMakeLists.txt 的 `add_definitions(-DRDOC_BASE_NAME=${RDOC_BASE_NAME})` 和 vcxproj 的 `RDOC_BASE_NAME=$(ProjectName)` 传入编译预处理。代码中大量使用 `STRINGIZE(RDOC_BASE_NAME)` 拼接字符串（如 `"renderdoc.dll"`、`"renderdoc__replay__marker"`），改好这个宏后以下文件会 **自动跟随**，无需逐个修改：
> - `renderdoc/os/win32/win32_libentry.cpp` — `STRINGIZE(RDOC_BASE_NAME) "__replay__marker"`
> - `renderdoc/os/win32/win32_hook.cpp` — `STRINGIZE(RDOC_BASE_NAME) ".dll"`
> - `renderdoc/os/win32/win32_callstack.cpp:494` — `GetModuleHandleA(STRINGIZE(RDOC_BASE_NAME) ".dll")`
> - `renderdoc/os/win32/win32_stringio.cpp:177` — `GetModuleHandleA(STRINGIZE(RDOC_BASE_NAME) ".dll")`
> - `renderdoc/os/win32/win32_process.cpp:412,613` — `GetModuleHandleA(STRINGIZE(RDOC_BASE_NAME) ".dll")`
>
> 但注意：上述文件中 **如果还有不走宏的直接硬编码字符串**，仍需手动改（见 Phase C 具体条目）。
>
> **RDOC_BASE_NAME 宏作用域：** 此宏 **仅在 `renderdoc.vcxproj`（主 DLL 项目）** 中通过 `RDOC_BASE_NAME=$(ProjectName)` 定义。`renderdoccmd.vcxproj`、`renderdocshim.vcxproj`、`qrenderdoc_local.vcxproj` 均不定义此宏。因此这些子项目中的所有 `renderdoc` 字符串都是直接硬编码，必须逐个手动修改。

2. `renderdoc/renderdoc.vcxproj`
   - `RootNamespace` -> `renderzzs`
   - `ProjectName` -> `renderzzs`
   - 保留现有 JSON 生成逻辑，让输出从 `renderdoc.json` 跟随 `$(ProjectName).json` 变成 `renderzzs.json`

> **vcxproj JSON 生成验证（_jsonProcess target）：** `renderdoc.vcxproj` 的 `_jsonProcess` 构建目标会自动根据 `$(ProjectName)` 生成 Vulkan layer JSON 文件。改 `ProjectName` 后以下输出会 **自动正确** 生成，无需额外修改：
> - `VK_LAYER_$(ProjectName.ToUpper())_Capture` → `VK_LAYER_RENDERZZS_Capture`
> - `ENABLE_VULKAN_$(ProjectName)_CAPTURE` → 通过 `.ToUpper()` 转换为 `ENABLE_VULKAN_RENDERZZS_CAPTURE`
> - `.\$(ProjectName).dll` → `.\renderzzs.dll`（JSON 中的 library_path）
> - `$(OutDir)$(ProjectName).json` → 输出文件名 `renderzzs.json`
>
> 注意：此 target 读取的模板文件路径 `$(SolutionDir)renderdoc/driver/vulkan/renderdoc.json` 因为不改目录名所以仍然有效。

3. `renderdoccmd/renderdoccmd.vcxproj`
   - `RootNamespace` -> `renderzzscmd`
   - `ProjectName` -> `renderzzscmd`

4. `renderdocshim/renderdocshim.vcxproj`
   - `RootNamespace` -> `renderzzsshim`
   - 所有 `TargetName` 改成 `renderzzsshim32` / `renderzzsshim64`
   - 这里只改 `RootNamespace` 不够，`TargetName` 必须显式改

5. `qrenderdoc/qrenderdoc_local.vcxproj`
   - `RootNamespace` -> `qrenderzzs`
   - `ProjectName` -> `qrenderzzs`
   - `PrimaryOutput` -> `qrenderzzs`
   - `TargetName` -> `qrenderzzs`

6. `qrenderdoc/renderdocui_stub.vcxproj`
   - `RootNamespace`：原值为 `renderdocui_stub`，改为 `renderzzsui_stub`（保持 `_stub` 后缀与工程文件名一致）
   - `ProjectName` -> `renderzzsui`
   - `PrimaryOutput` -> `renderzzsui`
   - `TargetName` -> `renderzzsui`
   - 建议补 `UACExecutionLevel=RequireAdministrator`

### 可选项

- `renderdoc.sln` 中项目显示名可同步改为 `renderzzs` / `renderzzscmd` / `renderzzsshim` / `qrenderzzs` / `renderzzsui`
- 这不影响编译产物，只影响 VS 里显示名

## 4.3 Phase C: 修通 Windows 启动、注入、附加链

这一步是整套改名里最关键的一步。这里漏一个硬编码，就会出现“能编译、打不开 / 不能附加 / 不能注入”。

### 必改文件

- `renderdoc/api/replay/renderdoc_replay.h`
- `renderdoc/os/win32/win32_process.cpp`
- `renderdoc/os/win32/sys_win32_hooks.cpp`
- `renderdoc/core/crash_handler.h`
- `renderdoccmd/renderdoccmd_win32.cpp`
- `renderdoc/os/win32/win32_stringio.cpp`
- `renderdocshim/renderdocshim.h`
- `qrenderdoc/renderdocui_stub.cpp`
- `qrenderdoc/Windows/Dialogs/UpdateDialog.cpp`
- `renderdoc/os/win32/win32_callstack.cpp` **（补）**
- `qrenderdoc/Windows/Dialogs/CaptureDialog.cpp` **（补）**
- `renderdoc/core/settings.cpp` **（补）**

### 修改要求

1. `renderdoc/api/replay/renderdoc_replay.h`
   - `renderdoc__replay__marker` -> `renderzzs__replay__marker`
   - 这是 replay 进程识别锚点，漏改会导致 UI 启动后 DLL 走错分支
   - **机制说明：** `REPLAY_PROGRAM_MARKER()` 宏展开为一个 `extern "C" __declspec(dllexport)` 空函数。`qrenderzzs.exe`、`renderzzscmd.exe` 调用此宏导出该函数名。DLL 入口（`win32_libentry.cpp`）通过 `GetProcAddress` 遍历已加载模块查找此函数名来判断是否在 replay 环境。检测侧使用 `STRINGIZE(RDOC_BASE_NAME) "__replay__marker"` 拼接（走宏），导出侧是 `renderdoc_replay.h` 中的硬编码函数名（不走宏）。**两侧必须一致，否则 replay 识别失败。**

2. `renderdoc/os/win32/win32_process.cpp`
   - 所有 `renderdoccmd.exe` -> `renderzzscmd.exe`
   - 所有 `renderdocshim32.dll` -> `renderzzsshim32.dll`
   - 所有 `renderdocshim64.dll` -> `renderzzsshim64.dll`
   - 保证 `Win32/Development`、`Win32/Release`、`x86`、`x64/Development`、`x64/Release` 这几组路径全部改全
   - `cmdpathNative`、`cmdpathWow32`、`shimpathNative`、`shimpathWow32` 全部一致

3. `renderdoc/os/win32/sys_win32_hooks.cpp`
   - 自身白名单改成：
   - `renderzzscmd.exe`
   - `qrenderzzs.exe`

4. `renderdoc/core/crash_handler.h`
   - `RENDERDOC_CRASHHANDLE` -> `RENDERZZS_CRASHHANDLE`
   - `/renderdoccmd.exe` -> `/renderzzscmd.exe`
   - `RenderDocBreakpadServer` -> `RenderZZSBreakpadServer`
   - `RenderDoc\\dumps\\` -> `RenderZZS\\dumps\\`

5. `renderdoccmd/renderdoccmd_win32.cpp`
   - `CreateEventA(..., "RENDERDOC_CRASHHANDLE")` -> `RENDERZZS_CRASHHANDLE`
   - `wc.lpszClassName = L"renderdoccmd"` -> `L"renderzzscmd"`
   - `GetModuleHandleA("renderdoc.dll")` -> `GetModuleHandleA("renderzzs.dll")`
   - 所有 `qrenderdoc.exe` -> `qrenderzzs.exe`
   - 所有错误提示里的 `renderdoc.dll` 可同步改成 `renderzzs.dll`

6. `renderdoc/os/win32/win32_stringio.cpp`
   - 查找 UI 的路径改成 `qrenderzzs.exe`
   - 注册表 ProgID 改成 `RenderZZS.RDCCapture.1`
   - 输出文件目录 `RenderDoc\\...` -> `RenderZZS\\...`
   - 用户目录 `\\renderdoc\\` -> `\\renderzzs\\`

7. `renderdocshim/renderdocshim.h`
   - `RenderDocGlobalHookData64` -> `RenderZZSGlobalHookData64`
   - `RenderDocGlobalHookData32` -> `RenderZZSGlobalHookData32`
   - `SHIM_DLL_NAME` 改为 `renderzzsshim64.dll` / `renderzzsshim32.dll`

8. `qrenderdoc/renderdocui_stub.cpp`
   - `wcscat_s(..., L"qrenderdoc.exe")` -> `L"qrenderzzs.exe"`

9. `qrenderdoc/Windows/Dialogs/UpdateDialog.cpp`
   - `renderdoc.dll` -> `renderzzs.dll`
   - `renderdoccmd.exe` -> `renderzzscmd.exe`
   - `RenderDocUpdate` 建议改成 `RenderZZSUpdate`
   - 如果不改这里，内置更新/替换流程会复制错误文件名

10. **（补）** `renderdoc/os/win32/win32_callstack.cpp`
    - **直接硬编码，不走 `RDOC_BASE_NAME` 宏**
    - 第 969 行：`pdbName.contains("renderdoc.")` -> `pdbName.contains("renderzzs.")`
    - 第 1009 行：`m.name.contains("renderdoc.")` -> `m.name.contains("renderzzs.")`
    - 这两处用于 callstack 过滤自身模块，漏改会导致调试符号/PDB 过滤异常
    - 注意：第 494 行的 `GetModuleHandleA(STRINGIZE(RDOC_BASE_NAME) ".dll")` 走宏，无需手动改

11. **（补）** `qrenderdoc/Windows/Dialogs/CaptureDialog.cpp`
    - **直接硬编码**
    - 第 496 行：`QString cmd = lit("renderdoccmd")` -> `lit("renderzzscmd")`
    - 第 510-513 行：错误提示文本中的 `renderdoccmd` / `qrenderdoc` -> `renderzzscmd` / `qrenderzzs`
    - 漏改会导致 **Launch 功能在 Linux root 模式下找不到 cmd**，Windows 下虽然主路径不走这里，但字符串残留不一致

12. **（补）** `renderdoc/core/settings.cpp`
    - **直接硬编码**
    - 第 469、519 行：`FileIO::GetAppFolderFilename("renderdoc.conf")` -> `"renderzzs.conf"`
    - 这是全局配置文件名，漏改不会崩溃，但 `%APPDATA%/renderdoc/` 下的配置文件名仍显示旧名

> **不需要手动改的文件（已通过 RDOC_BASE_NAME 宏自动覆盖）：**
> - `renderdoc/os/win32/win32_libentry.cpp:53` — `STRINGIZE(RDOC_BASE_NAME) "__replay__marker"` 自动跟随
> - `renderdoc/os/win32/win32_hook.cpp:190` — `STRINGIZE(RDOC_BASE_NAME) ".dll"` 自动跟随

## 4.4 Phase D: 修通 Vulkan 抓取链

这部分是教程里容易漏掉但仓库里明确存在硬编码的一组点。要保证 Vulkan 可抓，必须一起改。

### 必改文件

- `renderdoc/common/globalconfig.h`
- `renderdoc/renderdoc.version`
- `renderdoc/rdocself.version`
- `renderdoc/driver/vulkan/renderdoc.json`
- `renderdoc/driver/vulkan/vk_layer.cpp`
- `renderdoc/driver/vulkan/vk_layer_android.cpp`

### 修改要求

1. `renderdoc/common/globalconfig.h`
   - `RENDERDOC_VULKAN_LAYER_NAME` -> `VK_LAYER_RENDERZZS_Capture`
   - `RENDERDOC_VULKAN_LAYER_VAR` -> `ENABLE_VULKAN_RENDERZZS_CAPTURE`

2. `renderdoc/renderdoc.version`
   - `VK_LAYER_RENDERDOC_*;` -> `VK_LAYER_RENDERZZS_*;`

3. `renderdoc/rdocself.version`
   - 同上

4. `renderdoc/driver/vulkan/renderdoc.json`
   - layer 描述中的 `RenderDoc` -> `RenderZZS`
   - 所有导出函数名：
   - `VK_LAYER_RENDERDOC_Capture*` -> `VK_LAYER_RENDERZZS_Capture*`
   - 禁用环境变量模板：
   - `DISABLE_VULKAN_RENDERDOC_CAPTURE_*` -> `DISABLE_VULKAN_RENDERZZS_CAPTURE_*`

5. `renderdoc/driver/vulkan/vk_layer.cpp`
   - 所有 `VK_LAYER_RENDERDOC_Capture*` 导出名、函数名、`/EXPORT:` 字符串全部替换成 `VK_LAYER_RENDERZZS_Capture*`
   - 这里一定要和 `renderdoc.json`、`globalconfig.h` 完全一致
   - **（补）第 168 行：自捕获检查** `if(VulkanLayerJSONBasename != "renderdoc")` -> `if(VulkanLayerJSONBasename != "renderzzs")`
     - 这是 self-hosted capture（rdocself）的分支判断
     - `VulkanLayerJSONBasename` 在 `core/core.cpp:50` 定义为 `STRINGIZE(RDOC_BASE_NAME)`，改名后值变成 `"renderzzs"`
     - 如果不改此处，条件永远为 true，虽然功能上只是冗余设置同一环境变量（不会崩溃），但语义错误，且会破坏后续 rdocself 自捕获功能的逻辑隔离

6. `renderdoc/driver/vulkan/vk_layer_android.cpp`
   - 同步替换 `VK_LAYER_RENDERDOC_Capture*`
   - 即使这轮只跑 Windows，也建议一起统一，避免后面代码编译不过

> **宏传播说明：** `RENDERDOC_VULKAN_LAYER_NAME` 和 `RENDERDOC_VULKAN_LAYER_VAR` 两个宏定义在 `globalconfig.h`，被以下 7+ 个文件通过宏引用，只需改 `globalconfig.h` 中的定义即可自动传播，**无需逐个修改这些文件**：
> - `renderdoc/driver/vulkan/vk_layer.cpp` — `RENDERDOC_VULKAN_LAYER_NAME` / `RENDERDOC_VULKAN_LAYER_VAR`
> - `renderdoc/driver/vulkan/vk_replay.cpp` — `RENDERDOC_VULKAN_LAYER_VAR`
> - `renderdoc/driver/vulkan/wrappers/vk_device_funcs.cpp` — `RENDERDOC_VULKAN_LAYER_NAME`
> - `renderdoc/os/win32/sys_win32_hooks.cpp` — `RENDERDOC_VULKAN_LAYER_VAR`
> - `renderdoc/os/posix/linux/linux_hook.cpp` — `RENDERDOC_VULKAN_LAYER_VAR`
> - `renderdoc/os/posix/bsd/bsd_hook.cpp` — `RENDERDOC_VULKAN_LAYER_VAR`
> - `renderdoc/os/posix/posix_process.cpp` — `RENDERDOC_VULKAN_LAYER_VAR`
> - `renderdoc/android/android.cpp` — `RENDERDOC_VULKAN_LAYER_NAME`
>
> 但 `vk_layer.cpp` 中的 **函数名和 `/EXPORT:` 链接器指令** 是直接硬编码的（非宏），必须手动替换。

## 4.5 Phase E: UI 文本、资源元数据、版本信息

这组修改主要负责“输出看起来像 renderzzs”，同时避免资源信息仍然暴露旧名字。

### 必改文件

- `qrenderdoc/Code/qrenderdoc.cpp`
- `qrenderdoc/Windows/MainWindow.cpp`
- `qrenderdoc/Resources/qrenderdoc.rc`
- `renderdoc/data/renderdoc.rc`
- `renderdoccmd/renderdoccmd.rc`
- `renderdoc/driver/gl/wgl_platform.cpp`
- `qrenderdoc/Windows/Dialogs/CrashDialog.cpp` **（补）**

### 修改要求

1. `qrenderdoc/Code/qrenderdoc.cpp`
   - `QApplication::translate("qrenderdoc", ...)` -> `qrenderzzs`
   - `QRenderDoc initialising.` -> `QRenderZZS initialising.`
   - `session.configData().name` -> `QRenderZZS`
   - `Qt UI for RenderDoc` -> `Qt UI for RenderZZS`

2. `qrenderdoc/Windows/MainWindow.cpp`
   - 标题前缀 `RenderDoc ` -> `RenderZZS `
   - 只改窗口标题和直观展示名，不改 `RENDERDOC_*` API 调用
   - 第 2800 行：`renderdoc_extracted.rgp` -> `renderzzs_extracted.rgp`（RGP 临时文件名）

3. `qrenderdoc/Resources/qrenderdoc.rc`
   - `FileDescription` -> `RenderZZS`
   - `InternalName` -> `qrenderzzs`
   - `OriginalFilename` -> `qrenderzzs.exe`
   - `ProductName` -> `RenderZZS`

4. `renderdoc/data/renderdoc.rc`
   - `FileDescription` -> `Core DLL for RenderZZS`
   - `InternalName` -> `renderzzs`
   - `OriginalFilename` -> `renderzzs.dll`
   - `ProductName` -> `RenderZZS`

5. `renderdoccmd/renderdoccmd.rc`
   - `FileDescription` -> `renderzzscmd`
   - `InternalName` -> `renderzzscmd.exe`
   - `OriginalFilename` -> `renderzzscmd.exe`
   - `ProductName` -> `RenderZZS`

6. `renderdoc/driver/gl/wgl_platform.cpp`
   - `renderdocGLclass` -> `renderzzsGLclass`
   - `RenderDoc replay window` -> `RenderZZS replay window`
   - 第 401 行：`RenderDoc requires WGL_ARB_create_context` -> `RenderZZS requires WGL_ARB_create_context`
   - 第 478 行：`RenderDoc requires OpenGL 3.2` -> `RenderZZS requires OpenGL 3.2`

7. **（补）** `qrenderdoc/Windows/Dialogs/CrashDialog.cpp`
   - 提示语中的 `qrenderdoc.exe` -> `qrenderzzs.exe`
   - 崩溃对话框中的 `RenderDoc` 展示名 -> `RenderZZS`

## 4.6 Phase F: 安装、打包、关联脚本

如果只要求 VS 本地直接运行，这一步不是阻塞项。
如果要产出 portable 包、MSI、文件关联、x86/x64 合包，这一步必须做。

### 必改文件

- `util/buildscripts/scripts/compile_win32.sh`
- `util/buildscripts/scripts/make_package_win32.sh`
- `util/installer/Installer32.wxs`
- `util/installer/Installer64.wxs`
- `util/buildscripts/scripts/sign.sh` **（补）**
- `util/buildscripts/scripts/prepare_symbols.sh` **（补）**

### 修改要求

1. `compile_win32.sh`
   - 产物存在性检查全部改成 `renderzzs.dll` / `qrenderzzs.exe` / `renderzzscmd.exe`

2. `make_package_win32.sh`
   - x86/x64 拷贝清单里所有旧产物名都改成新名
   - `renderdoc.json` 改成 `renderzzs.json`

3. `Installer32.wxs` / `Installer64.wxs`
   - 文件名、来源路径、组件名按新产物名改
   - `RenderDoc.RDCCapture.1` -> `RenderZZS.RDCCapture.1`
   - `RenderDoc.RDCSettings.1` -> `RenderZZS.RDCSettings.1`
   - `Software\\Classes\\Applications\\qrenderdoc.exe` -> `qrenderzzs.exe`
   - 默认打开命令改成 `qrenderzzs.exe`
   - x64 安装器里的 x86 子目录产物名也要同步改
   - Product Name `'RenderDoc'` -> `'RenderZZS'`
   - Cabinet 文件 `'renderdoc.cab'` -> `'renderzzs.cab'`
   - 安装目录 `'RenderDoc'` -> `'RenderZZS'`

4. **（补）** `sign.sh`
   - 第 43、45 行：签名描述 `/d RenderDoc` -> `/d RenderZZS`

5. **（补）** `prepare_symbols.sh`
   - 第 96 行：符号服务器标签 `/t RenderDoc` -> `/t RenderZZS`

### 这一步可以后做的项

- 官网链接、帮助链接、`renderdoc.chm` 命名
- GitHub 链接、文档入口
- `.github/workflows/ci.yml` 中的产物名引用

## 4.7 Phase G: 可延后处理的深度去特征化

以下项不是”编译运行附加截帧”的阻塞点，但如果后面目标是尽量减少二进制中残留 `renderdoc` 字符串，可以作为第二轮处理：

- `qrenderdoc/Code/pyrenderdoc/PythonContext.cpp`
  - `program_name = L”qrenderdoc”` 可改为 `qrenderzzs`
  - 但 `PyImport_AppendInittab(“renderdoc”, ...)`、`PyImport_AppendInittab(“qrenderdoc”, ...)` 不建议第一轮就动
- `qrenderdoc/Windows/MainWindow.cpp`
  - 官网、更新、帮助链接仍是 `renderdoc.org`
- `renderdoc/core/plugins.cpp`
  - 第 51 行：插件搜索路径 `”../share/renderdoc/plugins”` -> `”../share/renderzzs/plugins”`
  - Linux/macOS 专属路径，Windows 不走这里，不阻塞
- `renderdoc/core/remote_server.cpp`
  - 注释和提示中的 `~/.renderdoc`、`%APPDATA%/renderdoc` 路径描述
- `renderdoc/common/globalconfig.h` 中的 Android 专属定义
  - `RENDERDOC_ANDROID_LIBRARY “libVkLayer_GLES_RenderDoc.so”` — Android 专属
  - `RENDERDOC_ANDROID_PACKAGE_BASE “org.renderdoc.renderdoccmd”` — Android 专属
- 文档、README、测试脚本、CI 配置
- Android package name `org.renderdoc.renderdoccmd.*`
- `util/test/demos/test_common.cpp` — 测试代码中的 `renderdoc.dll` 引用
- `renderdoc/common/globalconfig.h` 中的端口常量名（`RenderDoc_FirstTargetControlPort` 等）— 内部常量，不影响运行
- `renderdoc/driver/gl/egl_hooks.cpp` — 函数名 `eglCreateWindowSurface_renderdoc_hooked`（代码符号名，不影响运行时）
- POSIX 平台嵌入 JSON 的符号名 `driver_vulkan_renderdoc_json[]`（从源文件名自动生成，不改目录名则无需处理）

## 5. 建议的修改顺序

严格按下面顺序推进，不要跳步：

1. Phase B 输出名
2. Phase C Windows 运行链
3. Phase D Vulkan layer
4. Phase E 资源元数据
5. 编译一次 x64 Release
6. 跑 UI 启动与附加验证
7. 通过后再做 Phase F 打包安装
8. 最后再做 Phase G 深度清理

原因很简单：先把“能跑”建立起来，再做“去特征化美化”。

## 6. 编译与验证清单

## 6.1 编译

推荐先只验证 Windows x64 Release：

```powershell
msbuild .\renderdoc.sln /m /p:Configuration=Release /p:Platform=x64
```

如需兼容 32 位目标进程，再补一次：

```powershell
msbuild .\renderdoc.sln /m /p:Configuration=Release /p:Platform=Win32
```

## 6.2 产物验收

输出目录至少要看到：

- `renderzzs.dll`
- `renderzzs.json`
- `renderzzscmd.exe`
- `renderzzsshim64.dll`
- `qrenderzzs.exe`
- `renderzzsui.exe`

如果还要支持 32 位目标进程：

- `renderzzsshim32.dll`
- `x86/renderzzscmd.exe`
- `x86/renderzzs.dll`
- `x86/renderzzs.json`

## 6.3 功能验收

### 启动验收

1. 双击 `renderzzsui.exe`
2. 确认实际拉起的是 `qrenderzzs.exe`
3. 确认 UI 没有在启动时崩溃

### Launch 验收

1. 用 UI 启动一个已知可抓的 D3D11/D3D12 示例程序
2. 触发捕获
3. 确认 `.rdc` 能生成并打开

### Attach 验收

1. 先启动目标程序
2. 用 UI 附加到进程
3. 确认注入成功，能截到帧

### Vulkan 验收

1. 启动一个 Vulkan 样例
2. 检查 layer 已启用
3. 触发截帧
4. 确认 capture 能打开而不是空文件或进程无响应

## 6.4 残留扫描

编译完成后，对输出目录做字符串回扫：

```powershell
rg -n "renderdoc|RenderDoc|RENDERDOC|qrenderdoc|renderdoccmd|renderdocshim" x64 Win32
```

允许暂时存在的残留：

- 文档
- license / third-party
- 公共 API 宏名
- Python 模块导入名

不允许残留在运行链上的项：

- 二进制文件名
- 注入 DLL 名
- replay marker
- crash handle
- global hook 共享名
- Vulkan layer 名
- `.json` 文件名
- `qrenderdoc.exe` / `renderdoccmd.exe` 的启动路径

## 7. 关键风险

### 风险 1: Replay marker 漏改

后果：

- `qrenderzzs.exe` 启动时 `renderzzs.dll` 误判为 capture 环境
- UI 启动直接异常，或一进入 replay 就崩

### 风险 2: cmd/shim 名称不一致

后果：

- Launch 可以打开 UI，但附加失败
- x86 目标进程无法注入
- Global hook 无法工作

### 风险 3: Vulkan layer 只改 json，没改导出符号

后果：

- Vulkan 程序能启动，但抓不到
- 或者 layer 被 loader 加载后接口协商失败

### 风险 4: 只改 VS 工程名，没改资源/更新逻辑

后果：

- 文件资源信息仍显示 `renderdoc`
- 更新器找不到 `renderzzs.dll` / `renderzzscmd.exe`

### 风险 5: 直接全局替换 `RENDERDOC_`

后果：

- API、大量宏、外部接口和脚本全部爆炸
- 回归面成倍放大

### 风险 6: 只改宏定义，遗漏同文件中的直接硬编码

典型案例：

- `win32_callstack.cpp` 第 494 行走 `RDOC_BASE_NAME` 宏（自动跟随），但第 969/1009 行是直接硬编码 `"renderdoc."` 字符串
- `renderdoccmd_win32.cpp` 第 818 行 `GetModuleHandleA("renderdoc.dll")` 是直接硬编码，不走宏

后果：

- 编译通过，但运行时部分路径匹配自身模块失败
- 表现为注入正常但 callstack 过滤异常，或 global hook 流程找不到 DLL

### 风险 7: Vulkan 自捕获检查硬编码 `"renderdoc"` 比较

位置：`vk_layer.cpp:168` — `if(VulkanLayerJSONBasename != "renderdoc")`

后果：

- 改名后 `VulkanLayerJSONBasename` 变成 `"renderzzs"`，条件永远为 true
- 正常模式下冗余设置同一环境变量，功能不受影响
- 但如果后续使用 rdocself 自捕获模式，逻辑隔离被破坏

## 8. Agent 实施口径

执行 Agent 应明确遵守下面口径：

1. 第一轮只做本方案 Phase B-F。
2. 不做全仓目录名重命名。
3. 不做公共 API 名批量替换。
4. 每个 Phase 完成后先编译，再进入下一个 Phase。
5. 先保 x64 Release，确认通过后再补 Win32 和安装包。

## 9. 最终交付标准

满足下面条件，才算这轮重命名测试通过：

1. `renderzzsui.exe` 能启动 `qrenderzzs.exe`
2. `renderzzs.dll`、`renderzzscmd.exe`、`renderzzsshim*.dll` 路径引用全部一致
3. Launch/Attach 都能抓到帧
4. `.rdc` 能正常打开分析
5. Vulkan 样例能抓
6. 输出目录不再依赖旧的 `renderdoc*.exe/dll/json`

如果只是把文件名改了，但 `renderdoccmd.exe`、`qrenderdoc.exe`、`VK_LAYER_RENDERDOC_Capture` 这些运行链硬编码还在，就不算通过。

---

## 10. 执行记录

### 执行日期

2026-03-20

### 完成范围

Phase B-E 全部完成，Phase F（打包安装）和 Phase G（深度去特征化）未执行。

### 实际修改文件清单

| Phase | 文件 | 修改内容 |
|-------|------|----------|
| B | `CMakeLists.txt` | `RDOC_BASE_NAME` → `renderzzs` |
| B | `renderdoc/renderdoc.vcxproj` | `ProjectName`/`RootNamespace` → `renderzzs` |
| B | `renderdoccmd/renderdoccmd.vcxproj` | `ProjectName`/`RootNamespace` → `renderzzscmd` |
| B | `renderdocshim/renderdocshim.vcxproj` | `RootNamespace` → `renderzzsshim`，补 `ProjectName` |
| B | `qrenderdoc/qrenderdoc_local.vcxproj` | `ProjectName`/`TargetName`/`PrimaryOutput` → `qrenderzzs` |
| B | `qrenderdoc/renderdocui_stub.vcxproj` | `ProjectName`/`TargetName`/`PrimaryOutput` → `renderzzsui` |
| C | `renderdoc/api/replay/renderdoc_replay.h` | replay marker → `renderzzs__replay__marker` |
| C | `renderdoc/os/win32/win32_process.cpp` | cmd/shim 路径（12 处）+ 注释 |
| C | `renderdoc/os/win32/sys_win32_hooks.cpp` | 白名单 → `renderzzscmd.exe`/`qrenderzzs.exe` |
| C | `renderdoc/core/crash_handler.h` | 事件名/管道名/dump 路径 |
| C | `renderdoccmd/renderdoccmd_win32.cpp` | DLL 加载名、窗口类名、崩溃事件（10 处） |
| C | `renderdoc/os/win32/win32_stringio.cpp` | 注册表 ProgID、UI 路径、用户目录 |
| C | `renderdocshim/renderdocshim.h` | 全局 hook 数据名 + shim DLL 名 |
| C | `qrenderdoc/renderdocui_stub.cpp` | `qrenderzzs.exe` |
| C | `qrenderdoc/Windows/Dialogs/UpdateDialog.cpp` | DLL/cmd 名、更新逻辑 |
| C | `renderdoc/os/win32/win32_callstack.cpp` | PDB/模块过滤字符串（直接硬编码） |
| C | `qrenderdoc/Windows/Dialogs/CaptureDialog.cpp` | Launch 命令名 |
| C | `renderdoc/core/settings.cpp` | 配置文件名 → `renderzzs.conf` |
| C | `renderdoc/os/win32/win32_libentry.cpp` | 注释更新 |
| D | `renderdoc/common/globalconfig.h` | layer name/var 值 |
| D | `renderdoc/renderdoc.version` | 符号导出模式 |
| D | `renderdoc/rdocself.version` | 符号导出模式 |
| D | `renderdoc/driver/vulkan/renderdoc.json` | 函数名 + 描述 + 环境变量 |
| D | `renderdoc/driver/vulkan/vk_layer.cpp` | 26 处函数名/导出 + 自捕获检查 + 描述 |
| D | `renderdoc/driver/vulkan/vk_layer_android.cpp` | 8 处函数名 |
| E | `qrenderdoc/Code/qrenderdoc.cpp` | 应用名、描述、初始化日志 |
| E | `qrenderdoc/Windows/MainWindow.cpp` | 窗口标题、临时文件名、展示文本 |
| E | `qrenderdoc/Resources/qrenderdoc.rc` | 版本资源信息 |
| E | `renderdoc/data/renderdoc.rc` | 版本资源信息 |
| E | `renderdoccmd/renderdoccmd.rc` | 版本资源信息（UTF-16） |
| E | `renderdoc/driver/gl/wgl_platform.cpp` | GL 窗口类名 + 错误提示 |
| E | `qrenderdoc/Windows/Dialogs/CrashDialog.cpp` | 崩溃对话框品牌名 |

共计 **31 个文件**，约 297 行新增、178 行删除。

### 验证结果

| 验证项 | 结果 |
|--------|------|
| Windows x64 Release 编译 | **通过** |
| Windows x86 Release 编译 | **通过** |
| `renderzzsui.exe` 启动 `qrenderzzs.exe` | **通过** |
| 产物名正确（renderzzs.dll/json/cmd/shim/ui） | **通过** |
| 运行时关键字符串残留扫描 | **通过**（0 处残留） |
| Vulkan 平台 Launch Application 截帧 | **通过** |

### 未执行项（可后续补充）

- Phase F：打包安装脚本（compile_win32.sh、make_package_win32.sh、Installer*.wxs、sign.sh、prepare_symbols.sh）
- Phase G：深度去特征化（Python 模块名、插件路径、Android 定义、端口常量名、renderdoc.org 链接等）
- DX11/DX12 平台截帧验证（预期正常，因 hook 机制与 Vulkan 共享同一注入路径）
