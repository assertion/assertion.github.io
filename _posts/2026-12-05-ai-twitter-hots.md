---
layout: post
title: "AI Twitter 热点 · 2026-12-05"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Qwen4, Qwen, Hugging Face, Ollama, Omarchy, Juice-1, MagicPath, Claude Code, Grok Bot, Grok for Builders, Grok Build, Copilot Fusion, GitHub Copilot, Antigravity, Cognition, Devin, Anthropic
lang: zh
translation_key: ai-twitter-hots-2026-12-05
issue: 82
item_count: 10
headline: "通义开源 Qwen4-35B，Claude Code 桌面端更新，Juice-1 主打设计品味"
highlights:
  - label: "Qwen4-35B-A3B"
    text: "通义官方宣布 Qwen4-35B-A3B 以 Apache 2.0 开放权重：原生多模态 MoE，官方帖写明总参数 350 亿、每个 token 激活 30 亿，原生上下文 100 万 token。Hugging Face 博文给出更细的口径，并写明当天已在 transformers、llama.cpp、vLLM、SGLang、MLX 等入口提供日发布支持。量化后可在单卡上运行。"
  - label: "Claude Code"
    text: "Claude Code 官方账号汇总了桌面端近期的一批改进：可在应用内起草并编辑 CLAUDE.md、memory 和 settings.json；可为 /goal 显示未达成原因，并在子 agent 运行中途发消息纠偏；Changes 窗格支持图片前后对比。其中部分能力仅限付费方案的本地会话。"
  - label: "Juice-1"
    text: "MagicPath 的 Pietro Schirano 发布 Juice-1，自称是「设计品味模型」，参数 270 亿。它已在研究预览应用和 API 上线，也可作为编码 agent 的插件使用。官方用自建评测「Slop Off」宣称它优于 Opus、Fable、Astra 和 Gemini 4；这是厂商自己的基准，不是独立评测。"
products: [Qwen4, Qwen, Hugging Face, Ollama, Omarchy, Juice-1, MagicPath, Claude Code, Grok Bot, Grok for Builders, Grok Build, Copilot Fusion, GitHub Copilot, Antigravity, Cognition, Devin, Anthropic]
stats:
  - value: "35B / 3B"
    caption: "通义官方帖给出的 Qwen4-35B-A3B 总参数与每个 token 的激活参数；Hugging Face 博文写的是激活约 3.8B，另有约 20.5B 的 PLE 参数"
  - value: "60"
    caption: "Artificial Analysis Coding Agent Index v2.1 上，GitHub Copilot CLI 中 Copilot Fusion（max）的得分"
  - value: "USD 4.13"
    caption: "同一份指数给出的 Copilot Fusion 每项任务成本，低于 Gemini 4 Neon 的 6.86 美元和 Claude Code 中 Opus 5.5 的 12.61 美元"
stat:
  value: "35B / 3B"
  caption: "通义官方帖给出的 Qwen4-35B-A3B 总参数与每个 token 的激活参数；Hugging Face 博文写的是激活约 3.8B，另有约 20.5B 的 PLE 参数"
---

周六的时间线先被一次开源发布占满。通义官方宣布 Qwen4-35B-A3B 以 Apache 2.0 开放权重：一个原生多模态的混合专家模型，官方口径是总参数 350 亿、每个 token 激活 30 亿，上下文 100 万 token。几乎同一天，Claude Code 汇总了桌面端的一批实用改进，MagicPath 则推出了自称「设计品味模型」的 Juice-1，并把它做成编码 agent 的插件。Grok Bot、Grok Build 和 GitHub Copilot Fusion 也各自带来了新进展。

## 今日推荐

- **Qwen4-35B-A3B**：Apache 2.0 开放权重的原生多模态 MoE，官方称 350 亿总参数、30 亿激活、100 万上下文；量化后可在单卡运行，并已进入 Hugging Face、Ollama、llama.cpp 等入口。
- **Claude Code**：桌面端可在应用内起草并编辑 CLAUDE.md，还能给运行中的子 agent 发消息、对比图片改动；部分能力仅限付费方案的本地会话。
- **Juice-1**：270 亿参数的设计模型，可走研究预览、API，或作为编码 agent 的插件；官方自建评测宣称优于若干前沿模型，成绩需要当作品牌基准来看。

