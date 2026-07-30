# 子进程注入黑名单 —— 设计文档

> 日期：2026-07-29
> 状态：已批准，待实现
> 触发问题：launch Steam 时 `steamwebhelper.exe` 被注入 2691 次、全部失败，UI 被拖死

## 1. 问题

勾选 `Capture Child Processes` 后，RenderZZS hook `CreateProcess`，向**每个**子进程注入捕获 DLL。
对 Steam 这类 CEF 多进程程序会失控：

| 被注入进程 | 次数 |
|---|---|
| `steamwebhelper.exe` | 2691 |
| 其余（sysinfo / driverquery 等） | 6 |

共 2697 次尝试、2839 次失败，报错均为
`renderzzs.dll could not be found in the target process`，速率稳定在约 15 次/秒且不停止。
CEF 子进程生命周期极短或禁止模块枚举，注入注定失败；UI 主线程被数千次同步注入 + 握手拖住，
表现为界面无响应，用户感知为"launch 不了"。

需要一个机制：**指定若干子进程名，命中则跳过注入。**

## 2. 关键约束（决定了整体方案）

**`CaptureOptions` 不能存字符串。** 它通过 `EncodeAsString` / `DecodeFromString`
（`renderdoc/api/replay/capture_options.h:52-81`）按**字节整块**拷贝，并经
`INTERNAL_SetCaptureOptions` 送入目标进程。若在其中放 `rdcstr`，拷贝过去的是堆指针，
在另一进程解引用即野指针崩溃。故该结构必须保持 POD。

现有白名单（`RENDERDOC_CHILD_PROCESS_ALLOWLIST`）已解决过同一问题 —— 用环境变量传字符串。
本设计完全镜像它。

## 3. 已确认的三项决策

| 决策点 | 选择 | 理由 |
|---|---|---|
| 字符串传输 | **环境变量** `RENDERDOC_CHILD_PROCESS_BLACKLIST` | 与白名单一致；子进程自动继承 → 递归注入天然生效 |
| 与白名单优先级 | **黑名单优先，先否决** | 语义直观（"这些绝对不注入"），符合安全默认 |
| 匹配规则 | **小写子串匹配**（`exe路径 + " " + 命令行` 拼接） | 与白名单逐字一致，代码可复用，心智模型统一 |

## 4. 数据流

```
CaptureDialog UI
  ├─ Enable Blacklist (QCheckBox) ──► CaptureOptions.enableBlacklist   (bool, POD 安全)
  └─ BlackList (QLineEdit)        ──► CaptureSettings.childProcessBlacklist (rdcstr)
                                        │  TriggerCapture() 时转为
                                        ▼
                                   EnvironmentModification
                                     mod  = EnvMod::Set
                                     name = RENDERDOC_CHILD_PROCESS_BLACKLIST
                                     value= "steamwebhelper.exe;GameOverlayUI.exe;..."
                                        │
                                        ▼
                        ExecuteAndInject(..., environment, options)
                                        │
                                        ▼
                          目标进程环境（子进程自动继承 ★）
                                        │
                                        ▼
              sys_win32_hooks.cpp :: MatchesChildProcessBlacklist()
```

`enableBlacklist` 存于 CaptureOptions 是为了让"取消勾选"能显式关闭功能，
而非依赖"环境变量是否为空"这种隐式状态。

## 5. 字段归属

| 字段 | 位置 | 类型 | 理由 |
|---|---|---|---|
| `enableBlacklist` | `CaptureOptions` | `bool` | POD 安全；renderdoc 侧需读取 |
| `childProcessBlacklist` | `CaptureSettings` | `rdcstr` | 不可放 CaptureOptions；该结构是 Qt 反射结构、本就含 rdcstr，JSON 持久化自动生效 |

## 6. 实现清单

### 6.1 `renderdoc/api/replay/capture_options.h`

新增字段（置于 `hookIntoChildren` 之后，保持语义邻近）：

