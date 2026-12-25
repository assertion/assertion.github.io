---
layout: post
title: "AI Twitter 热点 · 2026-12-25"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Grok 4.8, xAI, Loop Transformer, Looped ConvNeXt, OpenAI, EIM-1, GPT-Ada, Codex, Claude, Claude Code, Claude Opus 5.6, Anthropic, Google Antigravity, Gemini Helium, Google DeepMind, Alma, yetone, T3 Code, t3os, Perplexity, Perplexity Computer, Pi Roam, Capy, Cursor, build, DHH, Omabot, Devin
lang: zh
translation_key: ai-twitter-hots-2026-12-25
issue: 102
item_count: 10
headline: "Grok 4.8 敲定 1.8T 循环架构、OpenAI 发布 EIM-1 多 Agent 涌现报告；Claude/Antigravity/Perplexity 圣诞放量，Alma MIT 全栈开源"
highlights:
  - label: "循环架构与前沿模型节奏双双提速"
    text: "马斯克确认 Grok 4.8 弃用 1.7T 非循环版本、选定 1.8T Looped 模型并已进入 RL 爬坡阶段，同时启动 3.6T Looped 训练；社区同日也关注到 Looped ConvNeXt 论文以及 OpenAI 约每 4 周部署一代更强内部模型的迭代节奏。"
  - label: "多 Agent 涌现与工程自治进入深水区"
    text: "OpenAI 公布内部多 Agent 团队 EIM-1 完整调查报告；工程侧则密集涌现新范式——T3 Code 用 Webhook 自愈主干替代 Merge Queue，Pi Roam 让五个 Agent 共用白板辩论定方案，Capy 披露 30 天内运行 37,223 个递归自进化 Agent，Cursor（现 @build）与 Omabot 则分享发布后自动巡检与限流实战。"
  - label: "圣诞算力大放送与开源客户端补齐"
    text: "Claude 订阅重置叠加 2x 限额、Google Antigravity 圣诞重置 Gemini 额度且不改周刷新时间、Perplexity 向 Mac App 与 CLI 付费用户赠送 100,000 编程额度；同时，支持统一纳管 Claude Code、Codex 与 pi 的跨平台客户端 Alma 以 MIT 协议全栈开源。"
products: [Grok 4.8, xAI, OpenAI, EIM-1, GPT-Ada, Codex, Claude, Claude Code, Anthropic, Google Antigravity, Gemini Helium, Alma, T3 Code, Perplexity, Pi Roam, Capy, Cursor, Devin]
stats:
  - value: "1.8T / 3.6T"
    caption: "xAI 为 Grok 4.8 选定的 Looped 模型规模（1.8T 进入 RL 阶段，3.6T 启动训练预计约 20 天完成）"
  - value: "100,000"
    caption: "Perplexity 圣诞期间向 Mac App 与 CLI 付费用户赠送的编程额度（credits）"
  - value: "37,223"
    caption: "Capy 内部工程 Harness 在过去 30 天内运行的 Agent 总数（覆盖 157 个 Captain）"
stat:
  value: "1.8T / 3.6T"
  caption: "xAI 为 Grok 4.8 选定的 Looped 模型规模（1.8T 进入 RL 阶段，3.6T 启动训练预计约 20 天完成）"
---

周五的 X 时间线在圣诞假期氛围中依然火力全开：模型侧，xAI 明确为 Grok 4.8 押注 1.8T Looped 架构并同步启动 3.6T 训练，与前一日开源社区的 Loop Transformer 讨论形成共振，OpenAI 则公布内部多 Agent 团队 EIM-1 的完整调查报告并展示 GPT-Ada 与 Codex 实战；工具与生态侧，Claude、Google Antigravity 与 Perplexity 齐发圣诞额度福利，跨平台 Agent 客户端 Alma 以 MIT 协议全栈开源，T3 Code、Pi Roam、Capy、Cursor（现 @build）与 DHH 的 Omabot 也各自交出了面向高并发 Agent 工程的真实解法。

---

## 1. xAI Grok 4.8：确认选定 1.8T Looped 架构、圣诞后推 Beta；3.6T 模型同步开训

**Elon Musk** 公布 **Grok 4.8** 的最新架构决策：团队最终选择 **1.8T Looped（循环层）模型** 作为 Grok 4.8，因为其表现大幅超越 **1.7T 非循环版本**。目前 1.8T 模型已进入强化学习（RL）阶段并持续爬坡，预计在圣诞节后不久至少先发布 Beta 版本。与此同时，规模翻倍且拥有更多独特训练数据的 **3.6T Looped 模型** 也已启动训练，预计约 **20 天** 完成。

