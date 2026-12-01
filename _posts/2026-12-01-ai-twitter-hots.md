---
layout: post
title: "AI Twitter 热点 · 2026-12-01"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Grok Build, Cursor, Claude Security, Claude Projects, Claude Sonnet 4.5, OpenCode, Inkling-2-Mini, Pi, Anthropic
lang: zh
translation_key: ai-twitter-hots-2026-12-01
issue: 78
item_count: 6
headline: "Cursor 更名为 Grok Build，Claude Security 可在 GitHub Action 里审 PR，Sonnet 4.5 从 API 下线"
highlights:
  - label: "Grok Build"
    text: "Cursor 桌面端正式更名为 Grok Build。官方保留 Cursor 的 logo，并称 IDE、云端 agent 和第三方模型都还能照常用；Agents Window 已重写，官方文章写明响应速度快了 3 倍。"
  - label: "Claude Security"
    text: "Claude Code 的安全插件现在可以作为 GitHub Action 运行，审查 pull request 里的漏洞、给出可提交的修复建议，也可以阻止合并。该插件仍是 beta，Action 不支持用订阅账号登录。"
  - label: "Sonnet 4.5"
    text: "Claude Sonnet 4.5 按计划从 Claude API 退休，继续调用会失败。官方建议迁移到 Sonnet 5.5；其他云平台的时间表可能不同。"
products: [Grok Build, Cursor, Claude Security, Claude Code, Claude Projects, Anthropic, Claude Sonnet 4.5, OpenCode, Inkling-2-Mini, Pi, Hugging Face]
stats:
  - value: "3 倍"
    caption: "Grok Build 官方文章写明，重写后的 Agents Window 响应速度快了 3 倍"
  - value: "70.8%"
    caption: "Inkling-2-Mini-pi-adapted 在 1 小时预算下的 Terminal-Bench 2.1 pass@3；同一评测设定下，基础模型为 56.2%"
  - value: "125T"
    caption: "OpenCode 公布的 Hy4 flash 上线两周 token 用量，覆盖 164.8K 用户"
stat:
  value: "3 倍"
  caption: "Grok Build 官方文章写明，重写后的 Agents Window 响应速度快了 3 倍"
---

周二的时间线几乎被一件改名消息占满。Cursor 的产品被统一到 Grok Build 这个名字下，官方说 Agents Window 已经重写，响应更快、占用更少内存。同一天，Anthropic 把 Claude Security 做成可在 GitHub Action 里跑的 PR 审查，并把新版 Projects 开放给 Team 和 Enterprise；Claude Sonnet 4.5 也按计划从 Claude API 下线。

## 今日推荐

- **Grok Build**：Cursor 桌面端正式更名，官方保留 Cursor 的 logo，并称 IDE、云端 agent 和第三方模型都还能照常用。

- **Claude Security**：Claude Code 的安全插件现在可以作为 GitHub Action 运行，审查 PR、建议可提交的修复，也可以阻止合并。

- **Sonnet 4.5**：按计划从 Claude API 退休，继续调用会失败；官方建议迁到 Sonnet 5.5。

## 1. Cursor 更名为 Grok Build

SpaceX 旗下的 Grok Build 官方账号发了一则短讯：今天起，Cursor 成为 Grok Build。官方还说，产品「从头重写」，「快了 3 到 10 倍，内存占用也更低」，并配了一支宣布视频。

在随后的帖子里，官方把边界说得更清楚：两个品牌统一到 Grok Build 这个名字下，但保留 Cursor 的 logo；Cursor 桌面应用现在就叫 Grok Build；终端里的 Grok Build TUI 则跑 Cursor 的 agent 引擎。官方强调，IDE、云端 agent 和第三方模型都还和以前一样能用。了解更多的入口是官方新闻稿。

这篇发布在 grok.com 的文章补充了背景：今年 8 月，SpaceX 完成了对 Cursor 的收购，并把 SpaceXSI 与 Cursor 的团队放在一起。现在他们把产品线统一到 Grok 这个家族名字下：Grok 是通用聊天助手，Grok Build 是面向开发者和企业团队的编码应用，此外还有 Grok Bot、Grok API，以及名为 Grok Origin 的「agent-first」代码仓库。

