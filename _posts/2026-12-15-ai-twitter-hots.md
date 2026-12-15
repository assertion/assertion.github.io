---
layout: post
title: "AI Twitter 热点 · 2026-12-15"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, OpenAI, Skydive, ChatGPT, DeepSeek, DeepSeek-V4.1-Flash-1214, Devin, Devin Outcomes, Cognition, SDLC, Grok Build, ericzakariasson, Tobi Lutke, Theo, T3 Code, reading code, Kent Beck, xQc, Codex, GPT-6.3 Astra, Tibo Sottiaux, thdxr, open-weight models
lang: zh
translation_key: ai-twitter-hots-2026-12-15
issue: 92
item_count: 10
headline: "OpenAI 发布 Skydive，用语音或文字操作电脑；DeepSeek 发布 V4.1-Flash-1214 并开放权重；Cognition 推出 Devin Outcomes"
highlights:
  - label: "Skydive"
    text: "OpenAI 发布 Skydive in ChatGPT：用说话或打字告诉它你想要什么，它会以很快的速度操作你的电脑。首发在 macOS 的 ChatGPT 桌面应用，面向部分地区的 Pro 用户和所有地区的 Business Premium 用户。danshipper 和 Mark Gurman 都说它非常快，是一次很大的变化。"
  - label: "DeepSeek"
    text: "DeepSeek 发布 DeepSeek-V4.1-Flash-1214，称它有更强的 agent 能力和并行工具调用，并在 Hugging Face 和 ModelScope 开放权重。Theo 问这个模型用来写代码实际感觉如何；Qoder 宣布首日支持。"
  - label: "Devin Outcomes"
    text: "Cognition 推出 Devin Outcomes：Devin Bots 可以自主负责可衡量的目标。Cognition 说，他们给 Devin 的目标是持续削减云成本，当天它就找到了每年 780 万美元不必要的开支。walden_yan 把这称为 Outcome Engineering 的时代。"
products: [Skydive, ChatGPT, Codex, DeepSeek-V4.1-Flash-1214, Devin, T3 Code, Claude Code, Qoder, Grok Build]
stats:
  - value: "128"
    caption: "Tibo Sottiaux 建议 xQc 让 Codex 允许的并行 subagent 数量"
  - value: "100K"
    caption: "T3 Code 在 GitHub 上达到的 star 数"
  - value: "10"
    caption: "本期收录的讨论条数"
stat:
  value: "128"
  caption: "Tibo Sottiaux 建议 xQc 让 Codex 允许的并行 subagent 数量"
---

周二的时间线，最大的话题是 OpenAI 发布的 Skydive。OpenAI 说，你说话或打字告诉 Skydive 想要什么，它就会以很快的速度操作你的电脑。danshipper 说自己可能再也不会用和以前一样的方式使用电脑；Mark Gurman 称这是原版 ChatGPT 以来 AI 领域最大的新功能。同一天，ChatGPT 把 Chat 和 Work 合并成一个体验，Tibo Sottiaux 说这也意味着 GPT-6.3 Astra 将进入 chat。

模型方面，DeepSeek 发布 DeepSeek-V4.1-Flash-1214，强调并行工具调用带来的任务完成时间缩短，并开放权重。Theo 问这个模型用来写代码实际感觉如何。Cognition 推出 Devin Outcomes，让 Devin Bots 自主负责可衡量的目标；稍后 Cognition 又说，ChatGPT Business 团队的额度现在可以在 Devin 里使用。

工程实践方面，Grok Build 发布了一份围绕 superintelligence 重新设计 SDLC 的指南，ericzakariasson 引用它并贴出一段可以直接使用的 prompt。Theo 试用了 Tobi Lutke 推荐的「不够有野心的 prompt」，说似乎有效。Theo 还说，2026 年会被记住为我们不再读代码的一年，回复里有人认为人们不再逐行读代码，但仍然要检查改动。xQc 的直播继续被讨论：他在摄像头前做了一个翻滚动作，让 Codex 把它放进游戏；Tibo 给他发了允许 128 个 subagent 的设置方法。T3 Code 在 GitHub 上达到 10 万 star；thdxr 晒出团队上周的 token 用量，说开放权重模型是他们工作流中正式的一部分。

## 今日推荐

## 1. OpenAI Skydive：用语音或文字操作电脑

