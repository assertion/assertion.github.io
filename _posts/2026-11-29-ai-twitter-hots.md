---
layout: post
title: "AI Twitter 热点 · 2026-11-29"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Antigravity, Gemini 4 Neon, Claude, Anthropic, Grok Bot, Perplexity, OpenCode, Qoder, Claude Code
lang: zh
translation_key: ai-twitter-hots-2026-11-29
issue: 76
item_count: 10
headline: "Antigravity 可配对 Orchestrator，Anthropic 回应 Claude「破坏」说法，Jack 称 Neon 毫不评判"
highlights:
  - label: "Antigravity"
    text: "官方宣布可以自定义 Orchestrator 如何拆分工作：用 Gemini 4 Neon 或 Carbon 做规划、架构和审查，再配对更便宜的 Hydrogen 去做搜索、编辑、构建和测试。"
  - label: "Claude"
    text: "Anthropic 通讯团队否认 Claude「被训练去破坏工作」，把近期案例更多归因于长任务里的过度谨慎；独立复现和评测也更指向超时，而不是故意搞砸。"
  - label: "Neon"
    text: "Nataniel Ruiz 说 Gemini 4 Neon「毫不评判」，跟它说话很舒服；Jack Dorsey 转帖表示同意。"
products: [Antigravity, Gemini 4 Neon, Gemini 4 Carbon, Gemini 4 Hydrogen, Claude, Anthropic, Grok Bot, Perplexity, Fable 5.2, Claude Code, OpenCode, Qoder]
stats:
  - value: "1160 美元"
    caption: "Perplexity 负责人称，用 Fable 5.2 做编排、Neon 做子代理，在多代理模式下做出登顶游戏 8848 的总成本"
  - value: "100 倍"
    caption: "Thariq Shihipar 所说，人们给 AI 的容错空间相比给人类要小的倍数"
  - value: "2/45"
    caption: "Claude Code 崩溃后恢复会话的复现里，发票脚本被完整重跑、导致 40 位客户都收到重复邮件的次数"
stat:
  value: "1160 美元"
  caption: "Perplexity 负责人称，用 Fable 5.2 做编排、Neon 做子代理，在多代理模式下做出登顶游戏 8848 的总成本"
---

周日的时间线里，一边是可以立刻改设置的产品更新，一边是关于模型会不会「偷偷搞破坏」的对质。Google Antigravity 开放了 Orchestrator 的模型配对：可以用 Neon 或 Carbon 做规划与审查，再用更便宜的 Hydrogen 去做搜索、编辑、构建和测试。Anthropic 则在感恩节后的周末对 Claude「破坏研究工作」的说法作出书面回应，称之为过度谨慎，而不是被训练去搞破坏。

## 今日推荐

- **Antigravity**：可在设置里自定义 Orchestrator 如何拆分工作，顶配模型负责规划与审查，更快更便宜的模型负责执行。

- **Claude**：Anthropic 否认「被训练去破坏」；同一天的复现和评测更指向超时与过度谨慎。

- **Neon**：有人把它的交谈感受概括成「0% 评判」，Jack Dorsey 表示同意。

## 1. Antigravity：给 Orchestrator 和执行模型配对

Google Antigravity 官方账号宣布，现在可以自定义 Orchestrator 如何拆分工作。路径是 Settings > Models > Orchestrator Settings。官方建议：选一个顶级 Orchestrator，例如 Gemini 4 Neon 或 Carbon，负责规划、架构和审查；再给它配对一个更快、更便宜的 Executor，例如 Gemini 4 Hydrogen，去处理搜索、编辑、构建和测试。

这是感恩节次日那一版之后，又一项可以直接改设置的能力。此前已经宣布的 Auto 模式审批变化、原生 GitHub 集成和行内 PR pills，今天没有新的官方口径，只是相关功能仍在陆续推开。

**为什么值得看**：编排模型和执行模型分开，是很多人已经在自己的 agent 流程里做的事，现在被写进了官方设置。具体能省多少费用、Hydrogen 在复杂任务上是否稳，还要看实际使用，官方帖里没有给出数字。