## 1. 通义开源 Qwen4-35B-A3B：350 亿参数，可在单卡上跑

通义官方账号发布 Qwen4-35B-A3B，称这是以 Apache 2.0 开放权重的原生多模态 MoE 模型：总参数 350 亿，每个 token 激活 30 亿，原生上下文 100 万 token。官方帖写，它在官方对比中优于稠密的 Qwen3.8-27B，并以大约三分之一的规模追平 Qwen3.8-Flash-Next；增强后的 agent 能力面向长文档分析、企业知识库和端侧部署，量化后可在单卡上运行。下载入口指向 Hugging Face 和 ModelScope。

Hugging Face 在 12 月 4 日的介绍博文里把口径写得更细：主参数约 350 亿，每个 token 激活约 38 亿，另有约 205 亿的 Per-Layer N-gram Embedding（PLE）参数，合计约 560 亿；支持原生文本、图像和视频输入，输出为文本。博文还写到，他们与通义团队合作，在 transformers、llama.cpp、Llama App、vLLM、SGLang、MLX，以及 Inference Providers 和 Inference Endpoints 上提供了日发布支持，并提供 BF16、FP8、OMLX 和 GGUF 量化版本。仓库元数据显示，模型卡创建于 12 月 3 日，并在 12 月 4 日更新；把这次进展当成 4 日的正式开放权重发布即可，不必写成「仓库当天才出现」。

生态侧的响应很快。Ollama 宣布可以直接 `ollama run qwen4`，也可以用 `ollama launch claude --model qwen4` 把它接到 Claude Code，或用 Hermes Agent 启动。Unsloth、vLLM、SGLang 等也在同一天给出支持。DHH 先是表示要在 Omarchy 上测试，随后又发帖说，Qwen4 35B 在一台 AMD 机器上大约 100 tok/s，五分钟完成了他目前最快的一版 Pong；截图来自刚发布的 Omarchy 4.6 里的 Game Vibes Studio。这些是社区和作者的早期体验，不能代替官方评测。

**为什么值得看**：这是一个明确面向本地和端侧的开源权重模型，规模不大，但官方和 Hugging Face 都把它写成有 100 万上下文、能做多模态和 agent 工作。若你关心本机编程助手，官方仓库、Hugging Face 博文和 Ollama 的接入方式是更可核对的起点。