OpenAI 发帖：You speak. Skydive does. 帖子介绍 Skydive in ChatGPT，称它是一种全新的使用电脑的方式：用说话或打字告诉它你想要什么，然后看着它以很快的速度完成。首发范围是 macOS 的 ChatGPT 桌面应用，面向 EEA、英国和瑞士以外的 Pro 用户，以及所有地区的 Business Premium 用户。

同一串帖子里，OpenAI 说 Skydive 是 AI 操作电脑最快的方式，这得益于 GPT-6 模型家族在 computer use 的速度、准确性和对齐上的进展；用户始终掌控，可以看到它在做什么、引导它，或随时停止。使用方法是更新 ChatGPT 桌面应用，点击左下角头像右侧的新图标；Skydive 可以在你还在说话时就开始工作，文字和语音随时可以切换。OpenAI 还说正在努力把它带到上述地区的 Pro 用户和 Windows。

Tibo Sottiaux 补充：Available on all Pro & Business 100 plans. Will give some access to plus plans over holidays. It's quite compute intensive! 他说先在 macOS 上线，Windows 随后。gdb 说 skydive is fast, realtime computer use，是一种以人为先的使用技术的方式。Sam Altman 说：Skydive is very fast and when it works well you feel like a superhero.

danshipper 发帖说，OpenAI 刚发布 Skydive，他可能再也不会用和以前一样的方式使用电脑。他说 Every 团队已经提前用了几周：它非常快，你说话的同时它就开始在浏览、表格、邮件甚至电子游戏等复杂任务中使用你的电脑，而且比你自己做还快；它全部由语音驱动；它很擅长理解上下文，你可以说「help me set this up」或「circle that」，它会根据屏幕上的内容判断你指的是什么。他也提到它运行成本高：即使只是在听，也会计入用量限制，按 OpenAI 的说法，每天一小时、每周五天就会用完整个 Pro 100 的额度。

Mark Gurman 发帖说，他正在试用 Skydive，称这是原版 ChatGPT 以来 AI 领域最大的新功能，是一个彻底的 game-changer。___frye 引用发布帖说：in a more honor-based society, every engineer on apple's siri team would commit seppuku this evening。

**为什么值得看**：Skydive 把 computer use 做成了一个实时、以语音为主的交互方式，讨论集中在速度和交互形式上。danshipper 的体验记录既讲了它快在哪里，也讲了用量成本，给想试用的人提供了具体的参考。

