<p align="center"><img src="assets/seatora-mark.png" width="48" height="48" alt=""></p>

<h1 align="center">Seatora 共席</h1>

<p align="center">
  <strong>带个想法入席，和 AI 伙伴一起创作。</strong><br>
  一位伙伴打样，另一位唱反调。你们围着同一份草稿推敲，把各自最好的想法留在下一版里。
</p>

<p align="center">
  <a href="#让几位伙伴一起讲明白"><img src="docs/badges/multi-agent-zh.svg" alt="多智能体协作"></a>
  <a href="#和一个伙伴一起操作"><img src="docs/badges/generative-ui-zh.svg" alt="生成式 UI"></a>
  <a href="#数据存在哪里"><img src="docs/badges/local-first-zh.svg" alt="本地优先"></a>
  <a href="#创作方向"><img src="docs/badges/rsi-zh.svg" alt="递归自我改进"></a>
  <a href="#创作方向"><img src="docs/badges/code2video-zh.svg" alt="代码生成视频"></a>
</p>

<p align="center"><a href="https://github.com/ababdotai/seatora-releases/releases/latest"><strong>立即使用！</strong></a> · <a href="#用户指南">用户指南</a> · <a href="README.md">英文版</a></p>

![从一条作品消息分出新讨论，左边是附有数据表的修订草稿，右边是正在操作的手机预览](docs/screenshots/queue-workspace.png)

## 用户指南

### 从一个问题开始

1. 打开「连接设置」，给搭档配置模型接口，或选用本机已登录的 Codex 或 Claude Code。点「测试连接」，看到回复后保存。测试会发送一个简短问题，可能产生少量费用。
2. 新建讨论，写下想法或附上材料，告诉主持创作的伙伴你们要为谁做这件作品。主题可以留空，首轮对话后会自动命名。
3. 在房间菜单选「用讨论创作网页」，也可以直接在聊天里提出要求。伙伴可以先用一张交互卡确认听众和重点。开发版会在右侧逐步显示正在生成的网页。点聊天里的作品卡能回到当时的版本，点预览中的铅笔可从这一版继续修订。

### 分享一版作品

开发版可以在预览工具栏选择「分享此版本」。使用作者发布密钥确认后，复制链接发给读者，对方就能在浏览器里操作网页。每次分享只上传所选版本的成品网页、配图和公开引用。取消分享后，原链接失效。

### 让几位伙伴一起讲明白

一桌人可以有不同的脾气。想找人检查假设，请爱抠前提的 DeepSeek 入席。想知道哪里写得绕，请惜字的 Claude 来试读。

![伙伴列表里的角色卡，每张卡片都有立绘、开场白和邀请入口](docs/screenshots/ai-companions.png)