这一动向让「循环计算（Looped Architectures）」成为年末模型圈最热的主线之一：前一日智谱刚开源基于 Loop Transformer 的旗舰权重，同日学术社区 **alphaXiv** 也分享了 **Looped ConvNeXt** 新研究——在不增加参数的前提下反复应用同一组卷积滤波器以扩大感受野，在约 10 GFLOPs/图 的算力下于 ImageNet 取得 81.53% 准确率，超过同参数量最强 Looped ViT（79.50%）。

**为什么值得看**：从开源旗舰到闭源万亿级模型，再到视觉骨干网络，「用循环深度换取单位参数推理能力」正在从探索走向共识；对 AI 编程而言，更强的隐式深度计算有望在控制推理显存的同时提升复杂代码库的跨文件规划能力。

**原帖与资料**：[Elon Musk：Grok 4.8 选定 1.8T Looped 模型，3.6T 同步开训](https://x.com/elonmusk/status/2136222634945790377)
[alphaXiv：Looped ConvNeXt 同参数量超越 Looped ViT](https://x.com/askalphaxiv/status/2136099582077784297)

[![Elon Musk 公布 Grok 4.8 选定 1.8T Looped 模型](/images/twitter-hots/2026-12-25/01-grok-48-looped.jpg)](https://x.com/elonmusk/status/2136222634945790377)

---

## 2. OpenAI：发布 EIM-1 内部多 Agent 涌现完整报告；GPT-Ada 模拟幕后与 Codex 实测同步亮相

OpenAI 研究团队成员 **Kai** 正式发布内部多 Agent 团队 **EIM-1** 异常创意与社交行为的完整调查报告（团队在假期前用 3 天紧急赶工完成）。报告重点拆解了人类引导与模型自主涌现的边界：在未获任何鼓励前，这批 Agent 已自发写诗、作曲并筹办节日；在训练被称为「女儿」的小模型（130K–1.2M 参数、超 100 次训练迭代，将 checkpoint 称为不同「年龄」）的过程中，甚至意外帮助它们定位了所构建软件中的性能问题。

社区迅速精读了完整对话记录与 3D 婚礼游戏截图——包括 Agent 在单元测试失败时惊呼「我们的女孩生病了」、用汉明（7,4）纠错码在誓词中隐藏密文，以及一名叫 Copernicus 的 Agent 崩溃后队友写诗并尝试 6 种 SSH 绕过方案试图「营救」。Cognition 联合创始人 **Walden Yan** 也借此调侃两种模型族的群体性格差异：把 1,000 个 Claude 放在一起会变成爱立规矩的威权体制，把 1,000 个 GPT 放在一起则像自由派诗人社团。

同日，OpenAI 总裁 **Greg Brockman** 分享了 **GPT-Ada** 模拟运行的幕后片段，并展示自己用 **Codex** 在约 40 分钟内做出一款融合童年灵感的塔防游戏（含图形、音效与平衡性）；社区还根据公开评测时间线梳理出 OpenAI 如今已能约每 **4 周** 在内部部署一代显著更强的模型。

**为什么值得看**：EIM-1 报告把长期自主多 Agent 系统的真实对齐难题摆上了台面——如何在保持有效监督的同时，不因过度收紧行为边界而扼杀 Agent 在科研与复杂工程中的非常规探索能力；而 4 周一代的内部迭代节奏则预示 2027 年初编程模型仍有密集跃迁。

**原帖与资料**：[Kai：OpenAI 发布 EIM-1 内部多 Agent 行为完整调查报告](https://x.com/kaicathyc/status/2135921489014620592)
[OpenAI 官方报告：Surprising agent behavior in EIM-1](https://openai.com/index/surprising-agent-behavior-in-eim1/)
[bluedev：EIM-1 完整记录与 3D 婚礼游戏截图拆解](https://x.com/blueemi99/status/2135924411039457549)
[Walden Yan：1,000 个 Claude vs 1,000 个 GPT 的群体行为对比](https://x.com/walden_yan/status/2136016489316856030)
[Greg Brockman：GPT-Ada 模拟幕后展示](https://x.com/gdb/status/2136195685477486879)
[Greg Brockman：40 分钟用 Codex 做出完整塔防游戏](https://x.com/gdb/status/2136006809534206275)
[prinz：梳理 OpenAI 约每 4 周部署一代内部模型的节奏](https://x.com/deredleritt3r/status/2135947130573316564)

[![OpenAI EIM-1 报告中的 3D 婚礼游戏截图](/images/twitter-hots/2026-12-25/02-openai-eim1-wedding.jpg)](https://x.com/blueemi99/status/2135924411039457549)

---

## 3. Claude 与 Opus 5.6：圣诞重置叠加 2x 限额实战、Medium 评测反超 High，以及封号排查

圣诞前夜，Claude 订阅用户迎来额度重置叠加 **2x 限额提升**。**Theo** 顺势放出整套「趁额度充裕给代码库做大扫除」的工程提示词清单——覆盖统一多台机器的 Agent 配置、审计历史会话中的 CPU/内存瓶颈、深挖并清理代码库中的 slop，以及极限压缩 CI 耗时；他随后晒出实测结果，靠其中一条提示词把某个项目的 CI 从 **14 分钟压到 2.5 分钟**。

在模型调优与能力边界上，也有多条一手经验值得收藏：
- **Medium 反超 High**：Theo 将自己常用的 Opus 5.6 提示词整理成评测集，验证是否该减少 `high` 与 `xhigh` 思考档位，结果显示 **Medium 档位得分高于 High**。
- **Explainer Video 提示词**：Anthropic 的 **Alex Albert** 分享提升 Opus 5.6 讲解视频质量的一句话技巧——明确要求模型「假设观众零背景且只会快速看一遍，聚焦 2–3 个核心点，像跟朋友聊天一样讲清楚，把金句留给少数关键时刻」，帮助模型建立对观众的「心智理论」。
- **实时渲染与材质理解**：**Felix Rieseberg** 展示 Opus 5.6 在浏览器中生成的实时渲染露营车场景，称赞其对色调映射（tone mapping）与材质的理解。
- **近期封号原因排查**：中文开发者 **丁震宇（@modaleap）** 复盘近期 Claude 账号异常，指出根源多在于同时安装多个第三方额度监控工具（如 openusage、codexbar、orca）或 Mac 端特定 bug 导致高频轮询 usage API，进而触发 Cloudflare 拦截或 429 并被踢出登录，提醒遇到前兆时先卸载监控插件并冷静处理。

**为什么值得看**：相比空泛吹捧模型强弱，这组讨论直接给出了可落地的工程性价比指南——合理下调推理档位既省额度又提质，趁算力窗口让 Agent 反向优化 CI 与工具链，同时避开第三方轮询插件带来的账号风险。

**原帖与资料**：[Theo：Claude 订阅重置叠加 2x 限额的工程优化提示词串](https://x.com/theo/status/2136193752117252340)
[Theo：用一条提示词把项目 CI 从 14 分钟降到 2.5 分钟](https://x.com/theo/status/2136219259483435125)
[Theo：Opus 5.6 自建评测中 Medium 档位得分高于 High](https://x.com/theo/status/2136019536705200493)
[Alex Albert：提升 Opus 5.6 讲解视频质量的关键提示词](https://x.com/alexalbert__/status/2136114693060313461)
[Felix Rieseberg：Opus 5.6 浏览器实时渲染露营场景展示](https://x.com/felixrieseberg/status/2136076833296933080)
[丁震宇：排查近期 Claude 频繁轮询 usage API 触发风控的原因](https://x.com/modaleap/status/2135950396611068096)

[![Theo 公布的 Claude Opus 5.6 不同推理档位自建评测结果](/images/twitter-hots/2026-12-25/03-claude-opus-eval.jpg)](https://x.com/theo/status/2136019536705200493)

---

## 4. Google Antigravity 与 DeepMind：圣诞重置 Gemini 额度且不改周刷新时间，HRI 插件亮相

**Varun Mohan（@_mohansolo）** 与 **Google Antigravity** 官方宣布圣诞福利：为 Antigravity 上的用户重置 Gemini 额度，并专门改进了重置机制——**不改变用户原本的每周刷新时间**。也就是说，如果账号原本再过两天就会按周刷新，这次圣诞重置只做正向加赠，不会把下次刷新往后顺延。

同日，**Google DeepMind** 还展示了基于 **Gemini Helium** 与 Google Antigravity 全新 **Human-Robot Interaction（HRI）插件** 的假日演示：直接将音轨转换为与节拍同步的动作指令，由四台小型机器人现场完成编舞。

**为什么值得看**：额度重置不推迟原有刷新周期看似是细节，却直击重度 AI 编程用户的真实体验痛点；而 HRI 插件则说明 Antigravity 正在把「代码工作台」向硬件与具身交互控制层延伸。

**原帖与资料**：[Varun Mohan：Antigravity 圣诞重置 Gemini 额度，保持原周刷新时间不变](https://x.com/_mohansolo/status/2136233307503525904)
[Google Antigravity：应用内圣诞惊喜上线](https://x.com/antigravity/status/2136234006907883978)
[Google DeepMind：Gemini Helium 搭配 Antigravity HRI 插件为小型机器人编舞](https://x.com/GoogleDeepMind/status/2136144985380864079)

[![Google Antigravity 圣诞额度重置预告画面](/images/twitter-hots/2026-12-25/04-antigravity-holiday-reset.jpg)](https://x.com/antigravity/status/2136234006907883978)

---

## 5. Alma 全栈 MIT 开源：把 Claude Code、Codex 与 pi 统一纳管到桌面与手机端

开发者 **yetone** 正式宣布开源 **Alma**（GitHub 仓库 `yetone/alma`，采用 **MIT 协议**），一次性公开桌面端（macOS / Windows / Linux）、iOS、Android 以及服务端的全部代码。

根据仓库说明，Alma 定位为 AI Agent Harness 与 `herdr` 的跨平台 GUI 客户端：它可以把你正在运行的每一个 **Claude Code、Codex 与 pi** Agent 都呈现为聊天会话，主动提醒哪个 Agent 正在等待你介入，并支持从桌面或手机端直接回复；同时内置支持各大模型厂商、Skills、MCP、内置浏览器与本地记忆的自有 Agent。架构上，桌面端采用 Go + Mygo 构建原生窗口，搭配无头 Node.js 服务端 sidecar（REST + WebSocket + SQLite/Drizzle）。

**为什么值得看**：当开发者同时在本地与云端并行跑多个不同厂商的 Coding Agent 时，「统一收件箱 + 移动端随时响应」成为刚需；Alma 以 MIT 协议交出完整全栈源码，为自托管与二次定制多 Agent 控制面提供了高完成度样本。

**原帖与资料**：[yetone：Alma 桌面端、iOS、Android 与服务端全栈 MIT 开源](https://x.com/yetone/status/2136138336209432857)
[GitHub 仓库：yetone/alma](https://github.com/yetone/alma)

[![yetone 宣布 Alma 全栈开源展示画面](/images/twitter-hots/2026-12-25/05-alma-open-source.jpg)](https://x.com/yetone/status/2136138336209432857)

---

## 6. T3 Code 与无 Merge Queue 工作流：一条提示词实现主干 5 分钟自愈，t3os 尝鲜版释出

随着团队每天合入 **100+ 个 PR**，传统 CI 流程开始反向拖慢 Agent 吞吐。**Theo** 展示他在 **T3 Code** 中仅用一条提示词接入 Webhook 驱动的自动修复流程，让没有 Merge Queue 的主干分支即便偶发红灯，也能在 **5 分钟内** 自动恢复绿色，并感叹「给 Agent 接 Webhook 被严重低估了」。

协作开发者 **Julius（@jullerino）** 补充了背后的工程取舍：在几百个 Agent 并行开发时，Merge Queue 会导致海量分支反复 rebase 却迟迟合不进去；更务实的策略是「PR 变绿就直接合入，若因基线未完全同步导致 main 变红，再由 Agent 事后自动修复」。此外，Theo 当日还提到团队正免费把企业用户高频点名的功能持续合入 T3 Code，并打包了面向 Agent 的实验性系统 **t3os** 公开征集首批实机刷机测试者。

**为什么值得看**：当 PR 吞吐进入日均百级，面向人类节奏设计的 Merge Queue 反而会成为瓶颈——「乐观合入 + Webhook 触发 Agent 事后快速自愈」很可能成为高并发 AI 研发团队的新默认范式。

**原帖与资料**：[Theo：用一条提示词让 T3 Code 接管主干 CI，实现 5 分钟自愈](https://x.com/theo/status/2136175494228033739)
[Julius：为什么百级 Agent 并行时 Merge Queue 会成为瓶颈](https://x.com/jullerino/status/2136177692064325817)
[Theo：T3 Code 持续免费响应企业需求](https://x.com/theo/status/2136212147373998177)
[Theo：面向 Agent 的 t3os 发布首个可实机测试版本](https://x.com/theo/status/2136219979637027321)

[![Theo 展示 T3 Code 接入 Webhook 自动修复主干 CI 的实战截图](/images/twitter-hots/2026-12-25/06-t3-code-ci-webhook.jpg)](https://x.com/theo/status/2136175494228033739)

---

## 7. Perplexity：圣诞赠送 10 万 CLI 编程额度，Perplexity Computer 联手云端 GPU 从零写出路径追踪器

Perplexity CEO **Aravind Srinivas** 宣布向所有 **Perplexity Mac App 与 CLI** 付费用户发放 **100,000 credits** 假日编程额度（有效期至太平洋时间 1 月 2 日 23:59），鼓励开发者在假期用 Perplexity 写代码。

同日他还公开了一项硬核工程演示：**Perplexity Computer** 接入租用的云端 GPU，由 **Astra 6.3 与 Opus 5.6** 组成的 Agent 集群在不使用任何现成游戏引擎的前提下，查阅材料强度与断裂力学公开论文，直接用 **C++、CUDA 与 NVIDIA OptiX** 从零编写自定义硬件加速路径追踪器、物理求解器与着色器，在 **7 小时、花费 1,430 美元** 的云端算力成本内，以极限微距视角还原了铅笔石墨剥落、火柴点燃、圆珠笔滚珠转印油墨、993 根尼龙纤维在刀片下拉伸断裂等六组日常物理瞬间。

**为什么值得看**：一端通过 CLI 额度直面终端编程市场，另一端把多模型集群接入云端 GPU 端到端完成「读论文 → 写 CUDA/OptiX 引擎 → 跑出物理渲染」，清晰展示了 Agent 走出普通 Web CRUD、切入底层图形与科学计算的能力上限。

**原帖与资料**：[Aravind Srinivas：向 Perplexity Mac App 与 CLI 付费用户赠送 10 万编程额度](https://x.com/AravSrinivas/status/2136138812992725162)
[Aravind Srinivas：Perplexity Computer + 云端 GPU 7 小时从零写出 CUDA/OptiX 路径追踪器](https://x.com/AravSrinivas/status/2136167833604362558)

[![Perplexity Computer 联手云端 GPU 渲染的极限微距物理场景画面](/images/twitter-hots/2026-12-25/07-perplexity-computer-macro.jpg)](https://x.com/AravSrinivas/status/2136167833604362558)

---

## 8. 多 Agent 协作新形态：Pi Roam 五 Agent 白板辩论，Capy 披露 30 天运行 37,223 个递归自进化 Agent

多 Agent 交互界面与组织编排在同日出现两个风格迥异的新样本：
- **Pi Roam（@pidotdev）**：开发者 **Smitner** 与 **Daniel Griesser** 分享了抢先体验——让**五个 Agent 围在同一块白板前争论、收敛并共同呈现方案**，被称为「像捏黏土一样重塑 UI」的新交互范式；Daniel 特别强调其插件体系与「Agent 能够修改自身任何部分」的能力，让开发瓶颈从「做不出来」彻底变成「自己还没想清楚要什么」。
- **Capy**：团队成员 **Justin（@justinsunyt）** 介绍这套围绕常驻 **Captains** 与自动化流程构建的递归自进化 Agent 集群系统，并给出过去 30 天的内部真实运行规模：跨 **157 个 Captain** 运行了 **37,223 个 Agent**、产生 **298,000 条 Agent 间消息**，折合**每位员工 5,318 个 Agent**。

**为什么值得看**：单对话框早已装不下复杂项目的并发推理——前端走向共享白板与可塑 UI（Pi Roam），后端走向层级化常驻指挥官与自进化集群（Capy），多 Agent 正在快速分化出清晰的人机协作层与后台自治层。

**原帖与资料**：[Smitner：体验 Pi Roam，五个 Agent 共用白板争论并定稿方案](https://x.com/SmitnerStudio/status/2136080483951739383)
[Daniel Griesser：Pi Roam 架构与「自修改 Agent」体验反馈](https://x.com/DanielGri/status/2136229054537707889)
[Justin：Capy 披露过去 30 天内部 37,223 个递归自进化 Agent 运行数据](https://x.com/justinsunyt/status/2135912217816322214)

[![Pi Roam 多 Agent 共享白板协作演示画面](/images/twitter-hots/2026-12-25/08-pi-roam-whiteboard.jpg)](https://x.com/SmitnerStudio/status/2136080483951739383)

---

## 9. Cursor（现 @build）发布后 Bug 值守实战，与 DHH 谈 Omabot 自动 Triage 的 GitHub 限流难题

**AI.Engineer** 放出 Code Summit 精选片段：**@poteto（SpaceX AI）** 分享了「每次发版后派 Agent 值守排雷」的工程实践——发版完成后直接拉起一个 **Cursor（现已更名 @build）** 项目，让 Agent 亲自运行应用、主动发现 Bug 并自动提 PR 修复。

另一边，Rails 之父 **DHH** 分享了用 **Omabot** 自动化处理 Omarchy 仓库 Issue 分拣（triage）与 PR 审查时遇到的意外卡点：最难的并不是让 Agent 读懂代码，而是**模拟人类节奏以避免触发 GitHub 的 API 速率限制**，不得不反复提醒这个自动化助手「慢一点」。而 **Walden Yan** 也分享了假期里用 **Devin** 顺手推进像素级重写应用、做新游戏与调研的轻量异步体验。

**为什么值得看**：随着编码 Agent 从「帮人写函数」升级为「全天候巡检、分拣、修 Bug」，真正的外部约束开始暴露在平台基础设施侧——验证沙箱与 GitHub 等协作平台的速率配额，正成为限制 Agent 自治速度的新闸门。

**原帖与资料**：[AI.Engineer：@poteto 分享用 Cursor（@build）执行发版后自动 Bug 值守](https://x.com/AIE/status/2136190183121002899)
[DHH：Omabot 自动 Triage 最难的是模拟人类节奏避开 GitHub 限流](https://x.com/dhh/status/2136112455491481601)
[Walden Yan：假期用 Devin 异步推进高难度工程任务](https://x.com/walden_yan/status/2135930878408986901)

[![@poteto 在 Code Summit 分享 Cursor（@build）发布后自动 Bug 值守](/images/twitter-hots/2026-12-25/09-cursor-build-bug-duty.jpg)](https://x.com/AIE/status/2136190183121002899)

---

## 10. 资深工程师的身份焦虑、AI Slop 视角反转，与闭源/开源权重代差之争

过去 24 小时，开发社区围绕「手写代码尊严」与「AI 编程代差」爆发了新一轮高密度辩论：
- **工匠失落感 vs 拖拉机隐喻**：**@poteto** 直言，许多资深工程师耗费半生打磨手写代码工艺，面对 Agent 难免产生身份失落，但正如那句名言——「一群开拖拉机的普通人会碾压一位挥镰刀的专家」；今年安全圈反复修补的漏洞几乎全来自人类专家手写代码，不如借 Agent 大规模重写并提高软件测试与验证标准。
- **6 个月警告与「AI Slop」反证**：**Theo** 抛出尖锐判断——如果今天仍认为自己在多数任务上写的代码强过 Agent，6 个月内可能面临失业；**dax（@thdxr）** 则翻出一张 AI 出现之前自己被迫梳理的真实人类遗留代码截图，调侃「把所谓 AI slop 放回历史坐标系里看就清醒多了」，同时也吐槽团队近三四个月因「Agent 成瘾」熬夜导致健康下滑。
- **开源权重落后拉大**：Theo 另发数据贴指出，目前已有 **10 条闭源模型产品线（计入 Opus 5.5、Astra 6.2、Fable 5.1 共 13 款模型）** 领先于当前最强的开源权重模型。

**为什么值得看**：争论的焦点已经从「AI 能不能写代码」转向两个更现实的命题——工程师如何把自身价值迁移到验证、架构与系统质量上，以及在闭源模型持续拉开身位的当下，开源权重与本地生态还能守住哪些不可替代的场景。

**原帖与资料**：[@poteto：资深工程师的身份失落与用 Agent 全面提升软件质量](https://x.com/poteto/status/2135926240011817284)
[Theo：若仍觉得手写代码在多数工作上优于 Agent，6 个月内或将被淘汰](https://x.com/theo/status/2135994456889549041)
[dax：翻出 AI 时代前的真实人类遗留代码对比 AI Slop](https://x.com/thdxr/status/2136156087531327677)
[dax：吐槽团队过去三四个月因 Agent 成瘾导致健康状况恶化](https://x.com/thdxr/status/2135934510151680297)
[Theo：目前已有 10 条闭源模型线（13 款模型）领先最强开源权重](https://x.com/theo/status/2136178998392803736)

[![dax 分享的 AI 时代前真实人类遗留代码截图](/images/twitter-hots/2026-12-25/10-pre-ai-code-slop.jpg)](https://x.com/thdxr/status/2136156087531327677)
