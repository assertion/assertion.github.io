---
layout: post
title: "AI Twitter 热点 · 2026-12-14"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, trq212, Thariq, spec, mockups, poteto, xQc, Codex, T3 Code, Theo, Claude Code, GPT-6.3 Astra, Tibo Sottiaux, Perplexity, open-weight models, thdxr, OpenClaw, SSH, mitsuhiko, Blood, thermite, rauchg, badlogic, a16z
lang: zh
translation_key: ai-twitter-hots-2026-12-14
issue: 91
item_count: 10
headline: "trq212 讲用 agent 做复杂新项目的方法，引来 poteto 讨论 spec；poteto 和 trq212 上了 xQc 的直播；Theo 说 T3 Code 的长线程加载最多快 137 倍"
highlights:
  - label: "trq212"
    text: "trq212 发帖讲他认为用 agent 做复杂新项目的最好方法：先写详细 spec 并让模型采访你，再做可交互的 html mockup，然后把工作拆开一块块做。poteto 回复说自己喜欢不要 spec、保持流动和迭代。trq212 回应说，他这里说的 spec 指的是一个经过思考的 prompt。"
  - label: "xQc 直播"
    text: "trq212 发帖说 @xqc @poteto and I are live，poteto 引用这条帖子说 megacooking。直播里 xQc 被聊天区推着去用 T3 Code，也给 Codex app 提了反馈；之后 trq212 说 gonna need to build streamer mode into Codex。"
  - label: "T3 Code"
    text: "Theo 说 T3 Code 在很长的线程上应该会明显更快，他花了几天优化数据库层，在自己的真实线程上加载最多快 137 倍。此前他发帖说，刚看到有人还像 2025 年一样在终端里直接用 Claude Code。"
products: [Codex, T3 Code, Claude Code, GPT-6.3 Astra, OpenCode, thermite, Blood]
stats:
  - value: "137x"
    caption: "T3 Code 打开一个工具调用很多的线程，从 12.2 秒降到 89 毫秒"
  - value: "600"
    caption: "Tibo Sottiaux 最终送出的 Pro 100 兑换码数量，最初说有 500 个"
  - value: "10"
    caption: "本期收录的讨论条数"
stat:
  value: "137x"
  caption: "T3 Code 打开一个工具调用很多的线程，从 12.2 秒降到 89 毫秒"
---

周一的时间线，讨论从 GPT-6.3 Astra 发布本身，转向了怎么和 agent 一起做东西。trq212 发帖讲他认为用 agent 做复杂新项目的最好方法：先写详细 spec 并让模型采访你，再做可交互的 html mockup，然后把工作拆开一块块做。poteto 回复说自己喜欢不要 spec、保持流动和迭代；trq212 后来解释，他说的 spec 指的是一个经过思考的 prompt。

直播成了另一条主线。主播 xQc 用 Codex 和 GPT-6.3 Astra 做游戏，聊天区推他去用 T3 Code，他也给 Codex app 提了反馈。随后 trq212 发帖说 @xqc @poteto and I are live，poteto 和 trq212 上了这场直播。Theo 这边，T3 Code 在很长的线程上做了数据库层优化，他说加载最多快 137 倍。

模型和生态侧，Tibo Sottiaux 送出了 600 个 Pro 100 兑换码，让人试用 GPT-6.3 Astra；Perplexity 的 Arav Srinivas 说这个模型在 Perplexity 上的外部用量先超过 100B token，后来超过 200B。开放权重模型的讨论接着昨天继续：OpenClaw 转发了「Open weight models are free speech」，thdxr 说开放权重模型一直处在防守，必须让 Anthropic 转为防守。Theo 批评 SSH 不适合 TUI，也批评各家实验室的远程控制功能。mitsuhiko 写了一篇 A Language For Nobody，谈 agent 为 agent 造语言；thdxr 介绍了 thermite 和它背后的 INFERNO CLUSTER。

## 今日推荐