关于这次重写，官方文章写的是 Agents Window——也就是在 Grok Build 里和编码 agent 打交道的主界面。新版本加载更快、内存占用更低，响应速度快了 3 倍；以前切换很长的 agent 会话可能要等上几秒，官方说现在接近即时。为实现这一点，他们把重活移到了独立的 worker 线程，并写到：Agents Window 不再建立在 IDE 的 VS Code 内部实现之上，而是按同时管理几十乃至上百个 agent 重新设计的。Web 端现在和这个新的 Agents Window 共用同一套基础，所以云端 agent 和 Projects 在浏览器里也可以用。官方还说，这次重写本身就是用 Grok Build Projects 完成的，耗时比原计划的数月更短，只用了数周。新的 Agents Window 即日起开放公测，并会在接下来几周更大规模推开。

文章里还提到近几周加入的能力，包括面向多人协作的 Projects、把作品部署成可分享 URL 的 Apps、Agents SDK，以及本地和云端的 computer use；通过 SSH 运行的 agent 在合上笔记本之后也能继续。终端版 TUI 方面，官方说在保留原有界面的同时，底层换成了改进后的 Cursor agent 引擎，并加入第三方模型支持、把大任务拆给大量 agent 并行、动态记忆，以及子 agent 之间直接通信。这些是官方新闻稿里的产品说明，不等于每一个安装都已经看到全部能力。

改名在开发者时间线上引起了不少抵触。Peter Steinberger 说，Cursor 改名为 Grok Build 让他困惑，因为 Grok 这个品牌在他心里更接近「低防护、不受约束的 NSFW 动漫 Annie」，而不是严肃的企业产品。Gergely Orosz 写得更直：SpaceX 已经正式丢掉了 Cursor 这个品牌；他一直觉得这只是时间问题，但仍然不理解为什么要这么做，因为 Grok 在开发者当中的品牌印象比 Cursor 负面得多。Santiago Valdarrama 则把两边的观感并排放在一起：Cursor 是酷的、走在前面的、气氛正面的；Grok 是过时的、有偏见的、不酷的——「有史以来最糟的一次品牌更换」。Armin Ronacher 回复 Orosz 说，马斯克特别喜欢把已经立住的品牌点着。

需要分清的是：收购发生在今年 8 月，并不是今天才宣布的。今天落地的，是品牌统一、桌面端改名，以及官方对 Agents Window 重写和一系列产品能力的说明。官方也写明，第三方模型选择会保留。

**为什么值得看**：这不是一次换皮那么简单。Cursor 是过去两年里开发者识别度很高的编码产品名字，今天它被收进 Grok 的产品家族。对还在用这个编辑器的人，今天能确认的是：名字变了，logo 还在，官方承诺 IDE、会话和第三方模型还能用；至于「3 到 10 倍」这种速度数字，目前只能当作官方自己的表述。品牌层面的反感也很集中，这会影响企业采购和开发者去留，值得单独看一眼。

