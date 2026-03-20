# 魔改RenderDoc截帧公测PC端《明日方舟-终末地》和《鸣潮》

---

- 魔改RenderDoc截帧公测PC端《明日方舟-终末地》和《鸣潮》 - 知乎专栏
- [https://zhuanlan.zhihu.com/p/2013352429090014345](https://zhuanlan.zhihu.com/p/2013352429090014345)
- 效果展示： 前言：《终末地》和《鸣潮》都是采用了ACE反作弊和加壳处理，所以我们修改的核心就是要针对ACE进行处理 因为库洛和鹰角官方有人员关注了我,所以稿件可能随时会被和谐 注:本文所提及的方案,请勿用于任何…
- 2026-03-07 12:48

---

效果展示：

![](assets/v2-57b0802a5c2c1ad6dad0c69f93baed3f_r-20260307124817-abayt9c.jpg)​

![](assets/v2-3443ccc90bfa539cba62938bfb5a4cc9_r-20260307124818-82kvdt9.jpg)​

![](assets/v2-1fba7ddcfc47c9a1469cbb94f5398862_r-20260307124818-o70fpm2.jpg)​

## 前言：

《终末地》和《鸣潮》都是采用了ACE反作弊和加壳处理，所以我们修改的核心就是要针对ACE进行处理

**因为库洛和鹰角官方有人员关注了我,所以稿件可能随时会被和谐**

**注:本文所提及的方案,请勿用于任何商业用途,自己学习学习就好了(日后要是惹出什么事来,别把师傅拱出去就好了)**

![](assets/v2-4a50acd406d90146397cda94ce7eac1f_1440w-20260307124818-56bebof.jpg)​

## [RenderDoc](https://zhida.zhihu.com/search?content_id=271088358&content_type=Article&match_order=1&q=RenderDoc&zhida_source=entity)架构解析

renderdocui.exe          ← UI 启动器 stub（极小，只负责找到并启动 qrendertest.exe）

└── [qrenderdoc.exe](https://zhida.zhihu.com/search?content_id=271088358&content_type=Article&match_order=1&q=qrenderdoc.exe&zhida_source=entity)   ← 真正的 Qt UI 主程序（replay 应用）

│

├── [renderdoc.dll](https://zhida.zhihu.com/search?content_id=271088358&content_type=Article&match_order=1&q=renderdoc.dll&zhida_source=entity)        ← 核心 DLL（注入目标进程，钩住 D3D/GL/Vulkan）

├── [renderdoccmd.exe](https://zhida.zhihu.com/search?content_id=271088358&content_type=Article&match_order=1&q=renderdoccmd.exe&zhida_source=entity)     ← 命令行工具（崩溃处理、注入辅助）

└── renderdocshim64.dll  ← 全局 Hook Shim DLL（用于全局注入模式）

关键机制：

- renderdocui.exe 是一个 stub，通过 wcscat\_s 拼接路径找 qrenderdoc.exe
- renderdoc.dll 加载到 qrenderdoc.exe 后，检查其是否导出 renderdoc\_\_replay\_\_marker 符号来判断自己是否在 replay 环境中（若不是则注入 D3D/GL 钩子，会导致进程导致崩溃）
- 注入游戏时使用 CREATE\_SUSPENDED + CreateProcessW 创建挂起进程，注入 DLL 后再恢复

### ACE反作弊原理：

测试出来ACE主要通过扫盘和扫进程来检测RenderDoc的字符串和DLL，所以我们的核心工作就是将RenderDoc的所有可检测标识符改名

## RenderDoc源码构建：

RenderDoc的工具集是VS2015的v140版本，我用的是VS2022所以需要额外下载v140组件，或者是可以到源码里面手动更新平台工具集

我们的核心思路就是修改RenderDoc的可识别字符和魔数特征码

在这里我用“rendertest”这个名字进行替换，你们可以替换成如何你想要的名字，比如说“TencentAACE”

### 构建系统

|文件|修改内容|
| ----------------| ---------------------------------------------------------|
|CMakeLists.txt|set(RDOC\_BASE\_NAME "renderdoc") → "rendertest"|

RDOC\_BASE\_NAME 是整个 CMake 构建的基础变量，影响所有派生名称（DLL 名、可执行文件名、符号名等

### VS 项目文件

|文件|修改项|旧值 → 新值|
| -----------------------------------------| -------------------------------------------------------| --------------------------------------|
|renderdoc/renderdoc.vcxproj|RootNamespace、ProjectName|renderdoc → rendertest|
|renderdoccmd/renderdoccmd.vcxproj|RootNamespace、ProjectName|renderdoccmd → rendertestcmd|
|renderdocshim/renderdocshim.vcxproj|RootNamespace + 显式 TargetName|renderdocshim → rendertestshim32/64|
|qrenderdoc/renderdocui\_stub.vcxproj|RootNamespace、ProjectName、PrimaryOutput、TargetName|renderdocui → rendertestui|
|qrenderdoc/renderdocui\_stub.vcxproj|新增 UACExecutionLevel|— → RequireAdministrator|

坑点：renderdocshim.vcxproj 只改 RootNamespace 不够，必须显式设置 \<TargetName\> 才能改变输出 DLL 名；renderdocui\_stub.vcxproj 同理需要显式设置 \<PrimaryOutput\> 和 \<TargetName\>

### 核心 API 头文件

renderdoc/api/replay/renderdoc\_replay.h

```text
// 修改前
#define REPLAY_PROGRAM_MARKER() \
  extern "C" RENDERDOC_EXPORT_API void RENDERDOC_CC renderdoc__replay__marker() {}

// 修改后
#define REPLAY_PROGRAM_MARKER() \
  extern "C" RENDERDOC_EXPORT_API void RENDERDOC_CC rendertest__replay__marker() {}
```

### 进程创建与注入

renderdoc/os/win32/win32\_process.cpp（这里RenderDoc有一段硬编码，所以需要额外注意）

|位置|修改内容|
| ----------------------------------| ----------------------------|
|所有 renderdoccmd.exe 引用|→ rendertestcmd.exe|
|所有 renderdocshim32/64.dll 引用|→ rendertestshim32/64.dll|

### 进程注入白名单

renderdoc/os/win32/sys\_win32\_hooks.cpp

```text
// 防止 RenderDoc 注入自身，需要更新为新名称
if(app.contains("rendertestcmd.exe") || app.contains("qrendertest.exe"))
if(cmd.contains("rendertestcmd.exe") || cmd.contains("qrendertest.exe"))
```

### 崩溃处理器

renderdoc/core/crash\_handler.h

```text
CreateEventA(NULL, TRUE, FALSE, "RENDERTEST_CRASHHANDLE");   // 内核对象名
cmdline += "/rendertestcmd.exe\" crashhandle --pipe ";        // 可执行文件路径
StringFormat::Fmt("\\\\.\\pipe\\RenderTestBreakpadServer%llu", ...);  // 命名管道
FileIO::GetTempFolderFilename() + "RenderTest\\dumps\\";      // Dump 目录
```

renderdoccmd/renderdoccmd\_win32.cpp

```text
CreateEventA(NULL, TRUE, FALSE, "RENDERTEST_CRASHHANDLE");
wc.lpszClassName = L"rendertestcmd";
GetModuleHandleA("rendertest.dll");   // 找核心 DLL
```

### 文件路径与注册表

renderdoc/os/win32/win32\_stringio.cpp

```text
exe = path + "/../qrendertest.exe";            // 查找 UI 可执行文件
RegGetValueW(HKEY_CLASSES_ROOT, L"RenderTest.RDCCapture.1\\DefaultIcon", ...);
wsprintf(filename_start, L"RenderTest\\%ls_...", ...);
ret += "\\rendertest\\" + filename;
```

### 共享内存与 Shim DLL 名称

renderdocshim/renderdocshim.h

```text
#define GLOBAL_HOOK_DATA_NAME "RenderTestGlobalHookData64"
#define SHIM_DLL_NAME         "rendertestshim64.dll"
// (32位同理)
```

### Qt UI 层

qrenderdoc/Code/qrenderdoc.cpp

```text
QApplication::translate("qrendertest", ...);
qInfo() << "QRenderTest initialising.";
session.configData().name = "QRenderTest";
parser.setApplicationDescription(tr("Qt UI for RenderTest"));
```

qrenderdoc/Windows/MainWindow.cpp

```text
QString text = prefix + lit("RenderTest ");
```

qrenderdoc/renderdocui\_stub.cpp

```text
wcscat_s(curFile, 511, L"qrendertest.exe");
```

### 其他标识符

|文件|修改内容|
| -----------------------------------------------| ----------------------------------------------------------------------------------|
|renderdoc/driver/gl/wgl\_platform.cpp|renderdocGLclass → rendertestGLclass|
|renderdoc/data/renderdoc.rc|FileDescription、InternalName、OriginalFilename、ProductName 全部改为 RenderTest|
|qrenderdoc/Code/pyrenderdoc/PythonContext.cpp|static wchar\_t program\_name[] \= L"qrendertest|

### 输出文件重命名

在构建属性中，记得更改显式设置\<TargetName\>和\<PrimaryOutput\>

![](assets/v2-12a744f95841d1f2db21e50803fbd030_r-20260307124817-x0vau6i.jpg)​

## 用AI来给技术点总结以下就是

|技术点|说明|
| ---------------------------| -------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Replay Marker 机制|DLL 通过查找宿主进程的导出符号 \<basename\>\_\_replay\_\_marker 判断是否为 replay 模式，不匹配则注入 GPU 钩子导致崩溃|
|CREATE\_SUSPENDED 注入|RenderDoc 用挂起方式创建目标进程，注入 DLL 后再恢复，这要求 launcher 有不低于目标进程的权限|
|Named Kernel Objects|命名事件、命名管道、共享内存的名称都是进程间协议的一部分，必须一致|
|UAC Manifest|.vcxproj 的 \<UACExecutionLevel\>RequireAdministrator\</UACExecutionLevel\> 等同于在清单中写 requestedExecutionLevel level\="requireAdministrator"|
|vcxproj 输出名控制|实际输出文件名 \= \$(TargetName)\$(TargetExt)，改 RootNamespace 不影响输出名|
|[CMake RDOC_BASE_NAME](https://zhida.zhihu.com/search?content_id=271088358&content_type=Article&match_order=1&q=CMake+RDOC_BASE_NAME&zhida_source=entity)|该变量通过预处理器宏 STRINGIZE(RDOC\_BASE\_NAME) 传入 C++ 代码，影响运行时字符串拼接逻辑|