```cpp
DOCUMENT(R"(Enable the child-process injection blacklist.

When enabled, child processes matching ``RENDERDOC_CHILD_PROCESS_BLACKLIST`` are not injected into.

Default - disabled

:type: bool
)");
bool enableBlacklist;
```

`renderdoc/core/core.cpp` 的 `CaptureOptions::CaptureOptions()` 中显式初始化
`enableBlacklist(false)`，确保默认行为与现状完全一致。

### 6.2 `renderdoc/os/win32/sys_win32_hooks.cpp`

**新增 `MatchesChildProcessBlacklist`**（紧邻 `MatchesChildProcessAllowlist`，约 334 行前）：

```cpp
// 返回 true = 命中黑名单 = 跳过注入
static bool MatchesChildProcessBlacklist(LPCWSTR lpApplicationName, LPCWSTR lpCommandLine)
{
  if(!RenderDoc::Inst().GetCaptureOptions().enableBlacklist)
    return false;

  wchar_t blacklistBuffer[4096] = {};
  const DWORD blacklistLength = GetEnvironmentVariableW(
      L"RENDERDOC_CHILD_PROCESS_BLACKLIST", blacklistBuffer, ARRAY_COUNT(blacklistBuffer));

  if(blacklistLength == 0)
    return false;

  if(blacklistLength >= ARRAY_COUNT(blacklistBuffer))
  {
    RDCWARN("[RenderZZS ChildBlacklist] value is too long; ignoring blacklist");
    return false;
  }

  rdcstr candidate;
  if(lpApplicationName)
    candidate += strlower(StringFormat::Wide2UTF8(lpApplicationName));
  candidate += " ";
  if(lpCommandLine)
    candidate += strlower(StringFormat::Wide2UTF8(lpCommandLine));

  rdcarray<rdcstr> blockedNames;
  split(strlower(StringFormat::Wide2UTF8(blacklistBuffer)), blockedNames, ';');

  for(const rdcstr &blockedName : blockedNames)
  {
    if(!blockedName.empty() && candidate.contains(blockedName))
    {
      RDCLOG("[RenderZZS ChildBlacklist] target='%s' matched='%s' result=skip",
             candidate.c_str(), blockedName.c_str());
      return true;
    }
  }

  return false;
}
```

**接入 `ShouldInject`**（`sys_win32_hooks.cpp:374`，宽字符版），插在白名单**之前**：

```cpp
static bool ShouldInject(LPCWSTR lpApplicationName, LPCWSTR lpCommandLine)
{
  if(!RenderDoc::Inst().GetCaptureOptions().hookIntoChildren)
    return false;

  if(MatchesChildProcessBlacklist(lpApplicationName, lpCommandLine))   // ★ 新增
    return false;

  if(!MatchesChildProcessAllowlist(lpApplicationName, lpCommandLine))
    return false;
  ...
}
```

**只需改宽字符版本。** ANSI 版 `ShouldInject`（`sys_win32_hooks.cpp:410`）转宽字符后委托给它，
6 个 `CreateProcessA/W`、`API110*` hook 入口全部自动覆盖。

**失败倒向"照常注入"**：环境变量缺失或超长时返回 `false`（不拦），
与白名单缺失时返回 `true`（放行）的保守取向一致。黑名单是可选过滤器，
不应因配置问题意外阻断正常捕获。

### 6.3 `qrenderdoc/Code/Interface/QRDInterface.h`

`CaptureSettings` 新增（置于 `environment` 之后）：

```cpp
DOCUMENT(R"(Semicolon-separated child process names to skip injecting into.

Only takes effect when :data:`CaptureOptions.enableBlacklist` is ``True``.

:type: str
)");
rdcstr childProcessBlacklist;
```

对应 `QRDInterface.cpp` 的 `CaptureSettings::CaptureSettings()` 初始化为空串。

### 6.4 `qrenderdoc/Windows/Dialogs/CaptureDialog.ui`

