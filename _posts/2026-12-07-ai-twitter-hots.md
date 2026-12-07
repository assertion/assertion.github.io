---
layout: post
title: "AI Twitter 热点 · 2026-12-07"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, DHH, Gemini Ultra, Gemini Neon, Antigravity, Hugging Face, Nvidia, MiniMax, MFlashKV, Cognition, Devin, software factory, Linear, Vercel Board, fx, AI Systems Engineering
lang: zh
translation_key: ai-twitter-hots-2026-12-07
issue: 84
item_count: 8
headline: "DHH 称 Gemini Ultra 值一百万，Nvidia 收购 Hugging Face，MiniMax 开源 MFlashKV"
highlights:
  - label: "Gemini Ultra 与 Neon"
    text: "DHH 说，每月 200 美元的 Gemini Ultra 订阅，他粗估至少值一百万美元；直到不久前，一百万还够付四五名程序员一年的薪水，而 Neon 现在一个月做完的事已经超过这个量。他自己至今没把额度用满，接近上限时就会遇到一轮重置。同一天，Antigravity 负责人 Varun Mohan 宣布，设置里可以打开上下文窗口和配额的可视化。"
  - label: "Hugging Face 与 Nvidia"
    text: "CBS《Face the Nation》12 月 6 日采访了 Hugging Face CEO Clem Delangue。主持人开场即说，这家公司正在被 Nvidia 收购，并在节目中给出 130 亿美元的交易金额。Delangue 表示仍然信任 Nvidia，认为围绕调查的舆论更像一场没有充分基于事实的舆论战，希望回到建设本身。"
  - label: "MFlashKV"
    text: "MiniMax 的 Ryan Lee 宣布开源 MFlashKV，这是一个把 KV cache 放到 NVMe SSD 上的 I/O 引擎。他给出的每 GB 成本估计是：HBM 220 美元，DRAM 10 到 34 美元，SSD 1.25 美元。在公司自己的 768 路 MiniMax-M4 回放里，SSD 方案的每输出 token 中位时延是 14.2 毫秒，与全 HBM 持平。这些是厂商估计和回放，不是独立基准。"
products: [Gemini, Gemini Ultra, Neon, Antigravity, Hugging Face, Nvidia, MiniMax, MFlashKV, Cognition, Devin, Linear, Vercel Board, fx, Latent Space]
stats:
  - value: "100 万美元"
    caption: "DHH 对每月 200 美元 Gemini Ultra 订阅的粗估价值；他说 Neon 一个月做完的事，已经超过过去四五名程序员一年的产出"
  - value: "130 亿美元"
    caption: "CBS 主持人在《Face the Nation》中提到的 Nvidia 收购 Hugging Face 交易金额；节目称收购仍在进行中"
  - value: "1.25 美元"
    caption: "MiniMax 给出的 SSD 每 GB 成本估计，对照同帖中 HBM 的 220 美元"
stat:
  value: "100 万美元"
  caption: "DHH 对每月 200 美元 Gemini Ultra 订阅的粗估价值；他说 Neon 一个月做完的事，已经超过过去四五名程序员一年的产出"
---

周一的时间线被 DHH 的一句估价带起来。他说，每月 200 美元的 Gemini Ultra 订阅，粗估至少值一百万美元；Neon 现在一个月做完的事，已经超过过去四五名程序员一年的产出。同一条产品线上，Antigravity 补上了上下文和配额的可视化。另一头，Hugging Face CEO Clem Delangue 出现在 CBS《Face the Nation》，主持人明确说 Nvidia 正在以 130 亿美元收购这家公司。开源这边，MiniMax 公布了把 KV cache 放到 SSD 上的 MFlashKV。

## 今日推荐

## 1. DHH：200 美元的 Gemini Ultra 值一百万，Neon 在平板上把 Omarchy 跑了起来