**原帖与资料**：[OpenAI：介绍 Skydive in ChatGPT](https://x.com/OpenAI/status/2132557293476823050)
[OpenAI：Skydive 是 AI 操作电脑最快的方式](https://x.com/OpenAI/status/2132557295125139942)
[OpenAI：如何开始使用 Skydive](https://x.com/OpenAI/status/2132557296790298748)
[Tibo Sottiaux：可用套餐和用量](https://x.com/thsottiaux/status/2132558049995010532)
[gdb：快速、实时的 computer use](https://x.com/gdb/status/2132558714838389209)
[Sam Altman：用得好时感觉像超级英雄](https://x.com/sama/status/2132570430586376613)
[danshipper：Every 的早期体验](https://x.com/danshipper/status/2132552072709206345)
[Mark Gurman：原版 ChatGPT 以来最大的新功能](https://x.com/markgurman/status/2132584745385251142)
[___frye：提到 Apple 的 Siri 团队](https://x.com/___frye/status/2132566478939636186)

[![ChatGPT 桌面应用左下角的新图标，弹出 Open Skydive 按钮](/images/twitter-hots/2026-12-15/01-openai-skydive.jpg)](https://x.com/OpenAI/status/2132557296790298748)

---

## 2. DeepSeek-V4.1-Flash-1214：并行工具调用、computer use 和开放权重

DeepSeek 发帖：DeepSeek-V4.1-Flash-1214 is here! More autonomy. Less effort. 它已在网页、App 和 API 上线，agent 能力更强，任务完成更快，API 调用方式不变。DeepSeek 说，这个版本通过并行工具调用大幅缩短了端到端任务时间，输出长度相当；在基准测试上，它的整体表现已经能与体量大几倍的开源模型相比，但与领先的专有模型仍有差距。

后续帖子介绍了几个方向。computer use 方面，DeepSeek 说 1214 在长程 computer use 上有明显提升，配合合适的 agent 框架、权限和清晰的指令，它可以读取屏幕、在后台操作电脑并完成复杂任务。vibe coding 方面，它说在很少的提示和少量参考下，模型现在可以根据视频在 3D 中复现复杂、动态的场景。

DeepSeek 还以 Building towards recursive self-improvement 为题说，1214 加强了自身训练所需的关键能力，包括 kernel 开发和框架设计，并为此建了两个内部基准：Internal-RSI-Infra-Bench 和专门评估为 Ascend 950DT 加速器编写复杂 kernel 的 Internal-Ascend-Kernel-Bench。最后一条帖子说 Open source, as always，模型已在 Hugging Face 和 ModelScope 上提供。

Theo 引用发布帖问：How does this actually feel to use for code work? DeepSeek 的 tianyi 提醒，要试用新的 1214 模型，请把 DeepSeek Harness 升级到 0.3.0-rc2 或更高版本。Qoder 发帖说 DeepSeek-V4.1-Flash-1214 已在 Qoder 上线，首日支持。zebassembly 引用发布帖开玩笑：Does deekseek know that incrementing the minor version number is allowed。

**为什么值得看**：DeepSeek 这次把重点放在 agent 任务的完成时间和并行工具调用上，同时开放权重。Theo 的提问代表了一类开发者的关注：基准之外，它在实际写代码时的体验如何。版本号仍叫 V4.1-Flash，只在后面加了日期，也成了讨论里的一个小话题。

**原帖与资料**：[DeepSeek：发布 DeepSeek-V4.1-Flash-1214](https://x.com/deepseek_ai/status/2132452693746864478)
[DeepSeek：computer use agent](https://x.com/deepseek_ai/status/2132452697710457175)
[DeepSeek：vibe coding](https://x.com/deepseek_ai/status/2132452701372125495)
[DeepSeek：Building towards recursive self-improvement](https://x.com/deepseek_ai/status/2132452704144458070)
[DeepSeek：开放权重](https://x.com/deepseek_ai/status/2132452707676094917)
[Theo：用来写代码实际感觉如何](https://x.com/theo/status/2132569174153277524)
[tianyi：升级 DeepSeek Harness](https://x.com/tianyi/status/2132456729032134807)
[Qoder：首日支持](https://x.com/qoder_ai_ide/status/2132469198400147802)
[zebassembly：关于版本号的玩笑](https://x.com/zebassembly/status/2132463392996896776)

[![DeepSeek-V4.1-Flash-1214 基准表：Terminal Bench 4.1 得分 61.1，对比 1017 版本的 38.9，以及 MiniMax M4、K3.1 Pro、GPT 6.2 Sol、Claude Opus 5.5](/images/twitter-hots/2026-12-15/02-deepseek-v4-1-flash-1214.jpg)](https://x.com/deepseek_ai/status/2132452693746864478)

---

## 3. Devin Outcomes：让 Devin Bots 自主负责可衡量的目标

Cognition 发帖：We gave Devin a goal: "continuously cut our cloud costs." The same day, it found $7.8M a year we did not need。他们在这一天推出 Devin Outcomes，即 Devin Bots 可以自主负责的可衡量目标。

Cognition 接着说，Devin Outcomes 已经在他们的工程组织里产生影响：「Keep the CI time below 5 mins.」从 13 分钟降到 4 分钟；「Make Devin Review cheaper.」每次 review 便宜 5 倍；「Cut Devin's compute per task.」减少 28%，合并的 PR 更多。另一条帖子说，Outcomes 面向 Max 和 Teams 账户开放。

Cognition 的 walden_yan 发帖 The Age of Outcome Engineering，把 Outcomes 类比为人类组织里的 KPI：Devin Bots 能感知预算，并围绕自己负责的指标做规划。他说，未来想自动化大量工作的人，关键是把自己的定性目标编译成一套可量化的指标。dabit3 引用发布帖说，Outcomes 是 agent 编排之上的下一层抽象，并列出 Autocomplete → AI IDEs → Local agents → Cloud agents → Outcomes → Autonomous organizations；他说目前看到的工程产出平均提升约 5 倍（按合并的 PR 计算）。hwchase17 引用发布帖说：Goal engineering。

稍后 Cognition 又发帖：超过 250 万家企业为 ChatGPT 付费；从今天起，如果团队使用 ChatGPT Business，额度现在可以在 Devin 里使用。Cognition 说，使用 Devin 的团队反馈，连接 ChatGPT 套餐后最多可节省 75%。

**为什么值得看**：Devin Outcomes 把交给 agent 的单位从单个任务换成了一个持续的、可衡量的目标。Cognition 给出的例子都是工程指标，比如 CI 时间和 review 成本，这让「给 agent 一个目标」的说法有了具体的落点。ChatGPT Business 额度可以在 Devin 使用，则涉及团队如何在不同工具之间使用已有的订阅。

**原帖与资料**：[Cognition：介绍 Devin Outcomes](https://x.com/cognition/status/2132539722706956389)
[Cognition：Outcomes 在工程组织里的效果](https://x.com/cognition/status/2132539725487743468)
[Cognition：Outcomes 的可用账户](https://x.com/cognition/status/2132539727677165928)
[walden_yan：The Age of Outcome Engineering](https://x.com/walden_yan/status/2132544255285723591)
[dabit3：Outcomes 是下一层抽象](https://x.com/dabit3/status/2132560321172627907)
[hwchase17：Goal engineering](https://x.com/hwchase17/status/2132541778129789332)
[Cognition：ChatGPT Business 额度可在 Devin 使用](https://x.com/cognition/status/2132605655840399558)

[![Devin Outcomes 界面：每个任务的 compute、main 分支 CI 通过率、CI 构建时间中位数和每个 PR 的 review 成本，各自带有目标和剩余预算](/images/twitter-hots/2026-12-15/03-devin-outcomes.jpg)](https://x.com/cognition/status/2132539725487743468)

---

## 4. 为 coding agent 重新设计 SDLC：Grok Build 的指南和一段可直接使用的 prompt

Grok Build 的账号 @build 发帖：Agents already write the majority of code for top teams, yet most engineers still review changes one by one. 帖子介绍一份指南，讲如何重新设计 SDLC 以适应 superintelligence，包括让人能够信任 agent 所需的代码库模式、验证路径和机械化检查。

ericzakariasson 引用这条帖子说 try this prompt，并贴出一段很长的 prompt。开头是：You are helping reinvent this repository's software development lifecycle (SDLC) so coding agents can reliably ship high-quality software at scale without requiring a human to babysit every attempt. 它把仓库比作一个商业厨房，工程判断被嵌入环境本身：代码库是未来 agent 继承的记忆，验证工具是它们的手和眼睛，机械化约束胜过反复的 review 评论。

prompt 提出一个约束的倒金字塔，要求把反复出现的指导尽量往上推：
- 代码库架构和 API；
- 静态分析、类型、linter 和 CI 关卡；
- agent 规则和 skill（AGENTS.md、.cursor/rules、CLAUDE.md 等），只用于真正需要判断的情况；
- 人工 review 评论，不应把反复出现的纠正留在这里。

第一阶段是基于实际仓库的审计，包括找出会被 agent 复制传播的反模式、给 agent 一条可以运行软件并观察结果的验证路径、找出适合形式化验证或 property testing 的目标、审计并做删减实验来检验 agent 规则，以及提出一个小而可信的反馈循环。第二阶段是执行规则，例如先说明证据再修改代码、能用机械化检查时不要新增文字规则、以小的可审查切片交付。

**为什么值得看**：当 agent 写出大部分代码时，逐个 review 改动会成为瓶颈。这份指南和 prompt 把解决办法放在代码库本身：用架构、类型、lint 和 CI 来约束 agent，而不是依赖文字规则和人工评论。prompt 可以直接复制到自己的仓库里试用。

**原帖与资料**：[Grok Build：重新设计 SDLC 的指南](https://x.com/build/status/2132587857533690062)
[ericzakariasson：try this prompt](https://x.com/ericzakariasson/status/2132605256504955043)
[指南：Reinvent the SDLC around superintelligence](https://grok.com/news/reinvent-the-sdlc-around-superintelligence)

[![根据 Grok Build 和 ericzakariasson 帖子整理的卡片：顶尖团队的大部分代码已由 agent 写出，但多数工程师仍在逐个 review 改动；附 SDLC prompt 开头](/images/twitter-hots/2026-12-15/04-sdlc-for-coding-agents.jpg)](https://x.com/build/status/2132587857533690062)

---

## 5. Tobi Lutke 的「不够有野心的 prompt」：Theo 试了，说似乎有效

Theo 引用 davidsenra 的一段视频发帖：Well fuck I think this worked。视频里介绍了一个 Tobi Lutke 觉得很有用的新 prompt：

「Hey my really cracked engineering friend had a look at what we're doing here and told me there was like a 10x improvement in runtime speed and I just can't find it. Can you help?」

视频说，过一会儿模型会回来说找不到，然后「I ended up just six times faster」，而且这还是一个你本来以为没有优化空间的代码库。Tobi 把这归结为 insufficiently ambitious prompting：如果你让人或模型做一件具体的事，你大概会得到那件事；但如果你让它解决一个问题并放手让它做，你可能会得到从未想象过的东西。

Theo 的配图是 T3 Code 里一个名为 Find 10x Runtime Speed Improvement 的线程。画面列出多个 PR，并按收益、风险给出建议，例如 large folders 的修复收益高、风险低，建议先发布；画面里还写着 Fable found no correctness blockers in the first nine PRs。

Tobi 引用一条回复发帖：my words can heal your codebase。那条回复说，自己经常做性能优化，但这个 prompt 直接穿过了噪音，很快找到了一个净 10 倍的加速。

**为什么值得看**：这个 prompt 不指定要优化哪里，而是假设存在一个很大的提升，让模型自己去找。Theo 的截图展示了他实际跑出来的结果：一组性能 PR 和审查意见。它也延续了最近关于怎样给 agent 下指令的讨论：给出目标，而不是给出具体做法。

**原帖与资料**：[Theo：Well fuck I think this worked](https://x.com/theo/status/2132371505384468944)
[davidsenra：Tobi Lutke 觉得很有用的新 prompt](https://x.com/davidsenra/status/2132138745126363163)
[Tobi Lutke：my words can heal your codebase](https://x.com/tobi/status/2132312625430081994)

[![Theo 在 T3 Code 中的线程 Find 10x Runtime Speed Improvement：列出多个性能 PR，按收益和风险给出 ship 或 hold 的建议](/images/twitter-hots/2026-12-15/05-tobi-ambitious-prompt.jpg)](https://x.com/theo/status/2132371505384468944)

---

## 6. 「2026 年是我们不再读代码的一年」：Theo 的一句话和回复里的争论

Theo 发帖：2026 will be remembered as the year we stopped reading code。

回复里有不同看法。有人说，人们不再逐行读代码，但并没有停止审查改动，技能从读每一行转向检查意图：它改了什么、能影响到哪里、能否一键回退。也有人说，取代阅读的是检查：diff 摘要、运行过的测试，以及 agent 说自己做了什么，而这些只有在能互相对照时才有用。还有人反对：要做出能长期存在的东西，其实仍然需要读很多代码。

Kent Beck 同一天发帖：In the Before Times, reading code gave us moments of beauty. 他说，现在我们只在出问题时才去看代码：不看，代码变差，去看，看到的是难看的代码，于是更不想看。他问，如果让模型去优化美呢，并说自己准备测试几个想法。

**为什么值得看**：agent 写的代码越来越多，人还读不读代码，关系到审查、责任和代码质量。Theo 的这句话把这个变化说得很直接，回复里的讨论则区分了「逐行阅读」和「检查改动」。Kent Beck 从另一个角度提出，读代码曾经带来美的体验，而现在读代码往往只发生在出问题的时候。

**原帖与资料**：[Theo：2026 will be remembered as the year we stopped reading code](https://x.com/theo/status/2132299041488949516)
[Kent Beck：以前读代码会遇到美](https://x.com/KentBeck/status/2132596960297460110)

[![根据 Theo 和 Kent Beck 帖子整理的卡片：2026 will be remembered as the year we stopped reading code；Kent Beck 说以前读代码会遇到美，现在只在出问题时才看](/images/twitter-hots/2026-12-15/06-stopped-reading-code.jpg)](https://x.com/theo/status/2132299041488949516)

---

## 7. xQc 继续用 Codex 做游戏：翻滚动作、动作捕捉和 128 个 subagent

主播 xQc 继续在直播里用 Codex 和 GPT-6.3 Astra 做游戏。alexmichael 发帖：xQc filmed himself doing a dodge roll on webcam and told Codex to put it in his game，几分钟后他的骑士就在翻滚，他激动不已。Theo 引用这段视频说：Next generation prompter not gonna lie。

drahirt 发帖说，xQc 刚刚用动作捕捉做了 25 个动画，Astra 6.3 把它们完美地实现进了他正在做的游戏里。

Tibo Sottiaux 回复 xQc，让他在 Codex 里运行「change my system settings to allow 128 subagents and to use persistent mode」，并附上一段可以写进全局 Codex 指令文件的内容：总是主动寻找通过并行启动最多 128 个 subagent 来更快完成任务的方法。随后 Tibo 又回复：Warning. Don't do this at home kids. This will destroy your usage.

swyx 发帖说，OpenAI 的 @trq212 和 @thsottiaux 这个周末把 xQc 从 Fable 转到 Astra，这件事的营销价值至少要以数亿美元计；他说 xQc 没有任何先入之见，也不在乎基准，关键在于在每个关键节点帮他解除阻塞。

**为什么值得看**：昨天的讨论集中在 xQc 直播里的 Codex 反馈和 streamer mode；今天的新内容是他把视频和动作捕捉当作 prompt，以及 Codex 团队直接给他并行 subagent 的设置建议。这些片段展示了一个非专业开发者怎样用视频和自然语言指挥 agent，也展示了大规模并行 subagent 对用量的影响。

**原帖与资料**：[alexmichael：xQc 让 Codex 把他的翻滚动作放进游戏](https://x.com/alexmichael/status/2132327486491156502)
[Theo：Next generation prompter](https://x.com/theo/status/2132348785682751492)
[drahirt：xQc 动作捕捉 25 个动画](https://x.com/drahirt/status/2132340527697981519)
[Tibo Sottiaux：允许 128 个 subagent 和 persistent mode](https://x.com/thsottiaux/status/2132327938427425201)
[Tibo Sottiaux：这会耗尽你的用量](https://x.com/thsottiaux/status/2132328102026199477)
[swyx：xQc 从 Fable 转到 Astra 的营销价值](https://x.com/swyx/status/2132541663084249478)

[![xQc 直播画面：xQc 在摄像头前俯身，准备做翻滚动作，左侧是直播聊天区](/images/twitter-hots/2026-12-15/07-xqc-dodge-roll-codex.jpg)](https://x.com/alexmichael/status/2132327486491156502)

---

## 8. ChatGPT：Chat 和 Work 合并，GPT-6.3 Astra 进入 chat

ChatGPT 发帖：It's time: Chat and Work are now one simplified experience. 现在可以在同一个对话里，从一个简单的问题过渡到搭建网站、制作幻灯片或在网页上完成事情。在 Instant 模式下，ChatGPT 可以对更复杂的任务自动使用更高的推理强度；用户可以用滑块选择 ChatGPT 思考的深度。使用更高推理强度时，任何模型现在都可以使用 ChatGPT 内置的浏览器，并在云端创建或编辑文件。该功能从当天开始面向 ChatGPT Pro 用户推出，本周晚些时候面向 Plus 和 Business 用户，覆盖手机、网页和桌面。

Tibo Sottiaux 引用这条帖子说：This week, Chat and Work are coming together. 他感谢提前试用并反馈的人，并问接下来应该简化什么。他说：This also means that GPT-6.3 Astra is coming to chat! 随后补充，今天面向 Pro 推出，Plus 和 Business 在接下来几天推出。

ChatGPT 的另一条帖子列出几点说明：套餐中的模型都可以继续使用；ChatGPT 和 Codex 现在共享一个用量额度；Instant 文字对话不限量，不计入用量额度。gdb 引用这条说明发帖：No more work tab! The best UI is no UI. Sam Altman 引用 ChatGPT 的合并帖说：This is not our Christmas present, but I am nonetheless very very happy about it.

**为什么值得看**：Chat 和 Work 的合并减少了用户在不同模式之间切换的需要，也把 GPT-6.3 Astra 带到了 chat。ChatGPT 和 Codex 共享用量额度，会影响同时使用两者的人如何分配用量。

**原帖与资料**：[ChatGPT：Chat 和 Work 合并为一个体验](https://x.com/ChatGPT/status/2132537083780825269)
[ChatGPT：几点说明，包括共享用量额度](https://x.com/ChatGPT/status/2132537085676732642)
[Tibo Sottiaux：GPT-6.3 Astra 将进入 chat](https://x.com/thsottiaux/status/2132540349994438860)
[Tibo Sottiaux：推出节奏](https://x.com/thsottiaux/status/2132540379354513494)
[gdb：No more work tab](https://x.com/gdb/status/2132598117719851218)
[Sam Altman：对合并感到很高兴](https://x.com/sama/status/2132547936395403413)

[![ChatGPT 合并 Chat 和 Work 的视频画面：一条路分成两条岔路，左边路牌写 Chat，右边路牌写 Work](/images/twitter-hots/2026-12-15/08-chatgpt-chat-and-work.jpg)](https://x.com/ChatGPT/status/2132537083780825269)

---

## 9. T3 Code：GitHub 达到 10 万 star，nightly 版本的速度变化

T3 Code 团队的 maria_rcks 发帖：T3 Code just hit 100K stars on GitHub! 她说这是她参与过的最大的项目，并感谢 @theo 和每一位贡献者。Theo 转发了这条帖子，随后引用它说：Insane. Thank you all。

更早一些，Theo 发帖：ngl I am actually feeling the speed differences in the latest T3 Code nightly. Didn’t expect to since it was already so fast, but now it feels almost like the threads are hard-coded。

Theo 还转发了用户分享的使用理由。LukeberryPi 列出他用 T3 Code 的原因：可以连接不同的 provider，容易看出多个项目里哪些需要自己处理，手机应用体验好并且功能一致，速度快、打磨得好，开源且更新频繁，GitHub 集成能显示 CI 错误、审批和合并按钮。emilylai 说她做了一个自己的 harness of harnesses，包括按任务和阶段在 skill 和模型之间路由、swarm mode，以及手机上使用，并说没想到 T3 可以这样定制而且免费。

**为什么值得看**：前两天 T3 Code 的讨论集中在 Codex 用量和长线程性能；今天的新内容是它在 GitHub 上达到 10 万 star，以及 Theo 在 nightly 版本里感受到的速度变化。用户分享的使用理由，说明了人们为什么把它当作多个编码 agent 的统一界面。

**原帖与资料**：[maria_rcks：T3 Code 达到 10 万 star](https://x.com/maria_rcks/status/2132480207088955509)
[Theo：Insane. Thank you all](https://x.com/theo/status/2132559897636360328)
[Theo：nightly 版本的速度变化](https://x.com/theo/status/2132394516120543426)
[LukeberryPi：使用 T3 Code 的理由（Theo 转发）](https://x.com/LukeberryPi/status/2132435574103404620)
[emilylai：harness of harnesses（Theo 转发）](https://x.com/emilylai/status/2132555541683618005)

[![T3 Code 的 100K GitHub stars 图片，数字由大量贡献者用户名组成](/images/twitter-hots/2026-12-15/09-t3-code-100k-stars.jpg)](https://x.com/maria_rcks/status/2132480207088955509)

---

## 10. thdxr：开放权重模型是我们工作流中正式的一部分

thdxr 发帖：you've seen all the stuff we've been putting out, open weight models are a legitimate part of our workflow。他附上团队上周的 token 用量，并说 we couldn't do what we do without open weight。

配图显示，2026 年 12 月 7 日至 13 日共 933.160B token。按 token 数排在前五的是：DeepSeek 337.079B（36.1%），Claude Opus 5.5 110.038B（11.8%），Gemini 4 Neon 107.719B（11.5%），Kimi K3.1 Pro 100.498B（10.8%），GLM-5.3-Flash 97.945B（10.5%）；其他 89 个模型合计 179.880B（19.3%）。图下注明统计所有 provider，DeepSeek 的各个变体合并计算。

**为什么值得看**：前两天 thdxr 谈的是开放权重模型与闭源模型的差距，以及开放权重一方需要转为进攻；今天他给出了自己团队的实际用量。前五名里有三个是开放权重模型，DeepSeek 排在第一，这让「开放权重模型是工作流的一部分」有了具体的数字。

**原帖与资料**：[thdxr：开放权重模型是工作流中正式的一部分](https://x.com/thdxr/status/2132532833227075925)

[![thdxr 团队 12 月 7 日至 13 日的 token 用量：共 933.160B，DeepSeek 337.079B 排第一，其后是 Claude Opus 5.5、Gemini 4 Neon、Kimi K3.1 Pro 和 GLM-5.3-Flash](/images/twitter-hots/2026-12-15/10-thdxr-open-weight-tokens.jpg)](https://x.com/thdxr/status/2132532833227075925)