**原帖与资料**：[通义官方：发布 Qwen4-35B-A3B](https://x.com/Alibaba_Qwen/status/2128672205282435077)
[Hugging Face：日发布支持与介绍博文](https://x.com/huggingface/status/2128682577812914188)
[Ollama：已可本地运行，并支持接到 Claude Code](https://x.com/ollama/status/2128693037203419444)
[DHH：Qwen4 在 Omarchy 上完成 Pong](https://x.com/dhh/status/2128974813524078615)
[Hugging Face 模型页](https://huggingface.co/Qwen/Qwen4-35B-A3B)
[Hugging Face 介绍博文](https://huggingface.co/blog/qwen4)
[ModelScope 模型页](https://modelscope.cn/models/Qwen/Qwen4-35B-A3B)

[![通义官方配图：介绍 Qwen4-35B-A3B 的规格与能力](/images/twitter-hots/2026-12-05/01-qwen4.jpg)](https://x.com/Alibaba_Qwen/status/2128672205282435077)

---

## 2. Juice-1：MagicPath 发布「设计品味模型」，可做编码 agent 插件

Pietro Schirano（MagicPath）宣布推出 Juice-1，称这是第一个「设计品味模型」：和传统大模型不同，它被训练成像设计师一样推理和干活。官方帖说，在他们自己的基准上，Juice 稳定优于 Opus、Fable、Astra 和 Gemini 4。模型现已在研究预览应用和 API 上线，也可以作为编码 agent 的插件使用，作者说这是他最喜欢的用法，并能接到 ChatGPT、Claude 等应用。入口是 [tryjuice.ai](https://tryjuice.ai)。

作者把 Juice 写成一个 270 亿参数的小模型，「可以放进你的电脑，并在我们的设计基准上超过 Opus」。需要分开看的是：这句话说的是体积和官方基准，发布材料里并没有提供权重下载；目前公开的使用方式是研究预览、API、MCP 和插件，同一套积分可在这些入口间通用。

关于评测，官方介绍了自建的「Slop Off」：他们训练了一个据称与专业设计师判断一致率达 82% 的评审模型，用来区分好页面和弱页面；官方称 Juice 有 92% 的页面「没有 slop」，第二名是 67%。详情在 [tryjuice.ai/slop-off](https://tryjuice.ai/slop-off)。这是厂商用自建评审模型和自选题目做的对比，不能当成独立基准。

**为什么值得看**：Juice 的定位不是再做一个通用聊天模型，而是给编码 agent 补一层设计稿。若你在用 Claude Code、Codex 或类似工具做前端，官方文档里把 Juice 接成 skill 和 MCP 的方式值得看一眼；但「超过 Opus / Astra / Gemini 4」目前只来自他们自己的评测页。

**原帖与资料**：[Pietro Schirano：介绍 Juice-1](https://x.com/skirano/status/2128907172826288167)
[研究预览、API 与编码 agent 插件](https://x.com/skirano/status/2128907175087022383)
[官方评测说明 Slop Off](https://x.com/skirano/status/2128907189079457881)
[tryjuice.ai](https://tryjuice.ai/)
[平台与文档](https://tryjuice.ai/platform)
[Slop Off 评测页](https://tryjuice.ai/slop-off)

[![Juice-1 发布视频封面](/images/twitter-hots/2026-12-05/02-juice-1.jpg)](https://x.com/skirano/status/2128907172826288167)

---

## 3. Claude Code 桌面端：可在应用里改 CLAUDE.md，也能给运行中的子 agent 发消息

Claude Code 官方账号汇总了桌面端近期的一批小改进。第一条也是最受关注的一条：Claude 现在可以帮你起草 CLAUDE.md，你还可以直接在应用里编辑它，以及 memory 和 settings.json。官方写明，这项能力面向付费方案，而且适用于本地文件夹。

同一组帖子里还有几项具体变化。若你设置了 `/goal`，现在会有一张卡片说明它为什么还没达成；你也可以在子 agent 还在运行时给它发消息，中途纠偏。这两项同样是付费方案的本地会话功能。快捷键 Cmd+Shift+J（Windows 上是 Ctrl+Shift+J）会跳到下一个需要你处理的会话。当本地会话里的图片发生变化，Changes 窗格可以展示前后对比，支持滑动、淡入淡出，或高亮变化的像素；截图和文件也可以拖进侧边对话里提问。大部分快捷键现在可以重映射，用 Cmd+/（Windows 上是 Ctrl+/）查看；浏览器、终端和侧边对话还能缩成角落里的迷你窗口。

官方最后还写：不一定要先有文件夹或仓库才能开始。没有文件夹的会话现在可以预览 Claude 生成的页面、图片和 PDF，云端会话也可以在没有仓库的情况下启动。Windows 上创建 worktree 的速度大约快了 35%。官方的说法是「更新应用即可体验」。

**为什么值得看**：这些改动都落在日常使用里最容易卡住的地方——项目说明怎么写、子任务跑偏了怎么拦住、前端改图怎么核对。官方把适用范围写得很清楚，付费和本地会话的限制值得在更新前先看一眼。

**原帖与资料**：[Claude Code：桌面端可起草并编辑 CLAUDE.md](https://x.com/ClaudeDevs/status/2128934718662172914)
[为 /goal 显示未达成原因，并可在子 agent 运行中途发消息](https://x.com/ClaudeDevs/status/2128934720297992587)
[Changes 窗格支持图片前后对比](https://x.com/ClaudeDevs/status/2128934721996681334)
[可重映射快捷键，窗口可缩成迷你视图](https://x.com/ClaudeDevs/status/2128934723670233490)
[无文件夹也可开始，云端会话可不依赖仓库](https://x.com/ClaudeDevs/status/2128934725549224160)

[![Claude Code 官方视频封面：在桌面端起草并编辑 CLAUDE.md](/images/twitter-hots/2026-12-05/03-claude-code-desktop.jpg)](https://x.com/ClaudeDevs/status/2128934718662172914)

---

## 4. Grok Bot：可用自己的手机号打电话，iOS 还能接通 Apple Health

Grok Bot 官方账号发布了一批体验更新。最显眼的一项是：Grok Bot 现在可以用你自己的手机号打电话。官方还说，iOS 上的 Grok Bot 可以连接 Apple Health，用来跟踪训练、同步其他应用的数据，以及询问健康相关的问题。Grok Build 的 CEO Michael Truell 补充了另一些细节：可以调节说话速度，用量统计更清楚，还能直接在图片上做手势操作。他写，日常工具里这些小的愉快时刻很重要，并反过来问大家接下来希望看到什么、有什么地方惹人烦。

同一时间线里，swyx 发布了一期关于 Grok Bot 1.0 的长访谈，请 Lauren（@poteto）和 Matt 演示：让自己的 bot 在 Slack 里找同事的 bot 问清改动，再带着 PR 回来。这更像是对产品形态的深挖，不是当天的功能清单，但和这轮体验更新放在一起看，能看出官方想把 Bot 做成「团队里的另一个同事」。

**为什么值得看**：打电话和健康数据都是很具体的系统权限，说明 Grok Bot 还在往「能替你办真事」的方向走。若你已经在用它处理工作，语速、用量和图片手势这些小改动可能比新能力更常碰到。

**原帖与资料**：[Grok Bot 官方：可用自己的手机号打电话](https://x.com/bot/status/2128928386970255681)
[Grok Bot 官方：iOS 可连接 Apple Health](https://x.com/bot/status/2128962106926243931)
[Michael Truell：语速、用量和图片手势等更新](https://x.com/mntruell/status/2128955813611864110)
[swyx：Grok Bot 1.0 深访](https://x.com/swyx/status/2128724609763877013)

[![Grok Bot 官方视频封面：用自己的手机号打电话](/images/twitter-hots/2026-12-05/04-grok-bot.jpg)](https://x.com/bot/status/2128928386970255681)

---

## 5. Grok for Builders：面向开发者和开源维护者的计划

Eric Zakariasson 宣布推出 Grok for Builders：面向构建者、开发者和开源维护者、用 Grok 做东西的计划。他在帖子里写，加入后可以获得 tokens、提前体验，以及一条直接连到 Grok 团队的通道。申请入口是 [grok.com/builders](https://grok.com/builders)。

官方页面把福利写得更具体：提前使用新模型和新功能，并靠反馈参与塑造；计划内的人会得到 Ultra；还可以把问题和反馈直接带给做 Grok 的人。页面还写，Ultra 把 Grok Build、Grok API、Grok、Grok Bot，以及 X 上的权益放进同一个账号和同一份共享用量池。帖子里的「tokens」对应到官网上，主要就是这套 Ultra 额度，而不是另外一份未说明的赠送总量。

**为什么值得看**：这是 xAI 把编码工具、API 和 Bot 打包给开发者的一条正式通道。若你已经在 Grok Build 或 Grok API 上构建，官方页比宣传帖更能看清到底包含什么。

**原帖与资料**：[Eric Zakariasson：推出 Grok for Builders](https://x.com/ericzakariasson/status/2128904992685973913)
[官方申请页](https://grok.com/builders)

[![Grok for Builders 发布视频封面](/images/twitter-hots/2026-12-05/05-grok-for-builders.jpg)](https://x.com/ericzakariasson/status/2128904992685973913)

---

## 6. Grok Build：用 Project 模板协助迁移到后量子密码

Grok Build 官方账号发帖说，NSA 已要求各机构立即迁移到后量子密码。他们做了一个自定义 Project 来帮忙：编排 agent，按 NSA 的六项行动快速审计代码库，并打开修复用的 PR。官方帖还写，将为符合条件的团队提供 1000 美元积分。更完整的说明在 [官方新闻稿](https://grok.com/news/post-quantum-migration-with-grok-build) 里。

新闻稿注明日期是 12 月 4 日，并写 NSA 的呼吁发布于 12 月 2 日。关于积分，页面写的是：已付费的 Teams 和 Enterprise 组织，若从新的 Post-Quantum Upgrade Project 模板启动项目，每个组织可获得一次性 1000 美元积分，用于该项目内的 Grok 模型用量——不是对所有用户自动到账。同一篇文章还提到：Security Review 现在会检查削弱后量子保护的 PR，Vulnerability Remediation 会扫描整个仓库并给出补丁建议；需要的话，也可以走 Forward-Deployed Engineering 加急通道，协助对接云环境、跑首轮审计并启动迁移。

**为什么值得看**：这把「立刻迁移」的安全倡议，收成了编码工具里一条可执行的项目模板，而且还写清了积分的适用范围。若你的团队正好面临 TLS、证书和依赖升级，官方新闻稿里的六步清单比口号更有用。

**原帖与资料**：[Grok Build 官方：后量子迁移 Project](https://x.com/build/status/2129007832523792545)
[官方新闻稿](https://grok.com/news/post-quantum-migration-with-grok-build)

[![Grok Build 后量子迁移说明的封面图](/images/twitter-hots/2026-12-05/06-grok-build-pqc.jpg)](https://x.com/build/status/2129007832523792545)

---

## 7. Copilot Fusion 登上 Artificial Analysis 编程 agent 指数第一

微软 CEO 萨蒂亚·纳德拉转发评测结果称，Copilot Fusion 现在在 Artificial Analysis 的 Agent Index 上排名第一，是此次测试中质量最高的编程 agent，每项任务成本最多可低 67%。原始数据来自 [Artificial Analysis 的帖子](https://x.com/ArtificialAnlys/status/2128897423720202341)。

评测方写明：Copilot Fusion 会调度包括 Anthropic 和 OpenAI 在内的多个模型系列。在 GitHub Copilot CLI 里，Copilot Fusion（max）在 Coding Agent Index v2.1 上得到 60 分，高出 Antigravity CLI 中的 Gemini 4 Neon（xhigh，59 分）1 分，也高出 Claude Code 中的 Claude Fable 5.2（xhigh，58 分）以及 Devin Fusion（Claude Opus 5.5 max + GPT-6 Luna high，58 分）2 分。每项任务成本方面，Copilot Fusion 为 4.13 美元，位于该指数相对成本的帕累托前沿；对比数字是 Gemini 4 Neon（xhigh）6.86 美元、Devin Fusion 8.75 美元、Claude Code 中的 Opus 5.5（max）12.61 美元。它在 Terminal-Bench 4.1 上得到 71%，高于 Claude Code 中 Opus 5.5（max，65%）和 Gemini 4 Neon（65%）；但在 SWE-Atlas-QnA-AA 上是 63%，低于 Devin Fusion 的 68% 和 Claude Code 中 Opus 5.5 的 66%；在 FrontierCode 2.0 上是 46%，低于 Claude Fable 5.2 的 49%。token 用量上，Copilot Fusion 每项任务约 770 万，大约是 Claude Code 中 Opus 5.5（max，1590 万）的一半。

这些数字全部来自 Artificial Analysis 自己的指数和官方帖，比较的是特定配置，不是「所有场景下全面第一」。

**为什么值得看**：榜首差距只有 1 到 2 分，但每项任务成本和 token 用量差出了不止一倍。若你在选型编程 agent，这份指数更值得看的是成本和分项基准，而不是只记住「第一名」。

**原帖与资料**：[萨蒂亚·纳德拉：Copilot Fusion 登顶](https://x.com/satyanadella/status/2128913324612219128)
[Artificial Analysis：Coding Agent Index v2.1 结果](https://x.com/ArtificialAnlys/status/2128897423720202341)

[![Artificial Analysis 配图：Copilot Fusion 在 Coding Agent Index 上的得分与成本](/images/twitter-hots/2026-12-05/07-copilot-fusion.jpg)](https://x.com/ArtificialAnlys/status/2128897423720202341)

---

## 8. Antigravity：远程 agent 向本地体验靠拢，并可用 Chrome 盯 Core Web Vitals

Antigravity 官方说，无论 agent 跑在本地还是远程，他们都在把体验拉得更接近。这次周末更新列出的能力包括：终端、源代码管理 / Git 集成、按仓库或项目作用域的 setup script、80 多个新插件、自带凭证、浏览器使用、上传自己的 skills、定时自动化，以及 `/swarm`。DeepMind 的 Mohan 把它写成一次「大更新」：远程 agent 现在也有浏览器使用、定时任务和 `/swarm`。

官方线程把每项写得很具体。终端可以直接进入云端沙箱里的交互式 shell；Git 集成能在产品里看 diff、暂存、写提交说明并推到 GitHub；setup script 会在新的云环境启动时自动安装运行时和依赖。新插件覆盖 Canva、Firebase、Vercel、Notion、Supabase、Cloudflare、Netlify、Flutter、Linear、CodeRabbit、Stripe 等，支持一键安装和 OAuth。自带凭证以环境变量或网络密钥的方式注入，不放进沙箱，只在访问允许的主机时由代理加入。浏览器使用让 agent 在云端沙箱里打开网页、点击流程、查看日志，并目视确认界面改动。自己的 skill 文件夹可以上传，从而带到每一次云端会话。定时自动化可按小时、天或周在后台跑，即便笔记本盖上了盖。`/swarm` 则是在共享看板上拉起一组并行的云端 agent，把编码、测试和验证分给隔离的工人。

同一天稍早，官方还介绍了面向 agent 的 Chrome DevTools 和 Modern Web Guidance：agent 可以在 Chrome 里追踪线上站点，定位瓶颈，改代码，再测到 Core Web Vitals 全部通过。

**为什么值得看**：这不是一条单独的新模型消息，而是把远程 agent 补成和本地更接近的开发环境。若你已经在 Antigravity 里跑云端任务，浏览器、Git、定时任务和 `/swarm` 会直接改变用法。

**原帖与资料**：[Antigravity 官方：远程与本地体验对齐](https://x.com/antigravity/status/2129018695574077667)
[Mohan：周末大更新](https://x.com/_mohansolo/status/2129020812846125450)
[Antigravity 官方：用 Chrome DevTools 优化 Core Web Vitals](https://x.com/antigravity/status/2128950191965266342)

[![Mohan 配图：介绍 Antigravity 远程 agent 的周末更新](/images/twitter-hots/2026-12-05/08-antigravity.jpg)](https://x.com/_mohansolo/status/2129020812846125450)

---

## 9. Cognition 推出 Security Bot，同时发布 Xbox 开发插件

Devin 的开发商 Cognition 宣布推出 Security Bot，目标是帮安全团队清掉堆积的漏洞工单。官方的说法是：它会生成修复计划，把相关发现归并，并按严重程度和复杂度排序；Bot 会在 Slack 里提醒代码负责人，并跟进到修复合并；它还会处理冲突、关掉重复工作，让修复保持可合并；同时记住你的反馈，用到以后的 PR 里。入口是 [devin.ai/security](http://devin.ai/security)。

同一天，Devin 开发者账号还发布了 Xbox Development Plugin。官方称，Devin 可以代为配置 Xbox CLI、Visual Studio 和 GDK，并避开常见的安装陷阱；它能构建游戏、启动、测试手柄输入，并只报告实际在 PC、手柄或主机上测过的结果；也可以在带 NVIDIA T4 的 Windows 云电脑上做实机试玩。帖子还写到，Devin 可以协助走完 ID@Xbox 申请，并剪出适合发到 X、TikTok 和 YouTube 的预告片。官方称，用 Devin 开始为 Xbox 开发，最多可获得 6.5 万美元积分。入口是 [devin.ai/gaming](http://devin.ai/gaming)。

这两条都是 Cognition 当天新增的产品能力，一条面向安全返工，一条面向游戏开发接入。

**为什么值得看**：在融资消息过后的第二天，Cognition 没有只停留在估值讨论，而是给出了两条可试用的新入口。安全 Bot 的承诺很完整，从分拣、催办一直到合并；Xbox 插件则把工具链配置和试玩也写进了产品说明。具体效果仍要看实际项目，不过官方页已经把范围划出来了。

**原帖与资料**：[Cognition 官方：推出 Security Bot](https://x.com/cognition/status/2128964649962156146)
[Devin：Xbox Development Plugin](https://x.com/devindevelopers/status/2128894325475918218)
[devin.ai/security](http://devin.ai/security)
[devin.ai/gaming](http://devin.ai/gaming)

[![Cognition 官方视频封面：介绍 Security Bot](/images/twitter-hots/2026-12-05/09-cognition-security-bot.jpg)](https://x.com/cognition/status/2128964649962156146)

---

## 10. Anthropic 公开预训练 loss 曲线，讨论如何「为前沿定速」

Anthropic 官方发帖说，OpenAI 的 Jakub Pachocki（帖子里提到的是 @merettm）最近分享了他们模型的预训练 loss 趋势；现在 Anthropic 的首席科学家 Jared Kaplan 也公开了自家的曲线，并讨论把 loss 当作「为前沿定速」指标的优点和缺点。文章是 12 月 4 日发布的 [Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)。

Kaplan 在文中写，Pachocki 上个月公布了回溯到 GPT-3.5 的预训练 loss 趋势，并建议各实验室基于 loss 和其他测量采用「共同上限」，在理解和监测模型行为达到相应里程碑之前，不越过这些上限。实验室很少公开这类数据。Kaplan 表示乐于合作寻找共同的定速度量，因此对等公开了 Anthropic 的曲线。他同时指出，loss（常表述为困惑度）衡量的是原始预训练模型压缩文本的能力，并不取决于第二阶段的强化学习；而 RL 阶段才会教模型解题、写代码，以及成为有用、诚实、无害的助手。把 loss 当作上限，有三个缺点：它漏掉了模型能力的很大一部分——大规模 RL 曾在 Epoch Capabilities Index 一类指标上带来明显提升，却几乎不改变 loss；它容易被博弈，实验室可以让 loss 看起来更差，而模型并不因此变弱；如果只限制预训练 loss，实验室会被激励把 RL 做大，而这可能是更危险的路径。尽管如此，他认为 loss 仍然远好于用总训练算力来衡量能力，因为算法进步很快，而且公开讨论往往高估了他们的训练算力。

配图说明也写得很清楚：Anthropic 和 OpenAI 的数据集与单位不同，曲线高度不可直接比较；图中 Anthropic 内部 loss 最低的模型，是他们内部部署的最强模型。部分 Claude 模型的 loss 测的是接近最终的检查点，日期按内部发布，Claude 1 和 Claude 2 则按公开发布。

**为什么值得看**：这不是产品发版，而是两家前沿实验室很少见的数据对等公开。它提醒一件对写代码的人同样有意义的事：预训练 loss 下降，并不等于写代码、做 agent 的能力同步提高；真正拉开差距的，往往发生在 RL 之后。

**原帖与资料**：[Anthropic 官方：Kaplan 分享预训练 loss 曲线](https://x.com/AnthropicAI/status/2128932614069444731)
[研究文章：Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)

[![Anthropic 官方配图：Anthropic 与 OpenAI 模型的预训练 loss 趋势；两者的数据集和单位不同，高度不可直接比较](/images/twitter-hots/2026-12-05/10-anthropic-loss.jpg)](https://x.com/AnthropicAI/status/2128932614069444731)