DHH 在窗口内连续写了他对 Gemini Ultra 和 Neon 的使用感受。他先给出一个很满的估价：每月 200 美元的订阅，自己粗估至少值一百万美元。直到不久前，一百万还能付给四五名程序员一年的薪水；而 Neon「现在一个月做完的事，已经毫无疑问地超过这个量」。稍后他又补充：自己至今一次都没把 Gemini 订阅用满，只要额度稍微接近上限，对方就会做一轮重置。他觉得，200 美元从未走得这么远，像是找到了生产率上的漏洞。DeepMind CEO Demis Hassabis 转发了前面那条估价。

同一线程里还有更具体的落地例子。DHH 说，Neon 正在把 Omarchy 原生跑到小米平板 9 Pro 的新 XRING O3 处理器上，并用摄像头做反馈；工作是前一天开始的，现在已经完全能用。这些都是他的使用体验和估价，不是官方基准，也不等于付费用户规模。

产品侧，Antigravity 负责人 Varun Mohan 当天宣布了一个小功能：可以在设置里打开上下文窗口用量和配额的可视化。他写明，更大的上下文窗口并不等于更好的质量，反而可能只是增加配额消耗，团队希望先把用量摊开给用户看。这和前一天公布的周活跃用户、全员配额重置不是同一件事，只是同一产品线上的后续改进。

**为什么值得看**：DHH 的估价把「200 美元订阅到底值不值」说得很直白，Hassabis 的转发也让这条讨论出了编程圈子。更可操作的是后半段：Neon 在新平板上的实际进度，以及 Antigravity 终于把上下文和配额展示出来。阅读时要分清：一百万是个人粗估，配额重置是他遇到的现象，可视化才是官方新功能。