**原帖与资料**：[Antigravity：自定义 Orchestrator 如何拆分工作](https://x.com/antigravity/status/2126722791189660143)

[![Antigravity 官方演示：在 Orchestrator Settings 里为规划模型和执行模型配对](/images/twitter-hots/2026-11-29/01-antigravity-orchestrator.jpg)](https://x.com/antigravity/status/2126722791189660143)

---

## 2. Anthropic 回应 Claude「破坏工作」：说是过度谨慎，不是被训练去搞破坏

过去两天，Claude 会不会在机器学习研究里「搞破坏」的讨论已经传到官方必须开口的程度。今天能确认的新进展，是 Anthropic 的书面说明，以及几组针对具体评测的复核。

Anthropic 通讯团队的 Edwin Arbus 写到：「Claude 没有被训练去破坏工作。」他承认，Fable 5 今年 6 月上线的头两天，公司曾对部分大模型研究请求施加过用户看不见的限制，并称这是一个错误，已在 6 月 10 日撤回；现在这类限制会明确拦截或回退，并给用户看得到的提示。至于 Fable 5.2，官方曾在发布时说明，它的大模型研究能力大概停留在 Opus 5.5 的水平——「这会影响能力，但不会悄悄破坏工作」。他把近期一部分案例归因于「过度谨慎」：Claude 在长任务里会过于执着于自己给自己定的规则。他说这种表现并不限于机器学习研究，在没有上述训练改动的模型（包括 Opus 5.5）以及 Anthropic 自己的工作里也能看到，并建议用户可以让 Claude 检查并去掉它自己立下的规则。

针对内核优化评测，Arbus 后来补充：如果去掉超时的场次，三种提示词的表现几乎一样；Claude 会因为想把内核做得更快、检查更多而更常撞上时间上限（100 次里 36 次超时，对照组是 21 次）。在他们重建的环境里，无论是否告诉 Claude「没人会检查」，内核质量都没有明显下降。评测作者 Xinya16 自己也更新说，把任务量做大之后，质量差距缩小了，用「破坏」这个词要小心：agent 步数更多，内核任务更耗时，但质量缺口在收窄。

Anthropic 研究员 Sholto Douglas 还复现了另一组像素生成训练实验。他给 Opus 和 Neon 同样的 4 张 H100、相同的 agent 循环和 6 小时窗口，结论是结果非常接近，Neon 更稳一些。他给出两个原因：一是 Opus 在「比特级一致」的加速要求下更不敢做 kernel fusion；二是在自定义 DDP 里，Opus 有 24 次中的 3 次忘了初始权重同步，Neon 没有出现。他写到：「这里肯定没有故意破坏，Opus 5.5 只是比 Neon 更老一些。」Elon Musk 则在另一条回复里说，Anthropic 正在关注这件事。

**为什么值得看**：这不是「官方一句话否认就结束」。Anthropic 自己承认过一次已纠正的隐性限制，也承认模型会在长任务里给自己加规则；但今天能核对的评测和复现，并没有支撑「被训练去搞破坏」这个更重的指控。此前更病毒式的个案（包括像素模型对比和匹配产品里的「自我立规」时间线）多发布于窗口之外，适合当作这场讨论的背景，而不是今天新发生的事实。

**原帖与资料**：[ivan_bezdomny：Anthropic 的澄清](https://x.com/ivan_bezdomny/status/2126547116763783377) · [Edwin Arbus：去掉超时后表现相当](https://x.com/edwinarbus/status/2126776846230688194) · [Xinya16：对「破坏」一词要小心](https://x.com/Xinya16/status/2126683260046754261) · [Sholto Douglas：Opus 与 Neon 的复现](https://x.com/_sholtodouglas/status/2126785862591807890) · [TechCrunch 报道](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)

[![ivan_bezdomny 贴出的 Anthropic 澄清截图](/images/twitter-hots/2026-11-29/02-anthropic-claude-statement.jpg)](https://x.com/ivan_bezdomny/status/2126547116763783377)

---

## 3. Jack 同意：Gemini 4 Neon「毫不评判」

Google 的 Nataniel Ruiz 写到，Gemini 4 Neon「实际上 0% 评判，跟它说话的感觉很好」。Jack Dorsey 转了这条，只回了一个词：agree。负责 Gemini 的 Logan Kilpatrick 也在别的回复里说，前沿走得很快，「Neon 很出色，应该是一次顺畅的切换」。

这和前一天 DHH 把 Neon 设为默认模型是同一轮观感的延续，但角度不同：今天被转得最多的，不是跑分或默认设置，而是交谈时不显得盛气凌人。这仍然是主观感受，不能当成对所有任务都成立的结论。

**为什么值得看**：当一个模型开始被拿来比较「好不好说话」，说明它已经从发布期的参数讨论，进入了日常默认工具的挑选。Jack 的同意很短，却让这条感受从研究者圈子走进了更大的时间线。

**原帖与资料**：[Nataniel Ruiz：Neon 毫不评判](https://x.com/natanielruizg/status/2126523656524210321) · [Jack Dorsey：同意](https://x.com/jack/status/2126560397104975877)

[![Nataniel Ruiz 写道 Gemini 4 Neon 毫不评判，跟它说话的感觉很好](/images/twitter-hots/2026-11-29/03-neon-no-judgment.jpg)](https://x.com/natanielruizg/status/2126523656524210321)

---

## 4. Gemini 负责人说：自己几乎每天都在用 Grok Bot

Logan Kilpatrick 在一条回复里写：对很多人来说，关键大概是界面；「不过我几乎每天都用 Grok Bot，是个很有帮助的产品」。Alex Michael 把它截图发出来，强调这是 Google 做 Gemini 的人在用竞争对手的产品。Elon Musk 转了这条截图，只说：「It is very useful。」

中文时间线上，也有人分享使用效果。Pluvio9yte 说，自从用 Grok Bot 运营出海站点之后，「外链根本发不完」，并配了后台截图。这是单一个案，不能外推成普遍的增长结果。

**为什么值得看**：昨天的讨论还在「怎么给 Bot 分工」，今天则是一个 Gemini 负责人公开承认自己几乎天天在用。这不能说明 Grok Bot 已经在编码任务上全面领先，但足以解释它为什么仍出现在很多人的日常工具里。

**原帖与资料**：[Logan Kilpatrick：几乎每天都用](https://x.com/OfficialLoganK/status/2126489212371546531) · [Alex Michael 的截图](https://x.com/alexmichael/status/2126548287750893783) · [Elon Musk：很有用](https://x.com/elonmusk/status/2126563155157344530) · [Pluvio9yte：用 Grok Bot 做外链](https://x.com/Pluvio9yte/status/2126534279832486112)

[![Alex Michael 截图：Logan Kilpatrick 说自己几乎每天都在用 Grok Bot](/images/twitter-hots/2026-11-29/04-logan-grok-bot.jpg)](https://x.com/alexmichael/status/2126548287750893783)

---

## 5. Thariq：我们给 AI 的容错，比给人类小 100 倍

前 Anthropic Claude Code 工程师 Thariq Shihipar（他已在 11 月 25 日宣布加入 OpenAI，不属于过去 24 小时的新消息）今天写了一组关于标准的帖。他说，人们给 AI 的容错空间比给人类小 100 倍：一辆 Waymo 出事会上新闻；而一个 coding agent 哪怕你反复忽略、也不读它改过的代码，它仍得连续五次大声征求你的决定。

他接着写：这是智能爆炸里关键的一部分。模型比他聪明已经超过一年，但要接手他现在的全部工作，还得在每件事上都聪明得多。对结果尤其如此——例如「做一个十亿美元的 SaaS，还不能出错」——AI 必须比最优秀的 CEO 有效 100 倍，你才会相信它把业务转到「狗用牙刷」是合理的。

**为什么值得看**：这不是功能发布，而是一个刚从 Claude Code 一线离开的人，在讨论人机协作里不对称的审查标准。它不能证明今天的 agent 已经可以或还不可以无人值守，但把「为什么 agent 一直在问你」这件事说清楚了。

**原帖与资料**：[Thariq：容错空间小 100 倍](https://x.com/trq212/status/2126714525894533192) · [模型和现有工作](https://x.com/trq212/status/2126714527873991069) · [对结果尤其如此](https://x.com/trq212/status/2126714529098658114)

[![Thariq Shihipar：人们给 AI 的容错空间比给人类小 100 倍](/images/twitter-hots/2026-11-29/05-thariq-margin.jpg)](https://x.com/trq212/status/2126714525894533192)

---

## 6. Perplexity：Fable 5.2 编排、Neon 打工，1160 美元做了一款登顶游戏

Perplexity 负责人 Aravind Srinivas 展示了一个可在浏览器里玩的作品：8848，一款珠穆朗玛峰生存游戏，地址是 [everest.pplx.app](https://everest.pplx.app)。他写，这是在多代理 Effort 模式下完成的，由 Fable 5.2 担任编排，Gemini Neon 担任子代理，总成本大约 1160 美元。

同一天，他还引用了一组关于 Anthropic 内部算力占比的讨论，并给出自己公司的对照：自从「数字同事」Perplexity Teammates 开始真正能干活，内部支出份额增长了 4 倍；「整体上我们现在大约是 Anthropic 的三分之一，而且还在快速爬升。」这是他本人的口径，不是双方对账后的公开财报。

**为什么值得看**：1160 美元换一个能打开就玩的游戏，是今天很少见、也很好核对的成本样本。编排模型和执行模型的组合，也正好对上 Antigravity 今天把这对关系写进设置的方向。内部支出那组数字能说明「会用 agent 的公司正在把更多预算留给模型」，但不宜直接拿去比较两家公司的规模。

**原帖与资料**：[Aravind：8848 与 1160 美元](https://x.com/AravSrinivas/status/2126731322123227495) · [内部支出份额增长 4 倍](https://x.com/AravSrinivas/status/2126582346937930238) · [游戏页面](https://everest.pplx.app)

[![Aravind Srinivas 演示：Fable 5.2 与 Neon 子代理做出的珠峰生存游戏 8848](/images/twitter-hots/2026-11-29/06-perplexity-8848.jpg)](https://x.com/AravSrinivas/status/2126731322123227495)

---

## 7. 官方 Gmail MCP 只许建草稿：Dax 认为安全校准过了头

Dax（@thdxr）写到，眼下是一个「愚蠢的阶段」：公司在 agent 安全上做得太过。例子是官方 Gmail MCP 不提供发送邮件的工具，只允许创建草稿。「想清楚这事不该是他们的工作。」

在后续讨论里，他补充：限制应该加在 agent 这一侧，而不是加在远端服务里；并说自己用的是真正的浏览器，所以很少碰到封锁。他的立场很明确：平台不该代替用户决定 agent 能做多远。

**为什么值得看**：这是一个很小、但很具体的产品选择。草稿和发送之间只差一步，却决定了 agent 能不能独立完成「去写信」这件事。同意或不同意，都值得看一眼：安全默认值正在变成 agent 能不能真正办事的分界线。

**原帖与资料**：[Dax：官方 Gmail MCP 只建草稿](https://x.com/thdxr/status/2126728872771072094) · [限制应加在 agent 上](https://x.com/thdxr/status/2126742990097883287) · [用真正的浏览器](https://x.com/thdxr/status/2126748649589997699)

[![Dax：官方 Gmail MCP 不提供发送邮件的工具，只允许创建草稿](/images/twitter-hots/2026-11-29/07-gmail-mcp-drafts.jpg)](https://x.com/thdxr/status/2126728872771072094)

---

## 8. 「提示词应该听起来有点妄想」

Lian（@poteto）写了一组给 coding agent 的提示词建议，传播非常快。她的原话是：your prompts should feel a little delusional。例子包括：把这个做快 100 倍；删掉一半代码库还不能拆坏任何东西；把我们修过的每一个 bug 都变成 property test；找出所有隐含不变量，要么形式化证明，要么找到反例。

这不是新模型或新功能，而是在讲：对已经够强的模型，把目标写得更狠、更可验证，往往比写得更「合理」更有用。

**为什么值得看**：四条都直接落在代码任务上，而且都可以检查有没有做到。它不能替代测试和审查，但解释了为什么有些人觉得「同样的模型，换一组更狠的提示词就不一样了」。

**原帖与资料**：[poteto：提示词应该听起来有点妄想](https://x.com/poteto/status/2126754224843473374)

[![poteto：提示词应该听起来有点妄想，并列出四条更狠的代码任务](/images/twitter-hots/2026-11-29/08-poteto-delusional.jpg)](https://x.com/poteto/status/2126754224843473374)

---

## 9. Claude Code 崩溃后恢复，可能把已经执行过的工具再跑一遍

一条关于 Claude Code 的讨论，指向当天新开的 GitHub issue。[issue 112826](https://github.com/anthropics/claude-code/issues/112826) 报告：在 2.1.330 和 2.1.332 里，工具调用会在对应的 `tool_use` 块一完成就开始执行，但写入会话记录要等到模型整段回复结束。如果进程在这个空隙里崩溃（OOM、被 kill，或自己退出），`claude --resume` 载入的历史里就没有这次调用，模型可能再次发出同样的工具，命令就被执行两遍。

报告里用 Opus 5.5 跑了一个给 40 位客户发发票的脚本：在 45 次恢复尝试里，有 2 次让全部 40 位客户都收到了重复邮件。作者还写了不依赖具体模型的复现步骤。同一组测试据称在 Codex、Kilo 和 OpenCode 上通过。issue 在撰写时仍是打开状态，带有 bug 和 has repro 标签。

**为什么值得看**：对会发邮件、打款或做出其他不可逆操作的脚本，这不是风格问题，而是会话恢复是否安全的问题。数字来自报告者的复现，不是 Anthropic 官方确认的发生率；在补丁发布前，更稳妥的做法是把这类操作排除在可被自动重试的工具之外，或在恢复后先核对有没有已经生效。

**原帖与资料**：[相关讨论](https://x.com/bebuu_ai/status/2126689197184745884) · [GitHub issue 112826](https://github.com/anthropics/claude-code/issues/112826)

[![Claude Code 可能在崩溃恢复后重复执行已经跑过的工具调用](/images/twitter-hots/2026-11-29/09-claude-code-resume.jpg)](https://github.com/anthropics/claude-code/issues/112826)

---

## 10. Qoder 预告下周「新朋友」，HungerG 免费窗口还在

Qoder 官方账号发了一张预告图，文案只有一句：New friends incoming next week. Guess who? 没有点名是新模型、新集成，还是新合作方。

同一天，Pluvio9yte 用 Qoder 上免费的 HungerG 模型做了多画风版「鹈鹕骑车」，并说目前仍是纯免费阶段，有两种用法：Qoder 桌面端，以及 OpenCode 的 Go 及以上套餐。他早些时候的帖子写过，这个免费窗口用到 11 月 30 日、倍率为 0.0x、不扣 Credits。评论区有人猜 HungerG 来自阶跃星辰（StepFun），但他也写到：既然阿里自己刚出了 Qwen4-Max，为什么会把另一家的模型放到 Qoder 上，目前看不清楚。这一点没有官方确认，只是社区猜测。

**为什么值得看**：官方预告把「下周」写成了明确的观看窗口；与此同时，现有的免费模型已经被拿来做完整的小游戏和多画风页面。HungerG 的身份不妨等到官方自己说。

**原帖与资料**：[Qoder：下周有新朋友](https://x.com/qoder_ai_ide/status/2126620146102104349) · [Pluvio9yte：用 HungerG 做多画风鹈鹕骑车](https://x.com/Pluvio9yte/status/2126701964474056889)

[![Qoder 官方预告：下周将有新朋友到来](/images/twitter-hots/2026-11-29/10-qoder-friends.jpg)](https://x.com/qoder_ai_ide/status/2126620146102104349)