[立绘作者 ZipZipPipe](https://www.pixiv.net/users/18604994) · [DeepSeek 角色原型与二次设计署名](https://www.bilibili.com/video/BV1tE9XBbErS/)

- **聊给谁听。** 默认发给房间里已配置的伙伴，用 `@` 点名。邀请时选「加入讨论」，她能接着房间里的公开消息说；选「独立看看」，她只收到当前问题和你选的摘记。想知道陌生读者能否看懂时，给她看作品，再听她用自己的话复述。
- **谁来接话。** 开发版在「工具 → 群聊接话」中提供按需接话。配置 OpenRouter 后，Perplexity Decider v1.3 根据刚说过的话决定由谁补充、引用哪一句，或停下来等你。输入框显示「按需接话」或「按席位顺序」，点击可查看设置。展开一条用户消息下的「发言记录」可回看决定。
- **何时分工。** 需要分头创作、核查或试读时，打开「团队分工」。主持人提出人选，你可以改派、调整读者背景或跳过试读。想让团队按分工连续完成这些步骤，可以开启自动执行。普通讨论和分析可以一直留在聊天里。
- **把岔开的问题放到旁边。** 选中原文点「引用」会带回主对话，点「回复」会打开独立的侧边话题，点「摘记」则留在本房间备查。侧聊里可请原消息的伙伴接着回答，也可选择「仅留言」。

### 和一个伙伴一起操作

伙伴可以直接在回复里放入可调整的步骤、滑杆、选项和表格。拖动滑杆会即时更新本地结果，点击「提交给伙伴」才把你的选择交给她。后续修改出现在新的回复里，仍可回看上一次的内容与选择。

| 想做的事 | 可以怎么做 |
| --- | --- |
| 挑选适合的伙伴 | 左侧「AI 伙伴」有 12 位伙伴的角色卡，可搜索「考据」或「反方」。一个房间最多容纳 6 个席位。 |
| 对照来源和材料 | 在「工具 → 联网搜索」启用搜索，发送前用地球按钮控制本次是否允许联网。来源按发现顺序显示，点击可在右侧浏览器对照原文。 |
| 在作品里配图 | 在「工具 → 作品配图」查看状态。配置 OpenAI 图像服务后，创作者可按讲解需要生成带图注和替代文本的示意图，单独计费。 |
| 发文件或截图 | 直接粘贴或选择多个附件，每条消息合计最多 32 MB。回复者姓名旁的送达记录说明她收到了原件、提取的文字，还是只看到了文件信息。 |
| 继续一段旧讨论 | 用左侧刻度跳到历史问题，用 `⌘K` 搜索房间。最近讨论支持排序、多选、导出 Markdown 和删除。开发版还可点消息下方的「分支」，从这句话另开讨论。 |
| 更快输入 | 浅灰文字是输入建议，按 Tab 接受。开发版可在「工具 → 输入预测」更换预测模型、关闭空白时推荐或停用预测。 |
| 个人资料与桌面更新 | 点击左下角头像可改名称、头像与封面。侧栏的循环箭头可检查新版、查看版本信息并下载安装包。 |

### 创作方向

- **递归自我改进**关心的是，团队能否从一轮轮试读和修订里积累经验，把学到的东西带进下一件作品。
- **代码生成视频**是共席想尝试的另一种表达方式。用代码编排节奏、动效和镜头，让交互作品也能讲成一部短片。

### 数据存在哪里

讨论、摘记、作品和附件保存在本机。浏览器版与桌面版各有独立的数据目录。共享席位可读本房间已公开的消息，房间之间独立。侧边话题中的往来保留在话题里。

调用模型时，当前问题和席位获准读取的内容会发给对应服务。输入预测会使用当前草稿和对话片段，群聊接话会把问题节选、席位角色和相关发言交给 OpenRouter。联网工具会把关键词或选中的网址发到 DeepSeek。界面中填写的密钥只在本机服务进程中保存，长期使用可配置本机环境变量。[接入模型](#接入模型) · [数据与边界](#数据与边界)

### 安装与更新

安装问题可以在[反馈区](https://github.com/ababdotai/seatora-releases/issues)留言。

从[最新发布页](https://github.com/ababdotai/seatora-releases/releases/latest)的附件中选择安装包。

| 电脑 | 下载与安装 |
| --- | --- |
| Apple 芯片的 Mac | 下载文件名以 `macOS-arm64.dmg` 结尾的磁盘映像，打开后把 Seatora 拖进「应用程序」。 |
| 64 位 Windows（x64） | 下载文件名以 `Windows-x64-Setup.exe` 结尾的安装程序，双击运行。 |

当前 Mac 安装包使用本地签名，尚未经过 Apple 公证。Windows 安装包未签名。

<img src="assets/update-download.svg" alt="绿色圆形中的白色下载符号" width="34" align="left">

桌面版每次启动时检查更新，持续运行时每 24 小时再查一次。左下角设置上方的循环箭头也可以手动检查。有新版时，它会变成绿色圆形下载图标。点击图标查看版本，再选「下载更新」和保存位置。从 v0.1.3 起，通过文件大小和 SHA-256 校验后，Mac 会自动打开磁盘映像，Windows 会启动安装向导，在系统窗口内完成安装即可。如果系统未能打开安装包，还可以打开所在文件夹。

<br clear="all">

## 开发者指南

以下命令在 Seatora 源码工作区运行。本发布仓库提供桌面安装包和校验信息。

### 快速启动

准备 Node.js 22.13 或更高版本和 npm，在仓库根目录安装依赖并启动服务。

```sh
npm ci
npm run dev
```

打开 [Seatora 工作台](http://127.0.0.1:5178/)。Vite 在 5178 提供前端并代理本机 API 到 4318。遇到加载问题可检查[本地服务状态](http://127.0.0.1:5178/api/health)。运行 `npm run desktop` 会构建并打开 Electron 窗口。要在浏览器里运行生产构建，先停止开发服务，再执行 `npm run build` 和 `npm start`，访问 [4318 端口](http://127.0.0.1:4318/)。

### 作品、角色与上下文

创作者先找出材料里最难讲清的一处因果、结构或差异，再决定用什么顺序讲、让读者动手试什么。排版与留白用来引导注意力，颜色在场景切换时标识同一对象，动效帮助读者跟踪变化。当前网页由创作者描述内容和交互参数，经服务端校验后用 HTML、CSS 和 JavaScript 渲染。需要本机 Python 3 才能运行随项目安装的 UI/UX Pro Max 设计库。每个作品版本的「创作记录」列出实际采用的设计风格与配图。网页渲染（`server/artifact.mjs`） · [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/f2f7266b07805025421611656045e9b44b41e2eb)

| 职责 | 应当得到的输入 | 对创作有用的输出 |
| --- | --- | --- |
| 创作 | 作者意图、原始材料、目标听众和当前版本 | 一份有明确解释顺序、读者可以操作的作品 |
| 独立试读 | 读者可见的成品和听众背景。作者提示词与预期答案留在创作侧 | 独立复述、疑问、误解，以及在哪一步产生 |
| 核查 | 具体主张和获准使用的材料或证据 | 有出处的纠正意见，或尚缺的证据 |
| 修订 | 批注、当前版本、相关材料与允许改动的范围 | 针对具体问题的新版本，供再次试读 |

角色按任务分配，一位创作者就能完成作品。试读的价值来自信息差。如果试读者已知道作者想证明什么，她就可能凭上下文补全作品漏掉的一步。每轮由服务端按席位组装输入。讨论和网页已可在同一工作区打开；指向内容块的多人批注、读者自助讲解与作品动态属于设计方向。角色分配（`server/agent-team.mjs`） · 团队执行（`server/team-workflow.mjs`） · 上下文选择（`server/domain.mjs`）

### 聊天交互与群聊调度

服务端将任务描述转换为 A2UI 消息。Vue 使用项目的组件目录渲染，在当前回复里逐步显示控件；一次提交作为标准 `action` 发给所属席位。一次修订产生新回复，已经完成的回复保留各自的界面快照。服务端交互会话（`server/surface-session.mjs`） · 任务卡渲染（`src/components/TaskSurface.vue`） · A2UI 设计说明（`docs/a2ui-integration-plan.md`）

开发版通过 OpenRouter 的 Decisions API 选择群聊发言人，每次根据上一条实际回复继续判断。日常群聊每条用户消息合计最多三次发言，明确要求各自作答时每位一次。直接点名、侧边话题和作品修订走指定席位。没有决策服务时，房间仍可按席位顺序群发。配置密钥后可执行 `node scripts/check-discussion-floor.mjs`，用八组虚构对话实测决策模型。发言调度（`server/discussion-floor.mjs`） · [OpenRouter Decisions API](https://openrouter.ai/docs/guides/features/decisions)

### 接入模型

支持兼容 OpenAI 的接口和 Anthropic 消息接口。服务地址填到版本前缀，例如 `https://api.openai.com/v1`。Anthropic 同时接受根地址和已带 `/v1` 的地址。兼容服务需支持 SSE 文本流。服务端只允许本机接口使用 HTTP，远端接口使用 HTTPS。

在仓库根目录将 `.env.example` 复制为 `.env`，只填写用到的变量。服务启动时载入，已导出的同名环境变量优先。macOS 安装版从 Finder 或 Dock 启动时会通过交互式登录 zsh 读取已导出的模型设置。修改变量后重启应用。在「连接设置」中读取模型列表、选择实际可用的模型 ID，然后测试并保存。读取模型列表与实际发送是两个独立的请求。

<details>
<summary>各服务支持的密钥变量与读取顺序</summary>

下表从左到右依次尝试。切换到聚合平台后只会读取对应平台的密钥。普通 Kimi 与 Kimi 编程接口各用各的凭据。

| 服务 | 优先读取 | 兼容名称 |
| --- | --- | --- |
| GPT | `OPENAI_API_KEY` | `GPT_API_KEY`、`CHATGPT_API_KEY`、`OPENAI_KEY`、`OPENAI_APIKEY`、`GPT_KEY` |
| Claude | `ANTHROPIC_API_KEY` | `ANTHROPIC_AUTH_TOKEN`、`CLAUDE_API_KEY`、`ANTHROPIC_KEY`、`ANTHROPIC_APIKEY`、`CLAUDE_KEY` |
| Gemini | `GOOGLE_API_KEY` | `GEMINI_API_KEY`、`GOOGLE_GENERATIVE_AI_API_KEY`、`GEMINI_KEY`、`GEMINI_APIKEY` |
| DeepSeek | `DEEPSEEK_API_KEY` | `DEEP_SEEK_API_KEY`、`DEEPSEEK_KEY`、`DEEPSEEK_APIKEY` |
| 通义千问 | `DASHSCOPE_API_KEY` | `ALIBABA_API_KEY`、`QWEN_API_KEY`、`DASHSCOPE_KEY`、`DASHSCOPE_APIKEY`、`QWEN_KEY` |
| 智谱国内接口 | `ZAI_API_KEY` | `ZHIPUAI_API_KEY`、`ZHIPU_API_KEY`、`BIGMODEL_API_KEY`、`GLM_API_KEY`、`GLM_KEY`、`GLM_APIKEY` |
| Kimi · Moonshot | `MOONSHOT_API_KEY` | `MOONSHOTAI_API_KEY`、`MOONSHOT_KEY`、`MOONSHOT_APIKEY` |
| 豆包 | `ARK_API_KEY` | `VOLCANO_ENGINE_API_KEY`、`VOLCENGINE_API_KEY`、`DOUBAO_API_KEY`、`ARK_APIKEY`、`DOUBAO_KEY` |
| MiniMax | `MINIMAX_API_KEY` | `MINI_MAX_API_KEY`、`MINIMAX_KEY`、`MINIMAX_APIKEY` |
| Grok | `XAI_API_KEY` | `GROK_API_KEY`、`XAI_KEY`、`XAI_APIKEY`、`GROK_KEY` |
| Meta | `MODEL_API_KEY` | `META_MODEL_API_KEY`、`MUSE_SPARK_API_KEY` |
| Mistral | `MISTRAL_API_KEY` | `MISTRALAI_API_KEY`、`MISTRAL_KEY`、`MISTRAL_APIKEY` |
| Kimi 编程接口 | `KIMI_API_KEY` | `KIMI_CODE_API_KEY`、`KIMI_CODING_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` | `OPENROUTER_KEY`、`OPENROUTER_APIKEY`、`OPEN_ROUTER_API_KEY` |
| ZenMux | `ZENMUX_API_KEY` | `ZENMUX_KEY`、`ZENMUX_APIKEY`、`ZEN_MUX_API_KEY` |
| 硅基流动 | `SILICONFLOW_API_KEY` | `SILICONFLOW_KEY`、`SILICONFLOW_APIKEY`、`SILICON_FLOW_API_KEY` |

例如，已导出 `GLM_API_KEY` 和 `GLM_API_BASE` 的用户可以直接使用智谱国内接口。切换到国际 `api.z.ai` 时读取 `ZAI_API_KEY`。普通 Kimi 和 Kimi 编程接口各有独立凭据。切换到聚合平台时，只尝试该平台的变量。自建代理的密钥可与对应的服务地址变量配对，匹配时包含完整路径。

</details>

联网搜索优先用工具页的会话密钥或 `DEEPSEEK_SEARCH_API_KEY`，也可复用与 DeepSeek 官方地址匹配的连接。每席每次回复最多调用三次，同轮相同的成功查询可复用。群聊接话使用 `OPENROUTER_API_KEY` 或 OpenRouter 模型连接的会话密钥。作品配图可复用 OpenAI 官方连接或 `OPENAI_API_KEY`。[DeepSeek 搜索接口](https://api-docs.deepseek.com/zh-cn/guides/search/)

### 使用本机 Claude Code / Codex

先通过 `claude auth login` 或 `codex login` 登录客户端，在「连接设置」中为 Claude 或 GPT 选择对应客户端，依次检测、测试并保存。Seatora 复用 CLI 登录，每轮创建临时工作目录，仅传递本席可见的材料与历史。模型 API 的密钥不会注入 CLI。必要时通过 `SEATORA_CLAUDE_BIN` 或 `SEATORA_CODEX_BIN` 指定可执行文件。

Claude 使用安全模式、空工具集与临时会话。Codex 使用只读沙箱，并关闭 shell、插件与用户工具配置。缺少隔离参数会提示更新客户端。联网搜索和网页读取由 Seatora 执行。[Codex 非交互模式](https://learn.chatgpt.com/docs/non-interactive-mode) · [Claude Code 程序化调用](https://code.claude.com/docs/en/headless)

### 网络与代理

模型请求支持 `http_proxy` / `https_proxy` 和大写版本，以及 `NO_PROXY`。没有环境代理时，macOS 自动读取 HTTP/HTTPS 系统代理（不执行 PAC 脚本）。也可在 `.env` 设置 `SEATORA_PROXY=http://127.0.0.1:端口`，或设为 `direct` 禁用代理，然后重启服务。环境代理优先于系统代理；localhost / 127.x.x.x / ::1 的本地模型请求始终直连。

连接失败会显示 DNS、超时、拒绝连接、TLS 或连接中断的具体类别，不回显密钥或代理密码。读取模型列表成功只证明目录接口可达，不代表指定模型已具备调用权限。

### 数据与边界

浏览器版数据在 `.data/seatora.sqlite`（含 SQLite WAL 文件）；可通过 `SEATORA_DATA_DIR` 更改。桌面版在 Electron 的 `userData/workspace`，Mac 通常是 `~/Library/Application Support/Seatora/workspace`。两种启动方式的数据库互相独立。停止服务后再备份整个数据目录。

- `Participant` 保存稳定名称和来源；`Seat` 保存本次角色与信息范围；`Room` 保存讨论；`Run` 保存实际执行及来源记录。
- 独立席位每次仅收到本次问题和选定摘记，不含房间历史（也不保留该席位之前的问答）。它发出的回复会显示在房间中，并可被后续共享席位参考。
- 共享席位可看到本房间的成功消息，包括独立席位已经公开的回答。后续共享席位能看到本轮先前的回答。群聊接话开启且可用时会动态安排共享席位，关闭或缺少密钥时按所选顺序群发。
- 房间之间不自动共享历史或长期记忆；摘记仅在原房间内可用。分支是用户明确复制的房间快照，之后独立演化。
- 聊天与材料作为 用户消息中的 JSON 数据传给模型，不提升为系统指令；开启联网时，服务端只执行限定的网页搜索和结果读取。系统提示不是安全隔离的全部依据。
- 旧示例的完整快照保留在数据库工作区的 `legacyArchive` 中，不通过接口或界面展示，也不发送给模型。混合房间中的真实消息和摘记继续保留；包含旧示例上下文的运行记录仅留归档，不能重试。
- 本地接口检查主机名、请求来源和写操作标头，适用于个人本机运行；没有多用户认证，不应直接暴露到公网。
- 单页面同时运行一轮；单房间服务端锁防止运行期间改席位或分叉。第二个客户端的界面没有实时广播，但后端会拒绝冲突修改；刷新可恢复最新状态。

### 验证

```sh
npm test                 # 上下文边界、API 协议、持久化、错误与取消
npm run build            # 类型检查与生产构建
npm run test:e2e         # 在本机 Chrome 和临时数据库中运行浏览器测试
npm run test:desktop     # 构建后启动 Electron 验证桌面窗口和本机服务
```

API 与浏览器测试使用本机协议测试服务，不消耗真实模型额度。真实模型的连接、作品交付及附件支持需按服务和模型另行验证。附件验证记录（`docs/attachment-verification-2026-12-03.md`）

### 桌面版发布

更新源为 [Seatora Releases](https://github.com/ababdotai/seatora-releases/releases)。发布者在该仓库创建以 `vX.Y.Z` 标记的正式 Release，并设为 Latest。安装包名使用对应版本和架构，例如 `Seatora-1.2.3-macOS-arm64.dmg`、`Seatora-1.2.3-macOS-x64.dmg`、`Seatora-1.2.3-macOS-universal.dmg` 或 `Seatora-1.2.3-Windows-x64-Setup.exe`（Windows 原生 ARM64 使用 `arm64`）。打包时将应用版本设为相同的 `X.Y.Z`。

用最终安装包生成校验清单，将生成的 `seatora-update.json` 与安装包放入同一次 Release。应用优先读取这份清单；未提供清单时读取 GitHub 发布附件的 SHA-256 和文件大小。

```sh
node scripts/release-manifest.mjs v1.2.3 Seatora-1.2.3-macOS-arm64.dmg Seatora-1.2.3-Windows-x64-Setup.exe > seatora-update.json
```