**原帖与资料**：[Grok Build：Cursor 成为 Grok Build](https://x.com/build/status/2127470300136964424) · [Grok Build：保留 logo，第三方模型照旧](https://x.com/build/status/2127470306210312323) · [官方新闻稿：Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build) · [Peter Steinberger：品牌观感让人困惑](https://x.com/steipete/status/2127518604203864384) · [Gergely Orosz：丢掉了 Cursor 这个品牌](https://x.com/GergelyOrosz/status/2127483428991914294) · [Santiago Valdarrama：最糟的一次品牌更换](https://x.com/svpino/status/2127545637495288069) · [Armin Ronacher：喜欢把立住的品牌点着](https://x.com/mitsuhiko/status/2127516850598686728)

[![Grok Build 官方宣布：今天起，Cursor 成为 Grok Build](/images/twitter-hots/2026-12-01/01-grok-build.jpg)](https://x.com/build/status/2127470300136964424)

---

## 2. Claude Security：可以在 GitHub Action 里审 PR

Claude 官方开发者账号宣布：Claude Code 的 Claude Security 插件现在可以作为 GitHub Action 运行。它会审查 pull request 里的漏洞，给出可以直接提交的修复建议，也可以阻止合并。官方还写到，你可以用它整理扫描器发现的问题、缩小攻击面，并实时查看扫描过程。

同一条帖子的后续说明了范围和限制：该插件在付费方案、Claude API 和云厂商上处于 beta；扫描可能会消耗大量 token；GitHub Action 不支持用订阅账号登录。安装方式是 `/plugin install claude-security@claude-plugins-official`。文档在 Claude Code 的官方文档站。

**为什么值得看**：AI 写代码的速度快了之后，PR 的量也会上去，安全审查如果还只靠人盯，很容易成为瓶颈。官方选择把已经有的安全插件接到 CI 里，还允许用它拦住合并，这是一个很具体的产品动作。需要注意的是它仍是 beta，而且 Action 不能走订阅登录、扫描可能很费 token，接入之前要把成本和权限边界看清楚。

**原帖与资料**：[ClaudeDevs：Claude Security 可作为 GitHub Action 运行](https://x.com/ClaudeDevs/status/2127487260300079139) · [ClaudeDevs：beta 范围与限制](https://x.com/ClaudeDevs/status/2127487264725094540) · [文档：Claude Security](https://code.claude.com/docs/en/claude-security)

[![Claude Security 在 GitHub pull request 里给出安全审查和修复建议](/images/twitter-hots/2026-12-01/02-claude-security.jpg)](https://x.com/ClaudeDevs/status/2127487260300079139)

---

## 3. Claude Projects：Team 和 Enterprise 也可以用了

Anthropic 官方账号 Claude 发帖说：Projects 现在以 beta 形式向 Team 和 Enterprise 方案开放。你可以把「回答一份 RFP」或「做一次代码迁移」这样的大任务交给它，它会把工作拆成多个线程并行推进。管理员决定要不要在自己的组织里打开。官方介绍文章在 claude.com。

Claude 的开发者账号把同一件事说得更操作化：Claude Code Projects 的公开 beta 已扩展到 Team 和 Enterprise。要启用，需要由 Owner 在组织设置的 Projects 里打开 Project coordinator。

官方文章补充了产品形态上的变化。过去的 projects 更像是把聊天、文件和说明收在一个文件夹里，每次对话要自己开。新的项目会有一个名为 coordinator 的主对话：你在这里描述工作，Claude 负责把任务分到各个线程并推进。你可以在主对话里看进度，也可以点进某个线程去管细节。新的线程会带上项目说明；云端线程还会用到项目记忆，合上笔记本之后也能继续跑。新项目可以从 Chat 和 Code 两个入口打开，并且默认不与组织里的其他成员共享。原来的项目现在叫做 classic projects，仍然可以照常用；升级是可选的，而且只有创建者能操作，部分共享项目和自定义数据保留的组织在上线时还不能升级。

文档还写到：Pro、Max、Ultra 上也在逐步推开，如果看不到入口可以加入等候名单；Team 和 Enterprise 若看不到，需要请 Owner 打开。

**为什么值得看**：这把「一个大任务、多条并行云端线程」从早期用户和更高档个人方案，推进到了团队和公司账号。对已经在用 Claude Code 的组织，今天要确认的不是又一项模型分数，而是管理员要不要打开 Project coordinator，以及经典项目要不要升级。

**原帖与资料**：[Claude：Projects 向 Team 和 Enterprise 开放 beta](https://x.com/claudeai/status/2127510153205608636) · [Claude：由管理员决定是否打开](https://x.com/claudeai/status/2127510156435169708) · [ClaudeDevs：如何打开 Project coordinator](https://x.com/ClaudeDevs/status/2127508383783903626) · [官方介绍：Claude projects 现已在 Team 和 Enterprise 上进入 beta](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise) · [文档：用 Projects 协调进行中的工作](https://code.claude.com/docs/en/claude-projects)

[![Anthropic 介绍 Claude projects 已对 Team 和 Enterprise 开放 beta](/images/twitter-hots/2026-12-01/03-claude-projects.jpg)](https://x.com/claudeai/status/2127510153205608636)

---

## 4. Claude Sonnet 4.5 从 Claude API 下线

Anthropic 的平台文档在 11 月 30 日的更新里写明：Claude Sonnet 4.5（`claude-sonnet-4-5-20250929` 和别名 `claude-sonnet-4-5`）已从 Claude API 退休。再向这个模型发请求会失败；官方建议迁移到 Claude Sonnet 5.5。

这不是今天才宣布的决定。9 月 30 日，Anthropic 已经把该模型标为 deprecated，并预告在 11 月 30 日从 Claude API 退休。模型淘汰页面确认：在 Anthropic 自己运营的平台上，退休日期就是 2026 年 11 月 30 日；在 Claude Models on Google Cloud（由 Google 管理）以及 Amazon Bedrock（bedrock-runtime）上，它仍作为 deprecated 模型提供；其他云平台的时间表可能不同。Claude API 上，对已退休模型的 Messages 请求会返回 404 `not_found_error`。

Sonnet 4.5 发布于 2025 年 9 月 29 日，到今天大约 427 天。时间线上有人把它称作 2025 年最有代表性的编程模型之一，并提醒：如果流水线里写死了旧的模型 ID，现在就该改掉并做回归。

**为什么值得看**：退休日期是提前两个月写进文档的，但「今天开始请求会失败」是会直接中断自动化的。任何还把 `claude-sonnet-4-5` 写死在脚本、代理或网关里的人，应先确认自己走的是哪条平台，再按官方迁移说明换成 Sonnet 5.5。

**原帖与资料**：[TekonBurns：Sonnet 4.5 已从 Claude API 下线](https://x.com/TekonBurns/status/2127492750270726266) · [文档：Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) · [文档：Migrating from Claude Sonnet 4.5 or earlier](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide)

[![文档截图：Claude Sonnet 4.5 已从 Claude API 退休](/images/twitter-hots/2026-12-01/04-sonnet-45-retire.jpg)](https://x.com/TekonBurns/status/2127492750270726266)

---

## 5. OpenCode：HungerG 揭晓为 Step 5，Hy4 flash 给出用量，以及手机端视频

OpenCode 官方连续发了几条产品消息。一条说：HungerG 其实是 StepFun 的 Step 5；上线第一周用了 9T tokens、覆盖 31.4K 用户，现在已经可以在 OpenCode Go 里使用。另一条说：Hy4 flash 上线两周，用了 125T tokens，覆盖 164.8K 用户；你可以继续在 OpenCode 里免费使用，或者用 OpenCode Go 以 10 美元换 100 美元额度。官方配图还写明，Hy4 flash 来自腾讯，11 月 16 日发布。

HungerG 此前一直以隐蔽模型的身份出现在讨论里，11 月 29 日的日报还提到它的免费窗口还在。今天官方把它的身份和使用规模一并说明，并把它放进了 OpenCode Go。这些用量数字来自官方帖文，没有在帖子里给出统计口径的更多细节。

同一天，官方还发了一支标题为「OPENCODE IPHONE ANDROID」的视频，并指向 opencode.ai/mobile。按照产品页的说明，OpenCode Mobile 是电脑上 OpenCode 的遥控器，而不是把完整的编码 agent 搬到手机里跑：你可以在手机上查看和接管会话，也可以呼叫一个会话、用语音跟 agent 说话。连接方式是在电脑上运行 `opencode pair --remote`，用一次性的链接或二维码把手机配上。11 月 28 日的讨论里，团队还在说 iOS 应用的 App Store 审核被分错类、已经超过一个月；今天官方用一支视频，把 iPhone 和 Android 应用一并推到前台，并指向产品页上的商店下载入口。

**为什么值得看**：OpenCode 今天同时在讲模型供应和手机遥控。HungerG 不再是一个没有名字的免费窗口，而是被指认为 StepFun 的 Step 5，并进入 Go；Hy4 flash 则给出了两周的用量。手机端的定位也很清楚：它远程驱动你自己电脑上的会话，适合人离开工位之后继续盯进度、补一句指令，而不是在手机上独立跑完整的开发环境。

**原帖与资料**：[OpenCode：HungerG 是 StepFun 的 Step 5](https://x.com/opencode/status/2127435851017916564) · [OpenCode：Hy4 flash 两周用量](https://x.com/opencode/status/2127442432409399313) · [OpenCode：iPhone 和 Android](https://x.com/opencode/status/2127483593572139374) · [产品页：OpenCode Mobile](https://opencode.ai/mobile)

[![OpenCode 公布 Hy4 flash 上线两周的用量：125T tokens，164.8K 用户](/images/twitter-hots/2026-12-01/05-opencode-hy4.jpg)](https://x.com/opencode/status/2127442432409399313)

---

## 6. 面向 Pi 的 Inkling-2-Mini 适配器正式发布

Hugging Face 的 Clément Delangue 宣布，发布 Inkling-2-Mini-pi-adapted，并同时提供 GGUF、训练配方、评测轨迹和数据。这是把 Thinking Machines 的 Inkling-2-Mini，专门适配给 Pi 这套编码 agent 环境。

官方给出的数字是：在 Terminal-Bench 2.1 上，适配后的模型用 25 分钟就能达到基础模型 60 分钟的分数；在同样 1 小时预算下，pass@3 从 56.2% 升到 70.8%。在两边都能做对的任务上，Terminal-Bench 2.1 的输出 token 少 38%、工具调用少 22%；SWE-bench Pro 的困难子集上，输出 token 少 40%、工具调用少 33%。他们用强化学习训练，奖励成功解题，同时鼓励更省的工具使用和更少的无用 token。一个有意思的发现是：如果时间和上下文预算给得非常宽，两边能解出的 Terminal-Bench 任务数差不多，但适配版把解出题目的中位时间从 12 分钟降到了 8 分钟。发布还包含 UltraTerminals，一个包含 2,597 个强化学习环境的新数据集。

这不是这个方向的第一次尝试。11 月 28 日的日报已经写过面向 Pi 的 Inkling 适配器预览。模型卡也提醒：这次发布针对 reasoning effort 为 high 的设置；effort 为 none 时，应看更早的 preview 版本。评测是在 pi 1.7.0 和 HF Sandboxes 等设定下做的，基础模型卡上的分数不能直接拿来对比，只应在这张卡片内部比较基础模型和适配器。

Pratik Wadher 在自己的 Mac mini 上做了一组对照：同一套 Inkling-2-Mini、同样 8 个编码任务、同样用 Pi、8-bit MLX，唯一差别是要不要加上这个为 Pi 训练的 LoRA。他说，能跑通的应用中位数从 8 个里的 3 个升到 5 个，行为测试从 67 项里的 28 项升到 42 项，每个成功应用的时间和 token 也有下降。这是一个人的实验，不能当成官方榜单的复现。

同一天，DHH 展示了另一边的本地用法：他用 Inkling2 Mini，配合 Omarchy 的游戏制作 skill，在 RTX Spark 笔记本上大约 20 分钟做出了一个游戏，并说「没有出错，全部能跑」。他立刻补了一句：这当然不是 Fable，但让他吃惊的是，这些都在一台笔记本上本地完成。这是基础模型加上本地 skill 的演示，不一定用了今天的适配器。

**为什么值得看**：同样一个开源模型，专门为它实际运行的 harness 做强化学习适配之后，官方评测显示的主要收益是「同样时间内做完更多」和「做对时更省 token 和工具调用」，而不是在无限预算下突然能解更多题。对已经在用 Pi 或想在本地跑 Inkling 的人，今天可以下载的是完整发布，而不只是几天前的 preview。

**原帖与资料**：[Clément Delangue：发布 Inkling-2-Mini-pi-adapted](https://x.com/ClementDelangue/status/2127438618348146891) · [模型卡：harness-hub/Inkling-2-Mini-pi-adapted](https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted) · [Pratik Wadher：在 Mac mini 上的对照实验](https://x.com/pratikg/status/2127554538953756783) · [DHH：用 Inkling2 Mini 在本地做了一个游戏](https://x.com/dhh/status/2127369044760359006)

[![Hugging Face 发布 Inkling-2-Mini-pi-adapted 的说明图](/images/twitter-hots/2026-12-01/06-inkling-pi.jpg)](https://x.com/ClementDelangue/status/2127438618348146891)