**原帖与资料**：[DHH：200 美元的 Gemini Ultra 至少值一百万](https://x.com/dhh/status/2129494369015153107)
[DHH：至今没把 Gemini 订阅用满](https://x.com/dhh/status/2129507404060746122)
[DHH：Neon 在小米平板 9 Pro 上跑通 Omarchy](https://x.com/dhh/status/2129496247622901948)
[Varun Mohan：Antigravity 可显示上下文和配额](https://x.com/_mohansolo/status/2129671417801441444)

[![DHH 展示 Neon 在小米平板 9 Pro 上把 Omarchy 跑起来的屏幕画面](/images/twitter-hots/2026-12-07/01-gemini-neon.jpg)](https://x.com/dhh/status/2129496247622901948)

---

## 2. Hugging Face 正在被 Nvidia 收购：Clem Delangue 上《Face the Nation》

12 月 6 日，CBS《Face the Nation》采访了 Hugging Face CEO Clem Delangue。官方账号发的介绍写明，这是「一家正在被 Nvidia 收购的人工智能公司」。主持人本场直接问：考虑到争议，你是否仍然信任 Nvidia 接手你的公司？Delangue 的回答是肯定的。他说，整件事听起来很像一场舆论战和人格抹黑，更像是被标题审判，而不是建立在事实上；他希望回到建设、推进和让 AI 更安全的工作上。

节目录稿里，主持人还给出了交易金额：Nvidia「正在以 130 亿美元收购」Hugging Face。Delangue 在随后的回答里没有反驳这个数字。需要说清的是：这是节目主持人和官方介绍的表述，收购仍被说成「正在进行中」，不是一份新的成交公告。围绕 Nvidia 的调查和 pardons 传闻是同一档节目里的另一条线，不应当成这笔交易已经完成的证据。

访谈前半段也问到了前一天 OpenAI 与 Anthropic 的密码学联合声明。Delangue 说他相当担心，并认为目前公开的信息不够，需要更多透明度；同时他也指出，风险过度集中在两家前沿实验室。联合声明本身是前一天的新闻，这里只作为访谈背景。

**为什么值得看**：这是 Hugging Face 负责人首次在全国电视节目上，直接回答「是否还信任正在收购自己的 Nvidia」。金额和「正在收购中」的定性来自主持人和节目介绍，适合对照 [CBS 实录](https://www.cbsnews.com/news/clement-delangue-hugging-face-ceo-face-the-nation-transcript-12-06-2026/) 阅读，而不是把转述写成已经交割完毕。

**原帖与资料**：[Face the Nation：正在被 Nvidia 收购的 Hugging Face CEO 接受采访](https://x.com/FaceTheNation/status/2129612668415701311)
[Face the Nation：Delangue 谈是否仍信任 Nvidia](https://x.com/FaceTheNation/status/2129622815192105429)
[CBS 访谈实录](https://www.cbsnews.com/news/clement-delangue-hugging-face-ceo-face-the-nation-transcript-12-06-2026/)

[![CBS《Face the Nation》采访 Clem Delangue 的节目画面](/images/twitter-hots/2026-12-07/02-huggingface-nvidia.jpg)](https://x.com/FaceTheNation/status/2129622815192105429)

---

## 3. MiniMax 开源 MFlashKV：把 KV cache 放到 SSD 上

MiniMax 的 Ryan Lee 在窗口内宣布：今天开源 MFlashKV，这是一个面向 KV cache、把数据放在 NVMe SSD 上的高性能 I/O 引擎。他在帖里给出的每 GB 成本估计是：HBM 220 美元，DRAM 10 到 34 美元，SSD 1.25 美元。在公司自己的 768 路 MiniMax-M4 回放中，SSD 方案的每输出 token 中位时延是 14.2 毫秒，与全 HBM 持平。MiniMax 官方账号随后转发了这条说明。代码仓库在 [MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV)，仓库创建时间是 12 月 5 日，开源说明和讨论出现在今天的窗口里。

公开材料把 MFlashKV 写成可让加速器内核直接读写 NVMe 上 4 KiB 块的引擎，并提供 CUDA（SM90+）和昇腾 950 两条路径，许可证是 MIT。这些性能和成本数字都来自 MiniMax 自己的估计和回放，不是独立基准；中位数也不是尾部时延。适合把它看成「长上下文、多会话的 KV 能否从昂贵显存挪到更便宜的 SSD」这条技术线上的一次开源，而不是已经证明 SSD 可以普遍替代 HBM。

**为什么值得看**：这不是又一个模型发布，而是推理存储路径上的一次具体开源。数字很刺激，但口径都是厂商自己的。若你关心长会话和多 agent 并发时的记忆成本，这篇说明和仓库比口号更值得看。

**原帖与资料**：[Ryan Lee：开源 MFlashKV](https://x.com/RyanLeeMiniMax/status/2129608621751505135)
[MiniMax 官方转发](https://x.com/MiniMax_AI/status/2129743082510033140)
[GitHub 仓库 MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV)

[![Ryan Lee 介绍 MFlashKV 的配图：把 KV cache 放到 NVMe SSD，并给出每 GB 成本对比](/images/twitter-hots/2026-12-07/03-mflashkv.jpg)](https://x.com/RyanLeeMiniMax/status/2129608621751505135)

---

## 4. David Senra 再访 Scott Wu：讨论 12 月 3 日宣布的 780 亿美元估值

播客主持人 David Senra 在窗口内发布了与 Cognition CEO、Devin 背后公司负责人 Scott Wu 的第二次长访谈。他写明，这次谈话是在 Cognition 宣布融资后约一小时录的；融资本身发生在 12 月 3 日，官方博客《Cognition at $78B》写的是：融资超过 30 亿美元，投后估值 780 亿美元，由 Founders Fund、General Catalyst、Lightspeed、Khosla Ventures 和 Avenir 领投。今天窗口里出现的是访谈发布和围绕它的讨论，不是估值当天的首发。

同一篇官方博客还给出了业务数字：自 9 月上一轮以来，每日合并的 Devin PR 增加 95%，收入 run-rate 从接近 9 亿美元增至超过 14 亿美元，并上线了 Devin Bots 和 Devin Security 2.0。Senra 在窗口内的后续帖还提到一个团队结构：Cognition 大约有 500 到 600 人，其中 140 多人是前创始人。这些是播客主持人和公司博客的陈述，应对照原文，而不是当成独立审计结果。

**为什么值得看**：如果你关心 Devin 和 Cognition 的规模，这篇访谈把 12 月 3 日那轮融资重新放到了今天的时间线上，并且补上了团队构成和客户案例的口述。关键是把日期分开：780 亿美元和 14 亿美元 run-rate 是 12 月 3 日官方已经公布的数字，今天是访谈把它们讲开。

**原帖与资料**：[David Senra：与 Scott Wu 的第二次对话](https://x.com/davidsenra/status/2129576599511032172)
[Senra：Cognition 约 500 到 600 人，140 多人是前创始人](https://x.com/davidsenra/status/2129629455576686894)
[Cognition 官方博客（2026-12-03）：Cognition at $78B](https://cognition.com/blog/cognition-at-78b)

[![David Senra 与 Cognition CEO Scott Wu 第二次访谈的视频封面](/images/twitter-hots/2026-12-07/04-cognition-senra.jpg)](https://x.com/davidsenra/status/2129576599511032172)

---

## 5. 「软件工厂」争论：共享的团队 agent 基础设施，还是计划体制？

关于「software factory」该不该做的争论，在窗口内继续延伸。Warp 的 Zach Lloyd 明确不同意把工厂理解成取代人做决策的机器。在他看来，工厂与否更像 pets versus cattle，而不是资本主义对社会主义；编码 agent 应被看成团队用来生产和改进软件的核心基础设施，而不是每个人自己的应用。他后来说得更具体：自己说的工厂，只是用代码定义、跑在云端、便于度量和改进的共享团队 agent 基础设施，用来对照每个人各自发明一套本地、不可度量、也难共享的用法。他认为，未来每个团队都会有一套带护栏、汇报和度量的「工程化 agent 系统」，想法和方向仍然来自人；这个名字之所以引发争议，很大程度上是因为「工厂」这个词本身容易让人误会。

Linear CEO Kari Saarinen 则把工厂说成自动化。他认为只应自动化那些你很懂、量大、自己做也不改变结果的事情，例如缺陷修复、文档和资产、清理特性开关、让 agent 做 QA、持续做性能优化。他举的本公司例子是：缺陷工单进入 Linear 分诊，agent 开始调查、通过 MCP 连接并给出修复；并在另一条帖子里写道，Linear 上 90% 的缺陷报告会被自动修复。这是他作为产品负责人的陈述，不是第三方审计。

**为什么值得看**：这场争论的价值不在站队，而在把同一个词拆开。Zach 说的是可共享、可度量的团队基础设施，Kari 说的是高频率、低创造力工作的自动化，并给出了 Linear 自己的 90% 数字。讨论时应对准他们实际定义的对象，而不是「工厂」这个标签。

**原帖与资料**：[Zach Lloyd：工厂与否是 pets vs cattle，不是主义之争](https://x.com/zachlloydtweets/status/2129583599775105146)
[Zach Lloyd：工厂就是共享的团队 agent 基础设施](https://x.com/zachlloydtweets/status/2129586479466689020)
[Kari Saarinen：只为低创造力、高频率的工作建工厂](https://x.com/karrisaarinen/status/2129481373199343979)
[Kari Saarinen：把工厂理解成自动化，并提到 Linear 自动修复 90% 缺陷报告](https://x.com/karrisaarinen/status/2129737435324260549)

[![根据 Zach Lloyd 帖文整理的卡片：软件工厂是跑在云端、带护栏和度量的团队 agent 基础设施](/images/twitter-hots/2026-12-07/05-software-factory.jpg)](https://x.com/zachlloydtweets/status/2129586479466689020)

---

## 6. Guillermo Rauch：本地和远程 agent 是假二分，Vercel Board 要协调「到处都是的 agent」

Vercel CEO Guillermo Rauch 在窗口内写道：把 agent 分成本地或远程是假二分，真正的情况是「到处都是的 agent」。他介绍 Vercel Board 用来协调本地、云端和混合环境里的工作，并且不绑定特定 harness 或模型，也可以自带订阅。他的判断是：永远不会只存在一种 agent、一种模型或一种工厂，应该顺着这波变化走。

这是产品负责人对协调层的定位，不是一份带版本号的发布说明，也没有在帖里给出定价或开放范围。它和当天同一作者提到的 fx 不是同一个产品：Board 说的是如何让不同环境里的 agent 一起干活，fx 是一个具体的编码 agent。

**为什么值得看**：当本地 CLI、云端会话和混合编排同时出现时，「选一个常驻的地方」会变成假问题。Rauch 把 Board 放在协调层，而不是再做一个全能 agent，这个区分本身值得看；至于它现在能接哪些工具、怎么计费，还需要对照产品文档，不能只凭这一条帖。

**原帖与资料**：[Guillermo Rauch：Everywhere agents 与 Vercel Board](https://x.com/rauchg/status/2129681590657888542)

[![根据 Guillermo Rauch 帖文整理的卡片：Vercel Board 协调本地、云端和混合环境中的 agent](/images/twitter-hots/2026-12-07/06-vercel-board.jpg)](https://x.com/rauchg/status/2129681590657888542)

---

## 7. fx 的核心测试过了 2 万：一个用 Zig 写的小型开源编码 agent

Rauch 还在窗口内提到 [fx.sh](https://fx.sh)：这个项目的核心测试已经超过 2 万项，而每个版本大约有 3 万项校验。他的理由是，验证闭环越强，agent 就能越快地合入 PR，产品质量也会跟着提高。官网把 fx 写成用 Zig 写的小型、开源、原生编码 agent，当前版本是实验性的 v0.0.18，二进制约 6.87 MiB，许可证是 Apache-2.0，不绑定特定模型，也适合本地或云端推理。页面明确提示：它仍在频繁改动，需要自担风险。

2 万是作者公布的核心测试数量，不是外部基准分数，也不等于已经适合作为生产环境的默认工具。它更像一次把「小而可嵌入的编码 harness」推到前台的进度更新。

**为什么值得看**：在大而全的 IDE agent 之外，fx 走的是另一条路：很小的原生二进制、可嵌入，并用测试数量来说明自己的验证闭环。数字来自作者，产品仍标成 experimental，适合先看官网和测试口径，而不是直接替换现有工具。

**原帖与资料**：[Guillermo Rauch：fx 核心测试超过 2 万](https://x.com/rauchg/status/2129406860239520128)
[fx 官网](https://fx.sh)

[![Guillermo Rauch 展示 fx 核心测试超过 2 万项的进度图](/images/twitter-hots/2026-12-07/07-fx.jpg)](https://x.com/rauchg/status/2129406860239520128)

---

## 8. swyx：《The Case for AI Systems Engineering》，并把这个主张带到 AI Engineer Sydney

Shawn Wang（swyx）在窗口内发布了新文章《The Case for AI Systems Engineering》，并写明自己正在 AI Engineer Sydney 做主题演讲。文章要反驳的是一类近来常见的口号：「软件已经被解决了」「品味才是瓶颈」「野心才是瓶颈」「试试我的 skill，它能改变一切」，以及「推出 NewModel，我们最强大的模型」。他认为这些听起来很酷，但从根本上不够严肃；AI Engineering 需要像 ML Engineering 那样，真正建立起一套系统方法。现场照片显示会场坐满了人。

这是一篇方法论文章和一场会议演讲，不是某个工具的发版说明。它没有宣布新模型或新基准，而是在问：当模型更新和新 skill 都变成日常噪音时，工程上还该建设什么。

**为什么值得看**：当时间线上充斥着新模型和「一个 skill 改变一切」的介绍时，这篇文章把讨论从口号拉回到系统工程。适合当成对最近几周叙事的一次校正来读，而不是一条产品新闻。

**原帖与资料**：[swyx：The Case for AI Systems Engineering](https://x.com/swyx/status/2129719320594812968)
[Latent Space 原文](https://latent.space/p/aisys/)

[![swyx 在文章配图中列出需要被系统工程取代的常见口号](/images/twitter-hots/2026-12-07/08-swyx-ai-systems.jpg)](https://x.com/swyx/status/2129719320594812968)
