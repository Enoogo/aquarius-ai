<div align="center">

<img src="logo.png" width="120" alt="Aquarius AI">

# Aquarius AI

**Android 上的 AI 手机自动化引擎（定制改版）**

版本 **2.4.0**（versionCode 25） · 包名 `com.ai.phoneagent.aquarius`

仓库 <https://github.com/Enoogo/aquarius-ai> · 联系 <enoogo@qq.com>

</div>

---

用一句自然语言描述目标，AI 会看懂屏幕、规划步骤，并通过无障碍服务替你点按、滑动、输入。
本项目改自开源项目 [Aries-AI](https://github.com/ZG0704666/Aries-AI)，在保留全部核心能力的基础上，
重做了悬浮窗、截图存档、设置体系与整套 Material Design 3 交互，可与官方原版同时安装。

逐版改动见 [CHANGELOG.md](./CHANGELOG.md)，开发者交接笔记见 [HANDOVER.md](./HANDOVER.md)。

---

## 功能总览

| 能力 | 说明 |
| --- | --- |
| **自然语言执行任务** | 一句话下发目标，Agent 循环「截图 → 交给模型 → 解析动作 → 执行」逐步推进，支持步数上限、超时与失败重试 |
| **元素级点击** | 模型只需给出控件文字，App 从无障碍 UI 树里解析 `bounds` 算出真实中心点，比纯坐标点击稳得多 |
| **双模式对话** | 「任务模式」把输入当目标交给 Agent 执行；关掉后退化为普通聊天，支持 Markdown、代码高亮、公式与附件 |
| **悬浮窗实时日志** | 302×238dp 常驻小窗，高密度信息流，完整展示 AI 每一步的返回内容与「当前动作」 |
| **悬浮窗内下发任务** | 右上角「＋」展开内嵌输入框，回车即执行，不用回主界面 |
| **悬浮窗位置记忆** | 位置与尺寸自动记住，关掉窗口、退出应用后再次打开仍在原处；「隐藏 / 显示」在同一点位来回切换 |
| **截图存档** | 每一步发给模型的画面都会存下来，任务日志里能逐张回看，设置里可统览、清理或改存到相册 |
| **用户接管保护** | 检测到真实手指触摸立即暂停注入，停手 1 秒后重新截图再决策，不跟你的操作打架 |
| **任务历史** | 每个任务（含暂停、失败）都落成一条会话，附带完整操作日志与该任务的截图带 |
| **虚拟屏隔离** | 基于 Shizuku 的独立显示 + 定向输入，尽量减少任务对主屏的干扰（可选） |
| **多种模型接入** | 默认 DeepSeek 官方接口，另支持任意 OpenAI 兼容端点、本地模型与通行证登录 |
| **Material Design 3** | M3 配色与组件、shared axis 转场、Predictive Back 返回手势、深浅主题与 5 套强调色 |
| **中文 / English** | 设置里一键切换，即时生效，英文文案为原生量级的重写而非直译 |

---

## 对话与任务

- **两种输入语义**：开启「任务模式」（默认开启）时，输入框内容是交给 Agent 的目标；关闭后是普通聊天，同样支持流式输出、Markdown、代码块与附件。
- **新建对话**：抽屉里的「新建对话」，以及**在主页输入框为空时直接点发送按钮**——两者等价。
- **附件**：图片、文档（PDF / Office）可直接放进对话；图片会以多模态方式交给模型。
- **会话管理**：长按会话可重命名、删除；抽屉里可搜索历史。

## Agent 执行链

```
用户输入目标
  → 新建会话 + 任务记录（runId）
  → 悬浮窗显示（若开关关闭会自动打开）
  → 循环：等用户停手 → 截图并归档 → 组提示词 → 调用模型 → 解析动作 → 执行
       动作类型：Tap / Swipe / Input / Back / Home / Wait / Open App …
  → 结束：成功 / 失败 / 用户中止，结果与日志落库
```

- **步数、超时、重试**在 `AgentConfiguration` 里配置，默认值针对手机场景调过。
- **动作解析**基于模型输出的 `do(...)` 语法，`element_text` 优先于坐标。
- **日志**按 `runId` 精确归属，同时推给悬浮窗与主界面，并写入 `aries_tasks.db`。

## 悬浮窗

| 部分 | 行为 |
| --- | --- |
| 状态行 | 显示当前阶段（执行中 / 等待模型 / 已暂停 / 已结束），暂停时变红 |
| 日志流 | 步骤号 + 标签 + 全文，单条最长 6000 字，保留最近 300 行 |
| 「＋」（右上） | 展开内嵌输入框下发新任务；触摸优先级最高，字号调小也点得中 |
| 「结束任务」（左下） | 只结束任务，窗口保留，可以直接看日志或下发下一个任务 |
| 「隐藏」（右下） | 收起内容窗，只留一个可拖动的「显示」，出现在刚刚「隐藏」所在的位置 |
| 拖动 / 缩放 | 整体拖动 + 四角拖拽缩放（热区半径可配，`0` 表示关闭）；位置与尺寸自动记忆 |
| 外观 | 状态行/正文/输入框、结束任务、隐藏、＋ 四组字号可调，边框颗粒可关 |

> **关于开关**：设置里的「悬浮窗」开关表示*功能是否开启*。点「隐藏」不等于关闭——窗口只是收起来了，
> 屏幕上还留着一个「显示」，所以开关仍然是「开」。

## 截图与存储

- **每一步都留档**：Agent 每轮截图都会写入存档（默认应用内部，自动保留最近 200 张），并把文件名记进当日志。
- **任务日志里看**：历史记录 → 展开「查看操作日志（N 条）」→ 日志下方就是本次任务的截图带，点开为原图。
- **设置 → 存储**（在「振动」下方）：网格浏览全部截图、全屏查看、单张删除、一键清理，并显示张数与占用空间。
- **存放位置可切换**：
  - *应用内部*（默认）：仅本应用可见，随卸载清除；
  - *手机本地文件夹*：写入相册 `Pictures/AquariusAI`，任意图库应用可打开，Android 10+ 无需任何存储权限。

## 设置

| 分组 | 内容 |
| --- | --- |
| 模型与 API | 接入方式（DeepSeek 官方 / OpenAI 兼容 / 本地 / 通行证）、API Key、连通性检查、模型名 |
| 外观 | 深浅主题、5 套强调色、界面密度、语言（中文 / English） |
| 悬浮窗 | 开关、边框颗粒、四角热区半径、四组字号 |
| 振动 | 全应用统一的一种轻触震动，可整体关闭 |
| 存储 | 截图存档的浏览、清理与存放位置 |
| 自动化 | 执行模式（前台 / 虚拟屏）、自动确认、无障碍与悬浮窗权限入口 |
| 关于与帮助 | 版本、检查更新、改动日志、源码、用户协议、开源许可、反馈、联系方式 |

## 交互与动效（Material Design 3）

- **返回 = Predictive Back + 常驻首页**：设置二级页是叠在常驻首页之上的覆盖层，返回手势中跟手把它右推、微缩、起圆角并抬升，底下的首页同时从微缩放大归位——**要返回到的界面在松手前就真实可见**，无需等动画结束才渲染。松手滑出屏外、中途取消平滑回弹。返回按钮与手势走同一条动画链，符合 Android 13+ 的手势预期。
- **设置页返回不丢状态**：首页列表常驻，返回后停留原来的滚动位置；顶部留白恒定，不纵向掉落、不回到顶端。
- **底部导航 = M3 Navigation Bar**：「历史记录 / 主页 / 设置」标签栏常驻**屏幕底部**，为界面上部腾出完整的内容空间；圆角 `surfaceContainer` 容器 + 药丸形 active indicator，切换时**指示器用 spring 平滑滑动过去**而非跳变。各页面内容已为底部标签栏预留空间，互不遮挡。
- **控件 = M3 标准件**：返回为 `IconButton` + Material Symbols，卡片/按钮/开关统一为 M3 填充面。
- **触感 = 一种手感**：标签页切换、按钮、开关、列表长按、悬浮窗按钮，全部是同一种系统轻触震动。

## 模型接入

| 方式 | 说明 |
| --- | --- |
| **DeepSeek 官方**（默认） | Base URL `https://api.deepseek.com/v1/`，默认模型 `deepseek-chat`，只需填 API Key |
| **OpenAI 兼容** | 自定义 Base URL 与模型名，可接任意兼容服务；需要图片理解能力时请选支持视觉的模型 |
| **本地模型** | 设备端推理，离线可用（隐藏入口解锁后出现） |
| **通行证登录** | 原版账号体系（隐藏入口解锁后出现） |

> 手机自动化需要模型“看图”，建议选择支持图片输入的模型；纯文本模型会退化为仅凭无障碍 UI 树决策。

---

## 快速开始

### 安装

1. 下载并安装 `Aquarius-AI-2.4.0-arm64.apk`（arm64-v8a，Android 10 及以上）。
2. 若曾装过其它签名的同包名版本，请先卸载再安装。

### 首次使用

1. 打开 App，按引导授予**无障碍服务**与**悬浮窗**权限。
2. 设置 → 模型与 API：选择接入方式并填入 API Key，点「检查连接」。
3. 回到主页，输入目标（例如「打开超星学习通并完成题目」），点发送。
4. 悬浮窗会显示每一步的执行过程；任务结束后可在历史记录里回看日志与截图。

### 权限

| 权限 | 用途 | 必需 |
| --- | --- | --- |
| 无障碍服务 | 读取界面树、注入点击/滑动/输入 | 是 |
| 悬浮窗（显示在其他应用上层） | 悬浮窗日志与「隐藏 / 显示」标签 | 是 |
| 通知 | 任务状态通知 | 可选 |
| Shizuku | 虚拟屏隔离与高权限输入 | 可选 |
| 振动 | 轻触反馈 | 可选 |

> 本应用不含任何语音功能，因此**不申请麦克风权限**。

---

## 技术架构

```
:app                  唯一 application 模块
  ├─ core/agent        Agent 数据模型
  ├─ core/automation   日志广播桥（runId 归属）
  ├─ core/cache        截图管理器 + 截图存档（ScreenshotArchive）
  ├─ core/executor     动作执行（tap/swipe/input/back…）
  ├─ core/parser       模型输出解析
  ├─ core/settings     AppUiPrefs（同步偏好）+ Haptics（唯一触感入口）
  ├─ core/utils        UI 树解析与元素定位
  ├─ data              Room（会话、任务）+ DataStore + KeyStore
  ├─ ui                Compose 界面（主页 / 抽屉 / 消息 / 输入栏 / 设置）
  └─ vdiso             Shizuku 虚拟屏
:core:common / :core:designsystem / :core:prompt / :core:shizuku
:feature:settings / :feature:updates
```

| 存储 | 名称 | 内容 |
| --- | --- | --- |
| Room | `aries.db` | 会话与消息（历史库名，不可改名） |
| Room | `aries_tasks.db` | 任务记录（runId 主键、目标、状态、步骤、日志） |
| DataStore | `app_preferences` | 模型配置、主题、开关 |
| SharedPreferences | `aquarius_ui_prefs` | 振动、悬浮窗位置与字号、热区、颗粒、截图存放位置 |

截图存档默认位于应用私有目录 `files/screenshots`，可在「设置 → 存储」切换到 `Pictures/AquariusAI`。

---

## 从源码构建

| 项 | 版本 |
| --- | --- |
| JDK | 17 |
| Gradle | 9.4.1 |
| AGP / Kotlin | 9.2.1 / 2.4.10 |
| compileSdk / targetSdk / minSdk | 37 / 36 / 30 |
| Build-Tools | 37.0.0 |

```bash
# 1) 指定 SDK（local.properties）
echo "sdk.dir=/path/to/android-sdk" > local.properties

# 2) 编译 Release
./gradlew :app:assembleRelease
#    产物：app/build/outputs/apk/release/app-release-unsigned.apk

# 3) 16KB 页对齐（Android 15+ 必需，注意是 -P 16）
zipalign -P 16 -f 4 app-release-unsigned.apk aligned.apk

# 4) 签名（V1 + V2 + V3）
apksigner sign --ks release.jks --ks-key-alias <alias> aligned.apk

# 5) 自检
apksigner verify aligned.apk && zipalign -c -P 16 4 aligned.apk
```

图标资源由脚本生成：`python3 tools/gen_icons.py`（源图 `aquarius_logo_smaller.png`）。

---

## 已知限制

- **未做真机自动化测试**：虚拟屏链路依赖 Shizuku 与具体 ROM，行为差异较大。
- **个别 ROM 收不到触摸事件**：少数深度定制系统不回调 `TYPE_TOUCH_INTERACTION_*`，此时「检测到手动操作」不会触发。
- **悬浮窗内输入依赖窗口焦点**：少数 ROM 拒绝给悬浮层派发输入法，点一下输入框通常可唤起键盘。
- **热区不设上限**：四角热区填得比窗口还大时整窗都会变成缩放区（「＋」「结束任务」「隐藏」仍可点），改小即可。
- **模型能力决定成功率**：完成度取决于模型、目标 App 与网络，不保证 100%。

---

## 常见问题

**Q：能和官方 Aries AI 同时装吗？**
能。包名是 `com.ai.phoneagent.aquarius`，数据沙盒、FileProvider、Shizuku 授权全部独立。

**Q：覆盖安装旧版要卸载吗？**
同签名可直接覆盖。若提示「应用未安装」，多半是签名不一致，卸载后重装即可。

**Q：桌面图标还是旧的？**
系统会缓存图标，长按图标 → 编辑，或重启桌面。

**Q：关掉悬浮窗开关，任务还会跑吗？**
会。开关只控制窗口是否显示；开始新任务时会自动显示窗口并同步开关。

**Q：点了「隐藏」，为什么开关还是开的？**
因为它没有被关掉——内容窗收起了，但屏幕上还有一个可拖动的「显示」，功能仍在运行。

**Q：截图会不会一直占用空间？**
应用内部模式最多保留最近 200 张并自动淘汰旧图；随时可在「设置 → 存储」一键清理，或改为存到相册自行管理。

---

## 许可证与合规

- 本项目基于 [Aries-AI](https://github.com/ZG0704666/Aries-AI) 修改，原项目采用 **AGPL-3.0-only**，本项目沿用同一许可证，全文见 [LICENSE](./LICENSE)。
- 原始版权声明保留在 [NOTICE](./NOTICE)，请勿删除。
- 按原项目 [TRADEMARK.md](./TRADEMARK.md) 要求，本项目已重命名为 Aquarius AI、更换图标与包名，不以 Aries AI 名义分发，也不暗示与原作者存在官方关系。
- 使用本软件执行自动化操作时，请自行确认目标应用的服务条款与当地法律法规。

---

<div align="center">

改自 [Aries-AI](https://github.com/ZG0704666/Aries-AI) · AGPL-3.0-only

</div>

## ⭐ Star History

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Enoogo/aquarius-ai/reposcope/assets/reposcope/star-history-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Enoogo/aquarius-ai/reposcope/assets/reposcope/star-history.svg" />
  <img alt="Star History Chart" src="https://raw.githubusercontent.com/Enoogo/aquarius-ai/reposcope/assets/reposcope/star-history.svg" />
</picture>