## 1. trq212：用 agent 做复杂新项目，spec、mockup 和逐步构建

trq212 发帖说，他认为用 agent 做复杂新项目的最好方法是：

- 写一份详细的 spec，让模型采访你。
- 做覆盖核心流程、设计等的可交互 html mockup，一直迭代到感觉满意。
- 把这些上下文交给 agent，拆分工作，一块一块地做。
- 按需要继续迭代。
- 如果偏离得太多，就丢掉重来，带上新学到的信息。

他说，从一份 spec（更不用说一段 prompt）一次生成全部内容仍然不好，即使模型能做到，他通常也会后悔。

有人问起 swarm 和 subagent。trq212 回复说，用 subagent 或 swarm 去拆解一个具体任务并不太有用，主线程就能做到；但拆出独立的工作线程可能有用，比如先做一次规划，再让它「spin off two child sessions to implement each of these characters」。

poteto 回复 trq212：i like not having a spec and keeping it fluid and iterative。她说自己几乎总是在东西被做出来的过程中更了解自己想要什么，所以她会先尽快到达第一个可以对具体成果给出批评性反馈的时刻。

trq212 回应 poteto：他没想到这条帖子会引起这么大反响，他说自己这里用 spec 这个词，意思是「a thoughtful prompt, high entropy tasks require longer prompts」。他引用了自己更早回复 ThePrimeagen 的帖子：spec 可能会过时，而且通常不会鼓励人们把它们放进仓库；但如果做的是无法简洁描述的原创工作，比如找出安全漏洞、做一个有青蛙的马里奥赛车、把这个代码库转成 Rust，就应该预期要写更多关于自己想要什么的内容。

trq212 还说，现在大家对怎样和 agent 合作很感兴趣，他可能会在几个小时后在 X 上直播，展示自己怎么做一直在做的电子游戏。

**为什么值得看**：这条帖子把「先想清楚再做」的做法写得很具体：spec、让模型采访、mockup、分块构建。poteto 的回复代表另一种做法：先做出可以反馈的东西，再在过程中弄清需求。trq212 随后的解释说明，两人的分歧部分在于 spec 这个词指的是什么。

