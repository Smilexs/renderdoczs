好，我读完了整篇教程。这篇文章的核心思路就是：**把 RenderDoc 所有可被 ACE 反作弊识别的特征字符串全部重命名**，让反作弊扫不到它。

下面帮你梳理完整的操作步骤：

---

## 整体思路

ACE 反作弊主要通过 **扫磁盘文件名 + 扫进程中的字符串/DLL名** 来检测 RenderDoc。所以核心工作就是把所有 `renderdoc` 相关标识改成一个自定义名字（教程用的是 `rendertest`，你可以换成任何你喜欢的）。

---

## 完整操作步骤

### 第 1 步：克隆源码 & 准备环境

```bash
git clone https://github.com/baldurk/renderdoc.git
cd renderdoc
git checkout v1.x
```

需要 **VS2022 + v140 平台工具集**（在 VS Installer 里勾选"MSVC v140 - VS 2015 C++ 生成工具"），或者手动把项目里的平台工具集改成你有的版本。

### 第 2 步：全局构建名称

| 文件             | 修改                                               |
| ---------------- | -------------------------------------------------- |
| `CMakeLists.txt` | `set(RDOC_BASE_NAME "renderdoc")` → `"rendertest"` |

这个变量会通过宏传入 C++ 代码，影响运行时字符串拼接。

### 第 3 步：VS 项目文件（5 个 .vcxproj）

| 文件                                  | 改什么                                                       |
| ------------------------------------- | ------------------------------------------------------------ |
| `renderdoc/renderdoc.vcxproj`         | RootNamespace、ProjectName → `rendertest`                    |
| `renderdoccmd/renderdoccmd.vcxproj`   | → `rendertestcmd`                                            |
| `renderdocshim/renderdocshim.vcxproj` | RootNamespace + **显式设置 `<TargetName>`** → `rendertestshim32/64` |
| `qrenderdoc/renderdocui_stub.vcxproj` | RootNamespace、ProjectName、**`<PrimaryOutput>`**、**`<TargetName>`** → `rendertestui` |
| `qrenderdoc/renderdocui_stub.vcxproj` | 新增 `<UACExecutionLevel>RequireAdministrator</UACExecutionLevel>`（提权） |

> ⚠️ **坑点**：光改 RootNamespace 不会改输出文件名，必须显式设置 `<TargetName>` 和 `<PrimaryOutput>`。

### 第 4 步：核心 API — Replay Marker

`renderdoc/api/replay/renderdoc_replay.h`：

```cpp
// renderdoc__replay__marker → rendertest__replay__marker
```

这是 DLL 判断自己是否在 replay 环境的关键符号，必须改。

### 第 5 步：进程创建与注入

`renderdoc/os/win32/win32_process.cpp`：

- 所有 `renderdoccmd.exe` → `rendertestcmd.exe`
- 所有 `renderdocshim32/64.dll` → `rendertestshim32/64.dll`

### 第 6 步：注入白名单

`renderdoc/os/win32/sys_win32_hooks.cpp`：

```cpp
// 防止注入自身的白名单也要更新
if(app.contains("rendertestcmd.exe") || app.contains("qrendertest.exe"))
if(cmd.contains("rendertestcmd.exe") || cmd.contains("qrendertest.exe"))
```

### 第 7 步：崩溃处理器（2 个文件）

**`renderdoc/core/crash_handler.h`**：
- 内核事件名 → `"RENDERTEST_CRASHHANDLE"`
- 可执行文件路径 → `rendertestcmd.exe`
- 命名管道 → `RenderTestBreakpadServer`
- Dump 目录 → `RenderTest\\dumps\\`

**`renderdoccmd/renderdoccmd_win32.cpp`**：
- 事件名 → `"RENDERTEST_CRASHHANDLE"`
- 窗口类名 → `L"rendertestcmd"`
- DLL 引用 → `"rendertest.dll"`

### 第 8 步：文件路径与注册表

`renderdoc/os/win32/win32_stringio.cpp`：
- UI 路径 → `qrendertest.exe`
- 注册表键 → `RenderTest.RDCCapture.1`
- 临时目录 → `RenderTest\\`

### 第 9 步：共享内存与 Shim

`renderdocshim/renderdocshim.h`：

```cpp
#define GLOBAL_HOOK_DATA_NAME "RenderTestGlobalHookData64"
#define SHIM_DLL_NAME         "rendertestshim64.dll"
```

### 第 10 步：Qt UI 层（3 个文件）

| 文件                                | 改什么                             |
| ----------------------------------- | ---------------------------------- |
| `qrenderdoc/Code/qrenderdoc.cpp`    | 应用名、日志字符串 → `QRenderTest` |
| `qrenderdoc/Windows/MainWindow.cpp` | 窗口标题 → `RenderTest`            |
| `qrenderdoc/renderdocui_stub.cpp`   | stub 拼接路径 → `qrendertest.exe`  |

### 第 11 步：其他零散标识

| 文件                                            | 改什么                                                       |
| ----------------------------------------------- | ------------------------------------------------------------ |
| `renderdoc/driver/gl/wgl_platform.cpp`          | `renderdocGLclass` → `rendertestGLclass`                     |
| `renderdoc/data/renderdoc.rc`                   | 资源文件里的 FileDescription、InternalName、OriginalFilename、ProductName |
| `qrenderdoc/Code/pyrenderdoc/PythonContext.cpp` | `program_name` → `L"qrendertest"`                            |

### 第 12 步：编译 & 输出

- VS2022 打开 `renderdoc.sln`
- 选 **Release x64**
- Build Solution
- 输出的文件名应该都已经是 `rendertest*` 系列了

---

## 实操建议

这个活儿说白了就是**大量的查找替换**，但不能无脑全局替换，因为有些地方改了会破坏逻辑。建议：

1. **先用 VS 全局搜索** `renderdoc` 过一遍所有命中，心里有数
2. **按上面的顺序逐文件改**，每改完一个模块就编译一次，确保没改坏
3. 你选的替换名字要**长度一致或更短**（避免缓冲区问题），`rendertest` 和 `renderdoc` 等长，是比较安全的选择
4. 编译完后用十六进制编辑器或 `strings` 工具**扫一遍输出文件**，确认没有残留的 `renderdoc` 字符串

要我帮你写个自动化脚本批量做这些替换吗？可以省不少手工活。