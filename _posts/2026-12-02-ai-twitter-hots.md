---
layout: post
title: "AI Twitter 热点 · 2026-12-02"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Amazon Ergo, AWS, Bedrock, GPT-6.2 Cyber, OpenAI, Codex, Grok Bot, Gemini 4 Neon, Antigravity, T3 Code, NVIDIA, OpenClaw
lang: zh
translation_key: ai-twitter-hots-2026-12-02
issue: 79
item_count: 8
headline: "亚马逊开源 Ergo，Grok Bot 可在事件发生时开工，OpenAI 推出 GPT-6.2 Cyber"
highlights:
  - label: "Amazon Ergo"
    text: "贝索斯宣布亚马逊推出开源权重模型 Ergo：1.1 万亿参数的混合专家模型，每个 token 激活 550 亿参数，面向软件工程和 agent。官方称在 Bedrock 上输出约 400 tok/s，Turbo 预览可达 2,200 tok/s。"
  - label: "Grok Bot"
    text: "官方账号说，Grok Bot 现在会在事件发生时立刻开始工作，而不再按计划轮询应用。Grok Build 的 CEO Michael Truell 补充：它现在可以像人一样监听推送通知。"
  - label: "GPT-6.2 Cyber"
    text: "OpenAI 推出面向网络安全的 GPT-6.2 Cyber，并向符合条件的关键行业客户提供最高 2500 万美元 AWS 积分。符合条件的客户将通过 API、Codex 和 Bedrock 获得早期访问。"
products: [Amazon Ergo, AWS, Amazon Bedrock, Trainium, GPT-6.2 Cyber, GPT-6 Astra, OpenAI, Codex, Grok Bot, Gemini 4 Neon, Antigravity, T3 Code, NVIDIA, OpenClaw, Spawn]
stats:
  - value: "2,200 tok/s"
    caption: "贝索斯和 AWS 给出的 Ergo 在 Trainium3 与 SRAM 解码芯片上的 Turbo 输出速度；Bedrock 常规标称是 400 tok/s"
  - value: "74.2%"
    caption: "官方给出的 Ergo 在 DeepSWE 上的 pass@1，在美国开源权重模型中排第一，总榜上低于 Kimi K3.1 Pro 的 77.9%"
  - value: "2500 万美元"
    caption: "OpenAI 为符合条件的关键行业 AWS 客户提供的网络安全用途积分上限；每位符合条件的客户为 5 万美元，有效期至 2027 年 3 月 31 日"
stat:
  value: "2,200 tok/s"
  caption: "贝索斯和 AWS 给出的 Ergo 在 Trainium3 与 SRAM 解码芯片上的 Turbo 输出速度；Bedrock 常规标称是 400 tok/s"
---

周三的时间线几乎被一件开源发布占满。杰夫·贝索斯亲自发帖，宣布亚马逊推出开源权重模型 Ergo：1.1 万亿参数的混合专家模型，每个 token 激活 550 亿参数。官方把它定位为面向软件工程和 agent 工作流，可以微调、修改并用于商业产品，既能在自有硬件上跑，也能走 Amazon Bedrock。同一天，Grok Bot 官方账号说，它现在可以在事件发生时立刻开工，而不再按计划去轮询应用；OpenAI 则推出面向网络安全的 GPT-6.2 Cyber，并为符合条件的客户准备了 AWS 积分。

## 今日推荐

- **Amazon Ergo**：贝索斯宣布亚马逊开源 1.1T MoE 模型，面向编程和 agent；官方称 Bedrock 上约 400 tok/s，Turbo 预览可达 2,200 tok/s。
- **Grok Bot**：官方说现在会在事件发生时立刻开始工作，而不再按计划轮询应用。
- **GPT-6.2 Cyber**：OpenAI 推出面向网络安全的新模型，并向符合条件的关键行业客户提供最高 2500 万美元 AWS 积分。

## 1. 亚马逊开源模型 Ergo

杰夫·贝索斯发了一组四条帖子，宣布 Ergo 是亚马逊的新开源模型：1.1 万亿参数的混合专家（MoE）模型，每个 token 激活 550 亿参数。他写到，你可以微调它、修改它，并把它用进自己的商业产品；既可以在自有硬件上运行，也可以走 Bedrock。

