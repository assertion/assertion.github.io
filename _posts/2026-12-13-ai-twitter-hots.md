---
layout: post
title: "AI Twitter 热点 · 2026-12-13"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, GPT-6.3 Astra, Codex, T3 Code, Theo, poteto, rageprompt, skill compression, Devin, badlogic, pi, Baku, Blender, OpenCode, open-weight models, thdxr, Interoperable Context, Manus, Ollama
lang: zh
translation_key: ai-twitter-hots-2026-12-13
issue: 90
item_count: 10
headline: "GPT-6.3 Astra 发布后的第二天：采用太快导致速度下降，Theo 说 OpenAI 再次占据 Pareto 线；poteto 发出 rageprompt like a super overlord"
highlights:
  - label: "GPT-6.3 Astra"
    text: "Tibo Sottiaux 说他们从未见过一个模型的采用增长这么快，套餐上的默认和快速速度略有下降，随后表示速度已回到目标范围。他还建议用时间约束来指挥模型。Theo 说 OpenAI once again owns the Pareto line。"
  - label: "T3 Code"
    text: "Theo 发帖说 T3 Code 里的 Codex 用量昨天翻倍。配图显示，12 月 11 日 Codex 在 T3 Code 中的占比从 12 月 10 日的 15.5% 升到 32.7%。同日他还介绍了 T3 Code 0.1.16。"
  - label: "poteto"
    text: "poteto 发帖 rageprompt like a super overlord，列出一串用命令口吻指挥 agent 群做游戏的提示，包括并行做 5 个版本只留最好的、用上万个无头 bot 找穿模和崩溃。他还引用自己 10 月的帖子说 we are seeing this happen in real time，那条帖子提出了 skill compression。"
products: [GPT-6.3 Astra, Codex, T3 Code, Devin, pi, Baku, OpenCode, Manus, Ollama, Interoperable Context]
stats:
  - value: "32.7%"
    caption: "12 月 11 日 Codex 在 T3 Code 中的用量占比，12 月 10 日为 15.5%"
  - value: "10"
    caption: "本期收录的讨论条数"
  - value: "12 月 8 日"
    caption: "Baku 的 GitHub 仓库创建日期，早于当天的介绍帖"
stat:
  value: "32.7%"
  caption: "12 月 11 日 Codex 在 T3 Code 中的用量占比，12 月 10 日为 15.5%"
---

周日的时间线，讨论仍围绕发布后第二天的 GPT-6.3 Astra，但焦点从发布本身转到了使用之后的情况。Tibo Sottiaux 说他们从未见过一个模型的采用增长这么快，套餐上的速度一度略有下降，后来表示已回到目标范围。他还建议用「我两分钟后就要」或「你可以花 20 分钟」这样的时间约束来指挥模型。Theo 贴出 slopalytics 的图表，说 OpenAI once again owns the Pareto line。

产品和用法侧，Theo 说 T3 Code 里的 Codex 用量昨天翻倍，并介绍了 T3 Code 0.1.16。poteto 发了一条 rageprompt like a super overlord，用命令口吻列出指挥 agent 群做游戏的提示；他还引用自己 10 月提出 skill compression 的帖子，说 we are seeing this happen in real time。dabit3 说 Devin 已经更像一个 AI Engineering 的操作系统，配图里可以选择 Ubuntu、macOS、Windows 机器和多个 outpost。

观点和生态侧，badlogic 说过去两个月做的系统设计决策比以往任何时候都多，并认为前沿模型给出的设计对超过 CRUD 的应用都很糟糕。jerryjliu0 认为 Codex 是三家前沿实验室里最好的应用，理由是远程机器的处理。thdxr 引用 Baku 的介绍视频，说这是他见过借助 AI 做出的最疯狂的视频之一；他自己还两次谈到开放权重模型。Manus 和 Ollama 表示支持 Interoperable Context，主张用户的文档和 skills 能跟着人换工具。

## 今日推荐

## 1. GPT-6.3 Astra：发布后的第二天，采用速度、时间约束和 Pareto 线