**原帖与资料**：[trq212：用 agent 做复杂新项目的方法](https://x.com/trq212/status/2132202069406994826)
[trq212：swarm 和 subagent](https://x.com/trq212/status/2132210603976782300)
[poteto：喜欢不要 spec，保持流动和迭代](https://x.com/poteto/status/2132243920314872156)
[trq212：spec 指的是经过思考的 prompt](https://x.com/trq212/status/2132248324430610777)
[trq212：可能会直播展示自己的做法](https://x.com/trq212/status/2132216819415228543)

[![根据 trq212 帖子整理的卡片：用 agent 做复杂新项目的方法，包括写详细 spec、让模型采访你、做可交互 html mockup](/images/twitter-hots/2026-12-14/01-trq212-specs-mockups.jpg)](https://x.com/trq212/status/2132202069406994826)

---

## 2. xQc 直播：poteto 和 trq212 上麦，Codex 的 streamer mode

主播 xQc 这几天在直播里用 Codex 和 GPT-6.3 Astra 做游戏。konemuted 发帖说，xQc 正在用桌下的脚踏板和 agent 交流，vibe code 他的游戏。alexmichael 发帖说，OpenAI 的 Codex 负责人 Tibo 可能会上 xQc 的直播。

alexmichael 还发了一段 XQC HAS FEEDBACK FOR THE CODEX APP，xQc 说：「When it's working there should be something in here that says that it's working… it's really a small feedback, but it means a lot」。willdepue 引用这段视频说：good feedback for codex team. please assign someone to watch xqc's whole stream and fix all the papercuts。

trq212 发帖：@xqc @poteto and I are live，附上 Twitch 链接。poteto 引用这条帖子说 megacooking，并在回复里说 we are zerging；trq212 回复 poteto：SWARMING。konstiwohlwend 发帖说 poteto 和 trq212 正在 xQc 的直播上，并喊 @thsottiaux 和 @theo 也进来。直播之后，trq212 发了自己的 Twitch 地址，说以后会多直播。

之后 poteto 发帖：learn more words，附带的视频标题是 XQC ASKED A GROK ENGINEER FOR PROMPT ENGINEERING TIPS AND GOT TOLD TO READ A DICTIONARY。她随后补充：i was being genuine btw lmao，知道更多词、概念和思维模型，就能更清楚地描述自己的愿景。

trq212 发帖：gonna need to build streamer mode into Codex。Theo 回复：I've been asking for this for a year lmao；另一条帖子里 Theo 说：xqc is the new theo。

**为什么值得看**：一位不以写代码为业的主播，在直播里长时间使用编码 agent，并且直接对产品提反馈，Codex 团队的人和做 agent 工具的开发者都在回应。poteto 和 trq212 上直播，把前一条关于 spec 和方法的讨论带到了现场。

**原帖与资料**：[trq212：和 xQc、poteto 一起直播](https://x.com/trq212/status/2132260490281885932)
[poteto：megacooking](https://x.com/poteto/status/2132262051376721948)
[konemuted：xQc 用脚踏板和 agent 交流](https://x.com/konemuted/status/2132194907842592935)
[alexmichael：xQc 对 Codex app 的反馈](https://x.com/alexmichael/status/2132223323379568853)
[willdepue：让人看完 xQc 的直播并修掉小问题](https://x.com/willdepue/status/2132282242487709881)
[poteto：learn more words](https://x.com/poteto/status/2132279637657235527)
[poteto：知道更多词就能更清楚地描述愿景](https://x.com/poteto/status/2132279889122476512)
[trq212：需要给 Codex 做 streamer mode](https://x.com/trq212/status/2132281813284602212)
[Theo：xqc is the new theo](https://x.com/theo/status/2132283319736050136)

[![xQc 直播画面：Codex 里有 poteto 和 trq212 的通话窗口，poteto 显示为 Grok Bot，trq212 显示为 ChatGPT，Prev. Claude；Codex 正在处理 swarm 和 zerg 相关的指令，模型为 GPT-6.3 Astra](/images/twitter-hots/2026-12-14/02-xqc-stream-poteto-trq212.jpg)](https://x.com/poteto/status/2132279637657235527)

---

## 3. T3 Code：长线程加载最多快 137 倍，以及「在终端里直接用 Claude Code」

Theo 发帖：Just saw someone raw dogging Claude Code in a terminal like it was 2025 still。

Theo 后来发帖：T3 Code should feel significantly faster for you (and your agents) on really long threads. 他说自己花了几天优化数据库层，在他的真实线程上加载最多快 137 倍。配图的表格显示，打开一个工具调用很多的线程，从 12.2 秒降到 89 毫秒，快 137 倍；创建带有大量父级历史的线程快 27 倍；翻页浏览 60k 条记录快 23 倍；归档大线程快 15 倍；侧边栏重连快 8.5 倍。图下注明这些是已合并改动的基准测试，普通的短线程几乎没有差别。他还写道，在自己的实际数据上，时间线计数查询的中位数快了 55 倍。

xQc 的直播里，聊天区一直推他用 T3 Code，alexmichael 发了一段 XQC CRASHES OUT AFTER CHAT KEEPS PUSHING HIM TO USE T3 CODE。Theo 引用这段视频说：Idk who's pushing T3 Code on him so hard right now, but tbh it's probably not a great fit for him until we make voice mode 10x better。他接着说：Either way, let him cook! Learning a ton about what a "non dev" building with AI looks like through his streams。

Theo 还引用 joelhooks 的帖子说：idk how OpenAI cooked as hard as they did with prompt suggestions but they are incredible. We don't deserve the credit here! joelhooks 的帖子说，T3 Code 里的一条下一步提示建议让他笑了出来。

**为什么值得看**：昨天 T3 Code 的讨论集中在 Codex 用量和 0.1.16；今天的新内容是长线程的性能优化，以及 T3 Code 被推进 xQc 直播的聊天区。Theo 对后者的回应，把话题引到了非开发者怎样用 AI 做东西。

**原帖与资料**：[Theo：还在终端里直接用 Claude Code](https://x.com/theo/status/2131925198052180355)
[Theo：T3 Code 长线程加载最多快 137 倍](https://x.com/theo/status/2132260064023261506)
[alexmichael：xQc 因聊天区推 T3 Code 而发作](https://x.com/alexmichael/status/2132217026706022505)
[Theo：T3 Code 目前可能不太适合他](https://x.com/theo/status/2132243211842445459)
[Theo：let him cook](https://x.com/theo/status/2132243357233779030)
[Theo：OpenAI 的提示建议做得很好](https://x.com/theo/status/2132250171308478968)

[![T3 Code 性能表格：打开工具调用很多的线程从 12.2 秒降到 89 毫秒，快 137 倍；下方说明在实际数据上时间线计数查询中位数快 55 倍](/images/twitter-hots/2026-12-14/03-t3-code-long-threads.jpg)](https://x.com/theo/status/2132260064023261506)

---

## 4. GPT-6.3 Astra：Pro 100 兑换码赠送，Perplexity 上的用量

Tibo Sottiaux 发帖：If you have FOMO and feel that you are on the wrong subscription, then DM me and will gift you a free month of Pro 100 to try out GPT-6.3 Astra. 他说自己有 500 个兑换码可以送。

后来他发帖：Ended up handing out 600 codes. Here is a small recap of what happened. 配图显示，6 分钟内收到 555 条私信请求，第一分钟就有 150 条；一夜之间收到 3,326 条以上私信；600 个兑换码中有 393 个被兑换，即 65.5%。

Perplexity 的 Arav Srinivas 发帖：GPT 6.3 Astra has crossed 100B tokens (external usage) in a little over 24 hours on Perplexity. Growing super fast in terms of users explicitly picking on model selector. 之后他说：Crossed 200B now. 2.5x the rate of Opus 5.5 in terms of manual model selector picks. OpenAI 的 gdb 引用后一条说：love seeing the enthusiasm for 6.3 Astra!

Tibo 还发帖说，他让 Astra 从一条征集非视觉类成果的帖子里挑出 10 个例子，剪成一段配乐视频发回 X，并要求不要把例子放在游戏或动画上，因为大家已经看了很多，知道它在这方面很好。

**为什么值得看**：昨天的讨论关注采用增长带来的速度压力；今天的新信息是 OpenAI 主动送兑换码让人试用，以及第三方平台上用户主动选择这个模型的情况。兑换码从 500 个加到 600 个，说明请求超过了最初准备的数量。

**原帖与资料**：[Tibo Sottiaux：送 Pro 100 兑换码试用 GPT-6.3 Astra](https://x.com/thsottiaux/status/2131982894872789205)
[Tibo Sottiaux：最终送出 600 个兑换码](https://x.com/thsottiaux/status/2132238759802675613)
[Arav Srinivas：Perplexity 上超过 100B token](https://x.com/AravSrinivas/status/2131988660384076176)
[Arav Srinivas：超过 200B token](https://x.com/AravSrinivas/status/2132239372766646735)
[gdb：love seeing the enthusiasm for 6.3 Astra](https://x.com/gdb/status/2132251851122942268)
[Tibo Sottiaux：让 Astra 挑选 10 个例子做视频](https://x.com/thsottiaux/status/2131944016975696273)

[![Tibo Sottiaux 的 Pro 100 giveaway 回顾图：6 分钟内 555 条私信请求，第一分钟 150 条，底部写着 3,326+ DMs overnight](/images/twitter-hots/2026-12-14/04-astra-pro100-giveaway.jpg)](https://x.com/thsottiaux/status/2132238759802675613)

---

## 5. 开放权重模型：free speech 口号，和 thdxr 的「转为进攻」

OpenClaw 发帖：Open weight models are free speech，引用的是 joshavant 稍早发出的同一句话。随后 OpenClaw 又发帖：This is a movement. Please rt quote with "Open weight models are free speech"。

thdxr 发帖：open weight models have continually been on the defense。他说 this isn't going to work, anthropic will win this battle eventually，并说 have to put anthropic on the defensive。

**为什么值得看**：昨天 thdxr 谈的是支持开放权重的人不反对闭源模型存在，以及闭源和开放权重之间的差距；今天他换了一个角度，认为开放权重一方一直在防守，需要让对方转为防守。同一时间，OpenClaw 把「开放权重模型是言论自由」做成了一个号召转发的口号。

**原帖与资料**：[OpenClaw：Open weight models are free speech](https://x.com/openclaw/status/2131922735555379638)
[OpenClaw：This is a movement](https://x.com/openclaw/status/2131936434370269620)
[thdxr：开放权重模型一直在防守](https://x.com/thdxr/status/2131933173546152335)

[![根据 thdxr 和 OpenClaw 帖子整理的卡片：开放权重模型一直在防守，必须让 Anthropic 转为防守；OpenClaw 转发 Open weight models are free speech](/images/twitter-hots/2026-12-14/05-open-weight-free-speech.jpg)](https://x.com/thdxr/status/2131933173546152335)

---

## 6. Theo：SSH 不适合 TUI，各家的远程控制也不行

Theo 引用 Grok 关于 SSH 不适合 60 fps 全缓冲终端应用的回答，发帖：I don't think people understand just how terrible SSH is for TUIs. 他说：I blame every lab for shipping absolute garbage for "remote control". ChatGPT and Claude's remote features are worse than SSH. SSH is still bad.

之后他引用自己这条帖子说：I asked 6.3 Astra to make a video to visualize this. 视频画面里写着 This spinner runs over SSH，下面是 Claude Code 通过 SSH 运行时的界面。

再后来他又引用这条帖子说：This accidentally became an IQ test and a lot of developers failed it。

**为什么值得看**：编码 agent 越来越多地跑在远程机器上，远程终端的体验直接影响使用。Theo 的批评同时指向 SSH 本身和各家实验室提供的远程控制功能，并且他把这个问题交给模型做成了视频来说明。

**原帖与资料**：[Theo：SSH 不适合 TUI](https://x.com/theo/status/2132012698011615618)
[Theo：让 6.3 Astra 做视频来说明](https://x.com/theo/status/2132023871201243189)
[Theo：意外变成了一场 IQ test](https://x.com/theo/status/2132227284417601853)

[![根据 Theo 帖子整理的卡片：SSH 对 TUI 来说非常糟糕，各家实验室的远程控制功能也很差，ChatGPT 和 Claude 的远程功能比 SSH 还差](/images/twitter-hots/2026-12-14/06-ssh-tui-remote-control.jpg)](https://x.com/theo/status/2132012698011615618)

---

## 7. mitsuhiko：A Language For Nobody，agent 为 agent 造语言

mitsuhiko 发帖：Some weekend thoughts on Rust for agents, agentic Rust forks and new agent specific languages. 链接指向他当天的文章 A Language For Nobody，副标题是 Agents now grow their own languages。

文章说，今年早些时候他写过关于 agent 语言的文章，十个月后出现了大量为 agent 设计语言的尝试；但变化太快，他认为现在已经到了 agent 为 agent 构建语言的阶段。文章说，最近几个月明显转向了 Rust，因为类型系统和借用检查器能在运行前带来更多验证；但 Rust 编译慢、占用磁盘大，正在成为高并发 agent 工作流的主要痛点，于是出现了一批 Rust 编译器的 fork。

文章还提到 Anomaly 的 Kit Langton 在 11 月发布的 Blood，它想在 Anomaly 的用途上替代 Rust，带类型化的 effect，据说把代码存在 sqlite 里，没有 unsafe。文章认为，Astra 6.3 是非常好的模型，但它生成的代码看起来令人反感，因为它不是为人类读者写的，而是为 token 效率和 agent 写的。文章最后谈到编程语言社区：当语言由机器写成，人类是否还会投入同样的关心，语言社区是否会变成只有一个人的社区。

thdxr 在当天稍早发帖展示一段代码，说它由单个 thermite 二进制部署，不依赖 nodejs 或任何 js 运行时，并说 btw it's all written in blood。

**为什么值得看**：这篇文字把 agent 写代码的影响延伸到编程语言本身：先是为 agent 优化编译器，再到 agent 为 agent 造语言。它也提出了一个人和社区层面的问题：为机器写的语言，还能不能形成人的社区。

**原帖与资料**：[mitsuhiko：关于 Rust for agents 的周末想法](https://x.com/mitsuhiko/status/2132153883937968563)
[文章：A Language For Nobody](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/)
[thdxr：it's all written in blood](https://x.com/thdxr/status/2131930003906740528)

[![文章 A Language For Nobody 的封面图，副标题 Agents now grow their own languages，作者 Armin Ronacher，日期 December 13, 2026](/images/twitter-hots/2026-12-14/07-language-for-nobody.jpg)](https://x.com/mitsuhiko/status/2132153883937968563)

---

## 8. thermite：thdxr 的 INFERNO CLUSTER，以及从 OpenCode 分出来的 psychoscript

thdxr 发帖：i'm setting up my dream infra i always wanted。他说这是分布在世界各地的裸金属服务器，每台服务器都运行所有东西，以尽量减少网络跳数，并说 this is why i started making thermite...for the INFERNO CLUSTER。视频画面里有一台标着 bare metal · debian 13 的服务器 ash-001，底部写着 One binary, Blood or Rust, under systemd。

后来他补充，一个大问题是他们暂时还不想自己管数据库，而好的数据库服务商都托管在大云上，所以不用 AWS 可能带来延迟问题；不过他发现有些服务商离 us-east-1 很近，到其中的数据库只有 1-2ms 延迟。

thdxr 还发帖说：initially when we decided to spin out psychoscript from opencode we thought it was just a fun thing to do，但他说它为他们解锁了很多新东西，js 是很适合嵌入的语言，只是以前太难嵌入。

thermite 的 GitHub 仓库描述是 Infrastructure as code for agents：用 JavaScript 或 TypeScript 描述基础设施，改动之前会先显示将要发生什么变化，部署中断后能从中断处继续。仓库创建于 2026 年 12 月 13 日（北京时间上午），略早于本期收录的讨论。

**为什么值得看**：thdxr 把 thermite 和他正在搭建的基础设施放在一起讲，说明这个面向 agent 的基础设施即代码工具是为他自己的需求做的。psychoscript 从 OpenCode 分出来之后的作用，也是同一天他谈到的内容。

**原帖与资料**：[thdxr：thermite 和 INFERNO CLUSTER](https://x.com/thdxr/status/2132243345980399971)
[thdxr：数据库和延迟](https://x.com/thdxr/status/2132271206753767576)
[thdxr：psychoscript 从 OpenCode 分出来](https://x.com/thdxr/status/2132273623981285536)
[thdxr：代码由 thermite 部署，用 Blood 写成](https://x.com/thdxr/status/2131930003906740528)
[GitHub：anomalyco/thermite](https://github.com/anomalyco/thermite)

[![thermite 视频画面：标着 bare metal 和 debian 13 的服务器 ash-001，中间是 inference 服务，底部写着 One binary, Blood or Rust, under systemd](/images/twitter-hots/2026-12-14/08-thermite-inferno-cluster.jpg)](https://x.com/thdxr/status/2132243345980399971)

---

## 9. 不会写代码的人做出东西，和「专家」与技能的争论

Guillermo Rauch 发帖：We're already seeing people who have never touched code build mind-blowing things, and we will see many more of them over time. This will make some "experts" extremely mad. 他说，很多直言不讳的人从来没有真正理解过；Steve Jobs 做 iPhone 是从最终用户体验出发，再倒推到工程。他把现在称为软件工程真正诞生的时代，并说如果对过去 50 年发生的事一无所知，不必胆怯或觉得低人一等，专注于交付。

badlogic 引用 zeeg 的帖子发帖：if your vision of the future is that everyone just presses a magic button without skill, thought, emotion, or talent, to create mediocre remixes of what came before, then we can't be friends. 他说自己想象不出更无聊、更灰暗的未来。zeeg 的帖子说，用 slop demo 来贬低别人的能力已经变得流行，而「Coding is solved」并不成立，即使人们不再亲手敲语法，软件开发大体上仍然和以前一样复杂。

badlogic 还发帖说，他让 opus 5.5 和 astra 6.3 分别为一个不大的问题给出方案设计，再让它们互相评审对方的设计；Astra 放弃了自己的设计，说 Opus 的设计在性能、简洁和正确性上都明显更好。

poteto 发帖：build things that only you can build。

**为什么值得看**：一边认为不会写代码的人正在做出令人惊叹的东西，另一边反对把未来想象成所有人按一个按钮、做出平庸的翻版。两边争的不是模型能不能生成代码，而是技能、品味和人的投入在其中还有多少位置。

**原帖与资料**：[rauchg：从未接触过代码的人在做出惊人的东西](https://x.com/rauchg/status/2132198167341109454)
[badlogic：不想要只有按钮的未来](https://x.com/badlogicgames/status/2132242480989110604)
[zeeg：用 slop demo 贬低别人的能力](https://x.com/zeeg/status/2132238439940829300)
[badlogic：Opus 5.5 和 Astra 6.3 互相评审设计](https://x.com/badlogicgames/status/2131932931363074473)
[poteto：build things that only you can build](https://x.com/poteto/status/2132239697800048735)

[![根据 rauchg 和 badlogic 帖子整理的卡片：从未接触过代码的人在做出惊人的东西，这会让一些专家非常生气；如果未来是所有人按一个按钮，那我们做不了朋友](/images/twitter-hots/2026-12-14/09-experts-and-craft.jpg)](https://x.com/rauchg/status/2132198167341109454)

---

## 10. a16z：token 单价下降，token 花费反而增至三倍

a16z 发帖：Token prices got way cheaper, but we're using so many more of them that token spend still tripled。帖子列出，自 4 月以来，使用的 token 增加到约 10 倍，token 花费增加到约 3 倍，每个 token 的价格下降约 70%。同时，为这些 token 提供服务的大多数 GPU 租金变贵了：H200 约 2.2 倍，B200 约 2.1 倍，H100 上涨 68%，RTX PRO 6000 上涨 47%，A100 下降 16%。a16z 说这是杰文斯悖论在起作用，更便宜的 token 带来了更多需求。

配图标题是 Token Spend & GPU Prices Continue To Rise，以 2026 年 4 月 10 日为 100%，数据来源标注为 Ornn Data 和 OpenRouter（截至 2026 年 12 月 8 日）。这条帖子引用了 a16z 前一天的帖子，那条帖子说 agent 从每个 token 付得比人类多，变成付不到人类的三分之一。

**为什么值得看**：agent 的使用量在增加，单价下降并不意味着总花费下降。这组数据把 token 用量、花费和 GPU 租金放在一起，说明便宜的 token 正在被更多的使用抵消。

**原帖与资料**：[a16z：token 价格下降，花费增至三倍](https://x.com/a16z/status/2132135972896936425)

[![a16z 图表 Token Spend & GPU Prices Continue To Rise：以 4 月 10 日为 100%，token 用量到 1,040%，token 花费到 303%，每个 token 价格降到 29%](/images/twitter-hots/2026-12-14/10-a16z-token-spend.jpg)](https://x.com/a16z/status/2132135972896936425)