第二条补充了性能口径：作为美国的开源权重模型，它在官方给出的评测里，对所有开源模型能排到第 1 或第 2。在 Trainium3 以及新的基于 SRAM 的解码芯片 Trainium3SR 上，Ergo 的输出速度可以达到每秒 2,200 个 token。第三条把话题转到芯片：Trainium4 的规划是，算力达到 Trainium3 的 10 倍、内存带宽 5 倍、内存容量 2 倍。第四条指向官方介绍页。

亚马逊官方文章写于 2026 年 12 月 1 日，把 Ergo 定位为面向软件工程和 agent 工作流、速度快、成本低的前沿开源权重模型。AWS 产品页给出的标称速度是：在 Amazon Bedrock 上每秒 400 个输出 token；Turbo 模式处于 limited preview，为每秒 2,200 个。定价是每百万 token 1 美元输入、3 美元输出、0.03 美元缓存输入。产品页还写明上下文窗口为 100 万 token。

评测必须用官方数字。官方在 DeepSWE 上给出 Ergo 的 pass@1 为 74.2%，在他们列出的模型里排第 2，仅次于 Kimi K3.1 Pro 的 77.9%，高于 Claude Opus 5.5 的 71.3% 和 GPT-6 Astra 的 71.2%；亚马逊称这是美国开源权重模型里的第 1。AutomationBench-AA 上，Ergo 为 70.0%，同样排在 Kimi K3.1 Pro（73.3%）之后。Terminal-Bench Science 0.1 上差距更明显：GPT-6 Astra 67.9%，Opus 5.5 61.2%，Kimi K3.1 Pro 35.7%，Ergo 为 21.3%。内部 FMR-Bench 的 AI SWE 上，Ergo 以 65.4% 排在开源权重模型第一，但仍低于当前闭源的 Opus 5.5（85.3%）和 GPT-6 Astra（80.8%）。这些都是官方自行测试、或他们注明来自独立公开榜的数字，不是我们的复现。

AWS 官方账号也发了介绍视频，称 Ergo 是面向编程和 agent 的前沿开源权重模型。Theo 引用贝索斯的帖子问：有没有人已经上手，感觉怎么样。

**为什么值得看**：这是美国云厂商把自己的大模型以开源权重形式放出来，并且明确对准编程和 agent。速度和价格是最显眼的卖点，但官方自己的表格也显示，它在部分长程科学编程评测上仍明显落后于当前闭源模型。要不要用，得看你更在意吞吐和可自托管，还是长任务上的上限。