Tibo Sottiaux 发帖：GPT-6.3 Astra answers well to time-based constraints。他建议试试对它说「Quick, I need this in 2 mins」，或者「You can take 20 mins on this, no problem it's not urgent and I prefer it to be very polished」。

随后他说，他们从未见过一个模型的采用增长这么快，而且在流量通常见顶的时候，它还在继续增长。套餐上 GPT-6.3 Astra 的默认速度和快速速度都略有下降，他们正在快速调配大量算力来修复；API 没有问题。几个小时后他更新：速度已回到目标范围，Go wild。

Theo 发帖：OpenAI once again owns the Pareto line。Opus 5.5 had an incredible run, but it has finally been trumped。配图是 slopalytics 的 Cost vs intelligence 图，画出了 Pareto line。他接着引用自己这条帖子说，时间图更夸张，配图是 Time per task vs intelligence。

Theo 还在更早的时候说：Anthropic is now in 3rd place. Wild.

**为什么值得看**：昨天的讨论集中在发布本身，今天的讨论转向发布之后：采用增长带来的速度压力、用时间而不是推理档位来指挥模型，以及第三方图表上的成本与能力位置。这些都是发布之后才出现的新信息。

**原帖与资料**：[Tibo Sottiaux：时间约束](https://x.com/thsottiaux/status/2131634402371518654)
[Tibo Sottiaux：采用增长和速度下降](https://x.com/thsottiaux/status/2131814510151516209)
[Tibo Sottiaux：速度回到目标范围](https://x.com/thsottiaux/status/2131869234397696476)
[Theo：OpenAI 再次占据 Pareto 线](https://x.com/theo/status/2131896578692776210)
[Theo：时间图更夸张](https://x.com/theo/status/2131896894200979546)
[Theo：Anthropic is now in 3rd place](https://x.com/theo/status/2131578895006892119)

[![slopalytics 的 Cost vs intelligence 图：横轴是每个任务的成本，纵轴是 Intelligence index，虚线是 Pareto line，图例中有 Fable 5.2 和 GPT-6.3 Astra](/images/twitter-hots/2026-12-13/01-astra-pareto.jpg)](https://x.com/theo/status/2131896578692776210)

---

## 2. T3 Code：Codex 用量翻倍，0.1.16 发布

Theo 发帖：Codex usage in T3 Code doubled yesterday. I wonder why? 配图标题写着 Codex came within 0.24 points of its October high，副标题说 Codex 收复了从 10 月 24 日到发布前一天所失去份额的 98.6%。图中 10 月 24 日为 32.90%，12 月 8 日降到 14.3%，12 月 11 日回到 32.66%。下方表格显示，Codex 占比在 12 月 10 日为 15.5%，12 月 11 日为 32.7%；Codex turns 从 2.24M 增加到 4.20M。

同一天，Theo 介绍 T3 Code 0.1.16：他说这个版本包含 1,306 项改动，来自 143 位贡献者，GPT-6.3 Astra 认为发布说明低估了它，所以他列出了全部变化。新功能包括 thread groups（beta）、pop-out windows（beta）、subagents panel、面向 Codex、Claude、Pi 和 OpenCode 的 background compaction（beta）、自定义前端，以及 GPT-6.3 Astra 成为默认的 Codex 模型；linked environments 从 Labs 毕业。配图上的发布页写的是 1360 changes from 143 contributors。

**为什么值得看**：T3 Code 同时接入多家的编码 agent，它里面的用量变化可以看作开发者在模型之间切换的一个侧面。用量翻倍和 0.1.16 把 GPT-6.3 Astra 设为默认 Codex 模型，发生在同一段时间里。

**原帖与资料**：[Theo：T3 Code 里的 Codex 用量翻倍](https://x.com/theo/status/2131897821595131938)
[Theo：T3 Code 0.1.16](https://x.com/theo/status/2131866365023965508)

[![T3 Code 中 Codex 用量占比图：12 月 8 日降到 14.3%，12 月 11 日回到 32.66%，下方表格显示 12 月 11 日占比 32.7%、turns 4.20M](/images/twitter-hots/2026-12-13/02-t3-code-codex-usage.jpg)](https://x.com/theo/status/2131897821595131938)

---

## 3. poteto：rageprompt like a super overlord

poteto 发帖：rageprompt like a super overlord。下面是一串用命令口吻写的提示：

- 派出大量 agent，并行做出 5 个不同版本的游戏，留下最好的，删掉其余的。
- 派出 10,000 个无头 bot 在地图上捣乱，直到它们穿墙、复制物品或让服务器崩溃；把每次崩溃存成回放种子，直到 10,000 个全部通过才停。
- 让 bot 像最令人讨厌的老鼠一样打 1,000 场比赛，找出所有畸形策略，并修掉其中无聊的部分。
- 找出战利品和撤离循环里所有隐含的不变量（不能复制、不能软锁、不能穿出边界），证明它们，或者给出反例。
- 把每个糟糕的 bug 变成永久的性质测试，让下一轮 swarm 无法再次引入。
- 在市中心生成 200 辆爆炸的汽车，持续分析性能直到稳定在 120fps，然后删掉一半代码而不破坏任何东西。
- 别再跟我说「it works」。我买 token 是为了让你知道问题在哪。启动游戏，用实证去验证。

帖子最后列了一串可以「对着 swarm 喊」的词，包括 favor the shooter、bullet magnetism、coyote time、input buffering、pity timer、rubber banding 和 AI director 等游戏设计术语。poteto 随后在回复里说：we should rename prompts to “op spells”。

在这之前，poteto 发过一条 just updated my bio，附带的视频里出现了 xQc 的直播画面，画面中 poteto 的简介写着 generational prompter。

**为什么值得看**：这条提示把并行生成、bot 群测试、性质测试和性能分析写成了对 agent 的命令，而且要求 agent 自己启动游戏验证，而不是报告「it works」。它展示的是一种把测试和验证一起交给 agent 群的写法。

**原帖与资料**：[poteto：rageprompt like a super overlord](https://x.com/poteto/status/2131783153215766591)
[poteto：把 prompts 改名为 op spells](https://x.com/poteto/status/2131849254553747496)
[poteto：just updated my bio](https://x.com/poteto/status/2131567788917473286)

[![根据 poteto 帖子整理的卡片：rageprompt like a super overlord，以及并行做 5 个版本、派出 10,000 个无头 bot、别再说 it works 等提示](/images/twitter-hots/2026-12-13/03-poteto-rageprompt.jpg)](https://x.com/poteto/status/2131783153215766591)

---

## 4. poteto：skill compression，我们正在实时看到它发生

poteto 发帖：we are seeing this happen in real time。他引用的是自己 10 月 9 日的帖子。

那条帖子说，最近有一些关于软件工程技能的讨论。他有些矛盾：一方面觉得软件工程的原则和模式仍然重要，另一方面也在想，会不会有一天它们不再那么要紧。不是说它们不再有用，而是在以直觉方式使用 agent 时，自己的直觉可以补上空白，而不必明确知道 agent 在做什么。

他的类比是第一代 iPhone：二十年前拍电影需要专业人士和昂贵设备，现在只要一部手机和一些创意，就能拍出对新受众有吸引力的内容。他不知道有没有现成的词，想把这叫做 skill compression：过去被专家把持、门槛很高的东西，变得能被一批新的创作者使用，并形成全新的玩法。细节逐渐淡去，技艺不再是了解设备及其用法，而是如何创造性地使用它。帖子最后说，我们会看到整整一代从未见过、也没写过一行代码的 builder 做出了不起的东西。

**为什么值得看**：poteto 没有解释今天看到了什么，只说这件事正在实时发生，并把自己两个月前的判断重新拿出来。这条帖子把「agent 让谁能做出东西」的问题，和具体的工程技能讨论连在了一起。

**原帖与资料**：[poteto：we are seeing this happen in real time](https://x.com/poteto/status/2131814953074192871)
[poteto：10 月 9 日关于 skill compression 的帖子](https://x.com/poteto/status/2108697834581340358)

[![根据 poteto 帖子整理的卡片：we are seeing this happen in real time，以及 10 月 9 日帖子中对 skill compression 的解释](/images/twitter-hots/2026-12-13/04-skill-compression.jpg)](https://x.com/poteto/status/2131814953074192871)

---

## 5. Devin：dabit3 说它更像 AI Engineering 的操作系统

dabit3 发帖：Some people still think Devin is a coding agent, but at this point it's more of an operating system for AI Engineering。

配图是 Devin 的新建会话界面。机器选项里有 Ubuntu、macOS 和 Windows，规格从 2 vCPU、8 GB 到 32 vCPU、128 GB，磁盘从 128 GB 到 512 GB，还可以选择 NVIDIA T4 和 nested virtualization。Outposts 一栏列出 EC2、Hetzner、NVIDIA Jetson Orin 和 Steam Deck，下方注明机器的可用性由所选环境在设置中配置。

这条讨论接在前一天 Devin Bots 可以在用户自己的机器上设 outpost 之后。

**为什么值得看**：昨天的讨论是 Devin Bots 能在哪些机器上执行，今天的帖子把 Devin 的定位从编码 agent 扩展到运行这些 agent 的环境。配图把云端机器规格和自有设备的 outpost 放在同一个选择界面里。

**原帖与资料**：[dabit3：Devin 更像 AI Engineering 的操作系统](https://x.com/dabit3/status/2131889856976695535)

[![Devin 新建会话界面：机器选项包括 Ubuntu、macOS 和 Windows，可选择 CPU、内存、磁盘和 NVIDIA T4，Outposts 一栏有 EC2、Hetzner、NVIDIA Jetson Orin 和 Steam Deck](/images/twitter-hots/2026-12-13/05-devin-operating-system.jpg)](https://x.com/dabit3/status/2131889856976695535)

---

## 6. badlogic：系统设计决策，和前沿模型给出的设计

badlogic 发帖：i've never had to make so many system design decisions in my life as i had to in the past 2 months。

他接着说，前沿模型（sota）仍然会用纸面上看起来还行的设计把人引进去，必须忍住。对于任何超过 CRUD 应用的东西，这些设计都很糟糕。有人可能觉得这无所谓，因为模型什么都能应付，但其实有所谓：它们会乐意堆出几十万行相互纠缠的意大利面模块，因为上下文有限而只做局部修补，然后在全局上把事情搞砸，形成自我强化、不断增长的意大利面团。他说自己找到的唯一能稍微控制住局面的办法，是在系统原语上投入大量思考，设置强有力的护栏，并强迫模型使用这些原语。结果仍然是意大利面，但是手工意大利面。

他总结：人类工程依然健在。如果你以为可以把这些全部交给前沿模型，你和你的 agent 以后会过得很糟。这并不意味着前沿模型在高质量地实现复杂东西时不是怪物，但它们仍然需要在很低的层面上知道要构建什么、怎么构建。

他还说，hyper waterfall，也就是事先用大量设计文档、PRD 之类把一切规划好，同样是坏主意，这些东西经不起和现实的接触，要快速迭代、失败、重新设计。最后一句是：所有抽象和设计都以各自的方式糟糕，但你最好理解自己系统的缺陷，前沿模型 agent 不能替代这一点。

**为什么值得看**：pi 的作者从自己的实践出发，讨论的不是模型能不能写代码，而是谁来决定系统怎么设计。他的答案是人要设计系统原语，并用它们约束模型。

**原帖与资料**：[badlogic：过去两个月的系统设计决策](https://x.com/badlogicgames/status/2131828873130279236)
[badlogic：前沿模型给出的设计](https://x.com/badlogicgames/status/2131829794702516336)
[badlogic：人类工程依然健在](https://x.com/badlogicgames/status/2131830459738804480)
[badlogic：hyper waterfall 也是坏主意](https://x.com/badlogicgames/status/2131831553504198694)
[badlogic：理解系统的缺陷](https://x.com/badlogicgames/status/2131832182612078767)

[![根据 badlogic 帖子整理的卡片：前沿模型会用纸面上看起来还行的设计把人引进去；控制局面的办法是在系统原语上投入思考并设置护栏；人类工程依然健在](/images/twitter-hots/2026-12-13/06-badlogic-system-design.jpg)](https://x.com/badlogicgames/status/2131829794702516336)

---

## 7. Baku：给 agent 用的常驻无头 Blender

thdxr 引用一条视频发帖：this is one of the craziest videos i've seen someone make with the help of ai。

被引用的是 kmdrfx 的帖子：Meet Baku — warm, headless Blender for agents, with snapshots and exact rollback. Made this video with it. Agents write Psychoscript. 帖子还说，即将彻底从 Blender 中移除所有 Python，并获得很大的性能提升。

GitHub 仓库 anomalyco/baku 的描述是：面向 agent 的无头 Blender，常驻守护进程，提供 CLI 和 MCP，用 JavaScript 形式的 bpy API（Psychoscript，不用 Python）。README 写着不需要插件，也不允许任意 Python，agent 得到的是一种受限语言、精确回滚和快照，运行在保持常驻的无头 Blender 里，支持 Linux x86_64 和 Apple 芯片的 macOS。仓库创建于 2026 年 12 月 8 日，早于这条介绍帖。

thdxr 的回复里，trq212 开玩笑地列出「Opencode launches Baku」等名字，thdxr 回应说这些名字还不够有攻击性。

**为什么值得看**：让 agent 操作 Blender 通常意味着执行 Python 脚本。Baku 换成受限语言，并提供快照和精确回滚，是把 3D 工具改造成适合 agent 反复试错的一种做法。仓库比这条讨论早几天建立。

**原帖与资料**：[thdxr：借助 AI 做出的最疯狂的视频之一](https://x.com/thdxr/status/2131826189434069089)
[kmdrfx：Meet Baku](https://x.com/kmdrfx/status/2131825649447043423)
[anomalyco/baku](https://github.com/anomalyco/baku)

[![Baku 介绍视频的画面：Blender 界面中一个默认立方体位于网格地面上，右侧是物体属性面板](/images/twitter-hots/2026-12-13/07-baku-blender.jpg)](https://x.com/kmdrfx/status/2131825649447043423)

---

## 8. Codex：远程机器带来的切换成本

jerryjliu0 发帖：imo Codex is the best app among the 3 frontier labs。他说，过去一个月新模型陆续出现（fable 5.2、Neon）时，Codex 确实带来了切换成本。

他特别指出，Codex 对远程机器的处理最好。他的大部分工作负载远程跑在 Mac mini 上，但他可以从电脑或手机发起会话，完全没有问题。如果合上笔记本，什么都不会中断，他可以在手机上继续。如果在 Claude 上搭建同样的方式，他只能通过两种办法，各有取舍：通过 SSH 使用 Claude，笔记本长时间关机就会断开；远程控制只能通过网页访问，而且只能控制那个会话。

他后来补充更正：是 6.3 Astra，不是 6.2 Astra，并说 6.2 确实比较吃力。

marcelosomers 引用了 jerryjliu0 的帖子，说 Codex 的远程机器支持被低估了：他在柜子里的 Mac mini 和 Linux NUC 上运行，体验非常神奇，而且惊讶于 Codex 长期以来把这件事支持得这么好。

**为什么值得看**：模型之间的比较之外，这条讨论把留下来的理由放在了应用层：任务跑在哪台机器上，以及换设备时会话是否中断。这也是用户在模型排名变化时不一定换工具的一个原因。

**原帖与资料**：[jerryjliu0：Codex 是三家前沿实验室里最好的应用](https://x.com/jerryjliu0/status/2131618737291776108)
[jerryjliu0：更正为 6.3 Astra](https://x.com/jerryjliu0/status/2131822852295016518)
[marcelosomers：Codex 的远程机器支持被低估](https://x.com/marcelosomers/status/2131882948810928448)

[![根据 jerryjliu0 与 marcelosomers 的帖子整理的卡片：Codex 是三家前沿实验室里最好的应用，对远程机器的处理最好，大部分工作负载远程跑在 Mac mini 上](/images/twitter-hots/2026-12-13/08-codex-remote-machines.jpg)](https://x.com/jerryjliu0/status/2131618737291776108)

---

## 9. 开放权重模型：thdxr 谈闭源与开放的差距

thdxr 发帖：people who are pro open-weight models have no issue with closed ones existing。他说，歧视只发生在另一个方向，maybe we shouldn't be ok with closed models。

后来他又发帖：the gap between closed models and open weight models is the biggest it's ever been after yesterday。他接着问：why are we even talking about limiting access to open weight models。

ClementDelangue 转发了前一条。

**为什么值得看**：两条帖子放在一起，一边说支持开放权重的人并不反对闭源模型存在，另一边说昨天之后闭源和开放权重之间的差距是有史以来最大的。他把这个差距当作反对限制开放权重模型的理由。

**原帖与资料**：[thdxr：支持开放权重的人不反对闭源存在](https://x.com/thdxr/status/2131614816716410978)
[thdxr：闭源与开放权重的差距](https://x.com/thdxr/status/2131792185213493552)

[![根据 thdxr 帖子整理的卡片：支持开放权重模型的人不反对闭源模型存在；昨天之后闭源与开放权重模型的差距是有史以来最大的](/images/twitter-hots/2026-12-13/09-open-weight-gap.jpg)](https://x.com/thdxr/status/2131792185213493552)

---

## 10. Interoperable Context：Manus 和 Ollama 表示支持

Manus 发帖：Your data belongs to you, whichever AI tool you pick next。他们说很高兴加入 Interoperable Context：当文档和 skills 能跟着你走时，agent 才能发挥最好的效果，只有这样，agent 的未来才能产生更大的价值。

Ollama 在回复自己更早一条表示支持的帖子时说，Ollama 决定支持这封信，因为你应该能够从任何地方下载自己的数据和上下文，并保存在本地。他们的目标是解锁更多数据并把它带到本地，就像增加对 Anthropic 和 OpenAI 模型 API 的兼容让更多模型可以在本地、私密地运行一样。你的数据不应该在未经你允许的情况下进入任何产品或服务，包括信上列出的那些。

Interoperable Context 网站写明最近更新于 2026 年 12 月 7 日。网站说，可互操作的上下文让用户可以把信息共享到自己选择的 AI 工具中，例子包括多个 agent 共享的知识库，从单一来源在任何 agent 中复用的插件、skills 和指令，以及一个 agent 创建、另一个 agent 可以使用的文档。网站把 MCP、AGENTS.md、Agent Skills 和 Agent Plugins 列为已经广泛采用的基础。Manus 配图中，Collaborators 是 OpenAI、Notion、Microsoft 和 NVIDIA，Supporters 中有 Manus、Ollama、OpenClaw Foundation、Dropbox 等。

**为什么值得看**：编码 agent 越来越多地依赖 AGENTS.md 和 skills 这类文件。这封信主张这些上下文应该能跨工具迁移，Manus 和 Ollama 的加入说明支持者已经超出最初的几家公司。这封信本身发布于 12 月 7 日，今天的新帖是两家公司表示支持。

**原帖与资料**：[Manus：加入 Interoperable Context](https://x.com/ManusAI/status/2131604318973460667)
[Ollama：支持 Interoperable Context](https://x.com/ollama/status/2131840599280300444)
[Interoperable Context 网站](https://interoperable-context.org)

[![Interoperable Context 配图：Collaborators 为 OpenAI、Notion、Microsoft 和 NVIDIA，Supporters 中有 Manus、Ollama、OpenClaw Foundation、Dropbox、Canva 等](/images/twitter-hots/2026-12-13/10-interoperable-context.jpg)](https://x.com/ManusAI/status/2131604318973460667)