- Program 组内、`Environment Variables` 行下方新增 `QLineEdit name="blackList"` + 标签 `BlackList`
- Capture Options 组内新增 `QCheckBox name="EnableBlacklist"`，text 为 `Enable Blacklist`，
  紧邻 `HookIntoChildren`（该组用 FlowLayout，由构造函数代码重排）

### 6.5 `qrenderdoc/Windows/Dialogs/CaptureDialog.cpp`

`SetSettings()`（约 923 行）与 `Settings()`（约 972 行）对称补两行：

```cpp
// SetSettings()
ui->EnableBlacklist->setChecked(settings.options.enableBlacklist);
ui->blackList->setText(settings.childProcessBlacklist);

// Settings()
ret.options.enableBlacklist = ui->EnableBlacklist->isChecked();
ret.childProcessBlacklist = ui->blackList->text();
```

`TriggerCapture()`（约 1289 行）在调用 `m_CaptureCallback` 前**追加**环境变量：

```cpp
rdcarray<EnvironmentModification> env = Settings().environment;

if(ui->EnableBlacklist->isChecked() && !ui->blackList->text().trimmed().isEmpty())
  env.push_back(EnvironmentModification(
      EnvMod::Set, EnvSep::NoSep,
      "RENDERDOC_CHILD_PROCESS_BLACKLIST", ui->blackList->text().trimmed()));

m_CaptureCallback(exe, workingDir, cmdLine, env, Settings().options, ...);
```

**追加而非替换** —— 用户手配的环境变量不受影响。仅在勾选且非空时注入该变量，
取消勾选后环境变量根本不出现。

同一函数内 inject 模式分支（约 1217 行 `settings.environment`）同样需要传入 `env`。

### 6.6 SWIG 绑定

无需手改。`CaptureOptions` 与 `CaptureSettings` 的字段由 SWIG 直接解析头文件自动暴露，
新字段将作为 `enableBlacklist` / `childProcessBlacklist` 出现在 Python 侧。

## 7. 兼容性

- `CaptureOptions` 增加一个 `bool` 会改变 `sizeof`，`EncodeAsString` 二进制布局随之变化。
  该编码仅用于**同版本内** UI ↔ 目标进程传递，两侧同时重编译即一致。
- 旧 `.cap` 文件走 JSON 反射路径，缺失字段取默认值（`false` / 空串），可正常加载。
- 默认 `enableBlacklist=false` 保证不改变任何现有行为。

## 8. 验证方案

renderdoc 的 hook 逻辑依赖真实进程树，仓库内无可直接驱动该路径的单测框架，
故以可复现的手工场景验证（判据为 `%TEMP%\RenderZZS\RenderDoc_*.log`）：

1. **Steam 回归（原始 bug）**：黑名单填 `steamwebhelper.exe`、勾选 Enable Blacklist，
   launch `steam.exe`。预期 `steamwebhelper` 注入次数 **2691 → 0**，
   出现 `[RenderZZS ChildBlacklist] ... result=skip`。
2. **父进程不受影响**：`steam.exe` 本体仍 `Capture injection into PID ... succeeded`，
   UI 出现 `steam [PID]` tab 且界面保持响应。
3. **默认行为不变**：不勾选时日志中不出现任何 `ChildBlacklist` 字样，
   注入行为与改动前一致。
4. **持久化**：Save Settings → 重开 qrenderzzs → Load Settings，
   复选框与字符串均正确恢复。

## 9. 明确不做（YAGNI）

- 不做通配符 / 正则匹配 —— 子串匹配已覆盖 exe 名场景。
- 不做黑名单的 GUI 列表编辑器 —— 分号分隔的单行输入与截图需求一致。
- 不改现有白名单的任何行为。
- 不修 `D3D12CreateDevice` hook 递归问题（独立缺陷，见
  `docs/_ZSDoc/target_hook_dll_proxy_result.md` §7）。