**原帖与资料**：[Jeff Bezos：宣布 Ergo（1/4）](https://x.com/JeffBezos/status/2127828099622695164) · [Jeff Bezos：评测名次与 2,200 tok/s（2/4）](https://x.com/JeffBezos/status/2127828101250134067) · [Jeff Bezos：Trainium4 规划（3/4）](https://x.com/JeffBezos/status/2127828102856470601) · [Jeff Bezos：指向官方介绍（4/4）](https://x.com/JeffBezos/status/2127828104798457888) · [AWS：面向编程和 agent 的开源权重模型](https://x.com/awscloud/status/2127853202699661765) · [Theo：有没有人已经在用](https://x.com/theo/status/2127866133227450755) · [官方介绍：Introducing Amazon Ergo](https://www.aboutamazon.com/amazon-ergo) · [AWS 产品页：Amazon Ergo](https://aws.amazon.com/products/ergo/)

[![亚马逊官方介绍图：开源权重模型 Amazon Ergo](/images/twitter-hots/2026-12-02/01-ergo.jpg)](https://x.com/JeffBezos/status/2127828099622695164)

---

## 2. OpenAI 推出 GPT-6.2 Cyber，并扩大与 AWS 的合作

OpenAI 官方发帖说，GPT-6.2 Cyber 是他们的新模型，具备「前所未有的网络安全能力」，并且更节省 token。为了让安全团队用起来，他们将为关键服务行业的网络安全用途提供最高 2500 万美元的 AWS 积分，这是与 AWS 扩大合作的一部分；双方团队还会通过联合的 forward-deployed engineering 直接服务客户。符合条件的客户将通过 OpenAI API、Codex 和 Amazon Bedrock 获得 GPT-6.2 Cyber 的早期访问。帖子还写到，Bedrock 上符合条件的 AWS 客户今天已经可以使用 GPT-6 Cyber（经由 Daybreak Red）以及 GPT-6 Sol、GPT-6 Luna（经由 Daybreak Blue）。

同一天的官方博客把时间表写得更清楚：GPT-6.2 Cyber 即将登上 Bedrock；目前 Daybreak 里先开放的是 GPT-6 Cyber 与 Sol、Luna。积分方面，博客写明这笔最高 2500 万美元的积分由 OpenAI 出资，面向符合条件、处于 essential services 行业的 AWS 客户，每位符合条件的客户可获得 5 万美元、用于 Bedrock 上符合条件的 Daybreak 模型，有效期至 2027 年 3 月 31 日。博客还提到，OpenAI 模型在 Bedrock 上线不到 6 个月，增长快于其他提供商；Amazon Bedrock Managed Agents for OpenAI 已进入公开预览。

同一天，英国 AISI（AI Security Institute）说，GPT-6 Astra 和 GPT-6.2 Astra 已经解出了他们迄今最难的网络靶场 Zero Energy。OpenAI 的 Greg Brockman 转发了这条。

**为什么值得看**：这不是一次普通的编程模型发版，而是把网络安全能力、云上分发和积分绑在一起，卖给关键行业。对已经在用 Codex，或在 Bedrock 上使用 OpenAI 的人，值得确认自己是否属于早期访问范围，以及积分申请的行业和额度限制。Astra 解出 Zero Energy，则是同一方向上的外部评测信号。

**原帖与资料**：[OpenAI：推出 GPT-6.2 Cyber 并提供 AWS 积分](https://x.com/OpenAI/status/2127923202923860274) · [Greg Brockman：扩大与 AWS 的合作](https://x.com/gdb/status/2127922680372633952) · [AISI：GPT-6 Astra 与 GPT-6.2 Astra 解出 Zero Energy](https://x.com/AISecurityInst/status/2127795033344819297) · [Greg Brockman：Astra 用于高难度网络任务](https://x.com/gdb/status/2127818103748968594) · [官方博客：OpenAI 与 AWS 在 re:Invent 扩大合作](https://openai.com/index/openai-aws-reinvent-2026)

[![OpenAI 官方配图：在 re:Invent 扩大与 AWS 的合作](/images/twitter-hots/2026-12-02/02-openai-cyber.jpg)](https://x.com/OpenAI/status/2127923202923860274)

---

## 3. Grok Bot：事件一发生就开始干活

Grok Bot 官方账号发帖说：Grok Bot 现在会在事件发生时立刻行动。潜在客户回复了、发票到账了、同事在 Slack 里找你，Bot 会马上开始工作，而不是按计划去轮询这些应用。帖子配了一支演示短片。

Grok Build 的 CEO Michael Truell 引用了这条官方帖，并写到：Grok Bot 现在可以像人一样监听推送通知。

官方更新日志在 12 月 1 日发布了 Grok Bot 1.6.0，主题是更稳的 routines 和语音通话，并包含 1.5.0 的改动。事件驱动——事件一到就开工，而不是按点轮询——是官方今天在产品账号上单独强调的能力。1.6.0 条目本身列的是 routine 在读不到邮件时的处理、通话和设置等方面的修正，不宜把「监听推送」直接写成 1.6.0 的新功能标题。

**为什么值得看**：Grok Bot 的自动化如果还只靠定时检查，响应就会慢一拍。官方把它改成事件到来就开工，这和「能不能当同事用」直接相关。要注意的是，具体能监听哪些应用、需要哪些授权，仍以产品里实际开放的触发器为准。

**原帖与资料**：[Grok Bot：事件发生时立刻开始工作](https://x.com/bot/status/2127825509849743636) · [Michael Truell：可以像人一样监听推送通知](https://x.com/mntruell/status/2127871789552501168) · [更新日志：Grok Bot](https://grok.com/product/bot/changelog)

[![Grok Bot 官方演示：在事件发生时立刻开始工作](/images/twitter-hots/2026-12-02/03-grok-bot.jpg)](https://x.com/bot/status/2127825509849743636)

---

## 4. Tobi 公开了 Neon 和 autoresearch 写出的推理服务

Shopify CEO Tobi Lütke 发帖说，代码已经全部公开，仓库是 [tobi/dgx-station-autoresearch](https://github.com/tobi/dgx-station-autoresearch)。他写到，这些代码是由 Neon 和 autoresearch 从零写出来的，大约花了 500 美元的 token。按他的说法，它比专家调优过的 vLLM 快大约 50% 或更多，启动快 50 倍，输出约每秒 500 个 token。

这个仓库的创建时间是 2026 年 12 月 1 日 22:26 UTC，和他发帖分享链接几乎是同一时刻，可以确认是今天才公开的。仓库说明写的是：面向 NVIDIA DGX Station GB300、用 Rust 和 SM103 CUDA 写成的、经由 autoresearch 得到的 LLM 推理引擎。公开之后，仓库里仍在继续提交整理 lint 和文档的改动。

需要分开的是：他在 11 月 30 日已经先报过一版成绩——用 Neon 和 autoresearch 做了一个纯 Rust 推理服务，把 DeepSeek 4.1-flash 从 NVIDIA 优化的 vLLM 上的 90 TPS 做到 425 TPS。昨天的日报没有收入这条。今天新的事实是仓库公开，以及「比专家调优的 vLLM 快 50% 以上、启动快 50 倍、约 500 tok/s、花费约 500 美元 token」这些由他补充的数字。这些都是作者自述，不是第三方评测。

**为什么值得看**：这是一个把「用前沿模型写系统软件」摊开到可检查仓库的例子：模型是 Gemini 4 Neon，方法是 autoresearch，产物是给自己 DGX Station 用的推理服务。数字很漂亮，但目前只能当作作者在自己硬件上的结果；想验证，可以直接看今天公开的代码。

**原帖与资料**：[Tobi Lütke：公开仓库与补充数字](https://x.com/tobi/status/2127894467030253948) · [Tobi Lütke：11 月 30 日的成绩（DeepSeek 4.1-flash 425 TPS）](https://x.com/tobi/status/2127474727698448777) · [GitHub：tobi/dgx-station-autoresearch](https://github.com/tobi/dgx-station-autoresearch)

[![Tobi Lütke 分享用 Neon 和 autoresearch 写成的推理服务，并给出仓库地址](/images/twitter-hots/2026-12-02/04-tobi.jpg)](https://x.com/tobi/status/2127894467030253948)

---

## 5. Antigravity：条款更新，以及一周年 Mission Report

围绕 Google Antigravity 的账户封禁，讨论还在继续。11 月 28 日就有开发者公开说自己的 Google 账号被封，那不是今天才发生的事。11 月 30 日晚（太平洋时间），9to5Google 等报道称，Google 更新了 Antigravity 的服务条款：把可接受的使用方式写得更清楚，并调整与 Google 账号封禁相关的表述——违规后果应限制在 Antigravity 的访问，而不是整个 Google 账号。Theo 在 12 月 1 日发了一支视频，专门谈 Antigravity 相关的 Google 账号封禁，以及这件事对 T3 Code 的影响。

同一天，Antigravity 官方发布了 Mission Report 第 10 集，为产品一周年做回顾，并称这是「迄今最大的一次发版冲刺」。帖子线程里还链到了界面重设计、用 Gemini 4 Hydrogen 做代码维护、用 Hydrogen 和 Carbon 做缺陷分诊等已有内容。这些大多是回顾，不宜当作全部都是今天新上线的功能。

**为什么值得看**：对还在用 Antigravity，或通过 T3 Code 等途径接入的人，条款怎么改、封禁会不会牵连 Gmail 和整个 Google 账号，比周年宣传片更紧急。报道中的条款更新，是在回应最近的恐慌；具体以现行条款和自己的使用方式为准。

**原帖与资料**：[Theo：谈 Antigravity 相关的 Google 账号封禁及其对 T3 Code 的影响](https://x.com/theo/status/2127889004981096866) · [Antigravity：Mission Report 第 10 集](https://x.com/antigravity/status/2127893291878293581) · [9to5Google：Google 更新 Antigravity 条款以避免账号封禁](https://9to5google.com/2026/11/30/google-antigravity-terms-account-bans/)

[![Theo 的视频封面：讨论 Antigravity 相关的 Google 账号封禁，以及它对 T3 Code 的影响](/images/twitter-hots/2026-12-02/05-antigravity.jpg)](https://x.com/theo/status/2127889004981096866)

---

## 6. Codex 的 SVG & 3D Design 插件

OpenAI 开发者账号 OpenAIDevs 发了一支演示：Craig Dennis 演示如何用 Codex 里的 SVG & 3D Design 插件，制作可编辑的插图、交互式图形和 3D 模型。标题问的是：从没做过 SVG，也没打开过 Blender，行不行？这条帖子的收藏数很高，说明不少开发者把它当成可以马上试的功能，而不是又一份概念演示。

官方账号同一天还发了另一支视频：City Farmers 团队介绍他们如何用 Codex 帮助训练抓取积木的机器人，并设计更精细的夹爪；控制机械臂的模型跑在 Raspberry Pi 上，Codex 参与了训练数据的标注、清理和模型训练。

**为什么值得看**：Codex 今天被放在前台的不是新模型分数，而是一个能直接出可编辑图形和 3D 资产的插件，以及它被用到机器人数据管线里的例子。对已经在用 Codex 的人，这是可以打开插件列表核对的能力，而不是远景路线图。

**原帖与资料**：[OpenAIDevs：Codex 的 SVG & 3D Design 插件](https://x.com/OpenAIDevs/status/2127908766104621540) · [OpenAIDevs：用 Codex 帮助训练抓取机器人](https://x.com/OpenAIDevs/status/2127920075009302701)

[![OpenAIDevs 演示：用 Codex 的 SVG & 3D Design 插件制作可编辑图形和 3D 模型](/images/twitter-hots/2026-12-02/06-codex-svg.jpg)](https://x.com/OpenAIDevs/status/2127908766104621540)

---

## 7. NVIDIA 推出经过验证的 agent skills，OpenClaw 表示已经上线

NVIDIA 官方新闻室在华盛顿 GTC 期间宣布：一组「NVIDIA-verified」的 agent skills 会教 agent 使用 CUDA-X 等专用工具，官方的说法是，这能让任务准确率提高 60%。新闻稿还提到新的 Vera RTX PRO Server，以及面向 agent 运行安全的 OpenShell 等，并列出了 CrowdStrike、Databricks、Palantir、Perplexity 等采用方。

Agent 产品 OpenClaw 引用了这篇新闻，并说 NVIDIA 验证过的 CUDA-X skills 已经在 OpenClaw 上线；它把「准确率提高 60%」这一表述一并转述。这是官方新闻稿里的口径，不是我们的独立评测。

**为什么值得看**：编码 agent 要调用 CUDA 这类专用库时，以前多半靠自己写技能或提示词。NVIDIA 现在用「官方验证过的 skills」去卡准确率，并把它放进像 OpenClaw 这样的 agent 运行时。数字来自官方，落地时仍要看这些 skills 在自己任务上的实际表现。

**原帖与资料**：[NVIDIA Newsroom：让 agent 更快、更安全](https://x.com/nvidianewsroom/status/2127710345762337195) · [OpenClaw：NVIDIA 验证过的 CUDA-X skills 已上线](https://x.com/openclaw/status/2127875048057028968) · [新闻稿：NVIDIA and U.S. technology leaders make agents faster and safer](https://nvidianews.nvidia.com/news/nvidia-and-us-technology-leaders-make-agents-faster-and-safer)

[![NVIDIA 新闻稿配图：验证过的 agent skills 与相关基础设施](/images/twitter-hots/2026-12-02/07-nvidia.jpg)](https://x.com/nvidianewsroom/status/2127710345762337195)

---

## 8. Spawn：10 人团队、不做人工 code review

a16z 发了一段采访，引用 Spawn 的 Jacob Sansbury 的话说：他们 10 人团队在做一套复杂程度堪比操作系统的游戏引擎，而且没有人工 code review。他的原话还包括：这套东西在玩家浏览器里运行的是不受信任的代码；作为团队，他们的发版量大约是 Anthropic 的三分之一，而他们只有 10 个人。

这不是一次产品发版，而是一个已经把「人工审查」从流程里拿掉的团队在公开自己的做法。对正在给编码 agent 让权的团队，它提供的是一个可对照的极端样本，而不是一份可以照搬的操作手册。

**为什么值得看**：当模型能写并提交大量代码时，「还要不要人做 code review」会变成流程问题。Spawn 给出的答案很激进，也把风险说在了明处——他们面对的是浏览器里的不信任代码。这更适合当作讨论样本，而不是直接复制的发布策略。

**原帖与资料**：[a16z：Jacob Sansbury 谈 Spawn 的 10 人团队与发版方式](https://x.com/a16z/status/2127870497828512199)

[![a16z 采访画面：Spawn 的 Jacob Sansbury 谈 10 人团队不做人工 code review](/images/twitter-hots/2026-12-02/08-spawn.jpg)](https://x.com/a16z/status/2127870497828512199)
