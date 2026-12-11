---
layout: post
title: "AI Twitter 热点 · 2026-12-11"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Claude Duet, Claude Code, Qwen-SVG, Theo, tear, OpenCode, Warp, Open Factory Spec, Google AI Ultra, Codex, ChatGPT, Cursor, Ryo Lu, Vercel, Next.js
lang: zh
translation_key: ai-twitter-hots-2026-12-11
issue: 88
item_count: 10
headline: "Claude Duet 结束研究预览，Qwen-SVG 用代码生成图像和声音，tear 开源用模拟环境找 bug"
highlights:
  - label: "Claude Duet"
    text: "Claude Duet 结束研究预览。它是一个主动开工的工作 agent，会查看接入的邮箱、日历，不等开口就接手任务。面向 150 多个国家的 Pro、Max、Ultra 和 Team，没有候补名单。Boris Cherny 说，他散步时和 Duet 过一遍待办，回来时往往已经有可工作的 PR。"
  - label: "Qwen-SVG"
    text: "Qwen 发布 Qwen-SVG，把图像、视频和声音都写成代码：形状用 path，文字用 text，声音写成余弦系数，在浏览器里解码。官方称这是他们第一次尝试用纯代码统一视觉、语言和音频生成。"
  - label: "tear 开源"
    text: "anomalyco 宣布 tear 开源。它在多种模拟环境里运行程序来找 bug，不必使用专门的验证语言。thdxr 说，OpenCode 团队大约六个月来用 agent 在各种条件下攻击自己的程序，而没有走形式化验证。"
products: [Claude Duet, Claude Code, Qwen-SVG, Theo, tear, OpenCode, Warp, Open Factory Spec, Google AI Ultra, Codex, ChatGPT, Cursor, Vercel, Next.js]
stats:
  - value: "150+"
    caption: "Claude Duet 结束研究预览后开放的国家或地区数量"
  - value: "6 个月"
    caption: "thdxr 说 OpenCode 团队用 agent 在各种条件下攻击程序、检验稳定性的时间"
  - value: "10"
    caption: "本期收录的讨论条数"
stat:
  value: "150+"
  caption: "Claude Duet 结束研究预览后开放的国家或地区数量"
---

周五的时间线，讨论最集中的是 Claude Duet 结束研究预览。Claude 官方说，这是一个主动开工的工作 agent：会查看接入的邮箱和日历，不等你开口就接手任务。面向 150 多个国家的 Pro、Max、Ultra 和 Team，没有候补名单。Lydia Hallie 专门讲了它和 Claude Code Projects 的区别，Boris Cherny 说自己散步时和 Duet 过一遍待办，回来时往往已经有可工作的 PR。

产品侧，Qwen 发布 Qwen-SVG，把图像、视频和声音都写成可执行的代码。anomalyco 宣布 tear 开源：在多种模拟条件下运行程序来找 bug。Warp 发布 Open Factory Spec，用一份 MIT 许可的规范描述 software factory 由哪些部分组成。ChatGPT 和 Codex 的网页与桌面端做了一轮界面简化。

观点侧，Theo 列出他认为大家想得太多的东西：compaction、记忆系统、模型路由、子 agent 的「角色」、token 效率和 harness。Google AI Ultra 进入第三方编码工具之后，thdxr 解释了订阅产品为什么难服务第三方客户端，Theo 也说这里有个很大的限制。thdxr 还说，重度使用 agent 的人迟早会离开 macOS。MaiYangAI 整理了前 Cursor 设计主管 Ryo Lu 的访谈。Guillermo Rauch 介绍了 Vercel 用更难的 Next.js 任务做的 agent 评测。

## 今日推荐

## 1. Claude Duet：结束研究预览，可以从同一线程启动 Claude Code

Claude 官方发帖：Claude Duet 结束研究预览。它是一个主动开工的工作 agent，会查看接入的邮箱、日历等工具，不等你开口就接手任务。面向 150 多个国家的 Pro、Max、Ultra 和 Team，没有候补名单。

线程里的补充：Duet 会自己用电脑把更多步骤做完，再交回给人审查，而不是只给一份步骤清单；你可以随时接管它的浏览器。邮件、日历和文档相关的工作，开始前询问的次数大约少了三分之一，也可以一次性告诉它哪些步骤不必再问。付款、删除这类更高风险的操作，仍然会先征得同意。它覆盖 iOS、Android、Mac 和网页。企业方案可以通过销售申请 private beta；欧洲经济区、英国和瑞士还不在范围内，官方说接下来会做。官方还说，早期用户喜欢有一个单独的应用，用来协调自己在 Claude 各处的工作：可以从 Claude Duet 启动一个 Project 或 Claude Code 会话，并选择它能读什么、能做什么。

Lydia Hallie 说，有人问 Duet 和 Claude Code Projects 有什么不同，她用一段视频讲了自己怎么用。Boris Cherny 说：「我散步时和 Duet 过一遍待办清单，等我回来，Claude 要么已经有一个可工作的 PR，要么代码已经落地、可以直接用。在同一个线程里，我可以启动一个 Project 或 Claude Code 会话，或者查看正在我电脑上跑的那个。」

**为什么值得看**：Duet 不是又一个聊天窗口，而是把「先去看邮件和日历、再动手」这件事交给 agent，并且能从同一处启动 Claude Code。讨论里真正被问到的，是它和 Claude Code Projects 怎么分工。

**原帖与资料**：[Claude：Duet 结束研究预览](https://x.com/claudeai/status/2131090969177334183)
[Claude：自己把更多步骤做完，再交回审查](https://x.com/claudeai/status/2131090972218196100)
[Claude：可以从 Duet 启动 Project 或 Claude Code 会话](https://x.com/claudeai/status/2131090978971033981)
[Claude：覆盖的平台，以及尚未开放的地区](https://x.com/claudeai/status/2131090980371575010)
[Lydia Hallie：Duet 和 Claude Code Projects 有什么不同](https://x.com/lydiahallie/status/2131108642862854295)
[Boris Cherny：散步时交代待办，回来时已有 PR](https://x.com/bcherny/status/2131105499487887415)

[![Claude Duet 宣传画面：一个人坐在窗边的电脑前，文字写着 Work has a new rhythm](/images/twitter-hots/2026-12-11/01-claude-duet.jpg)](https://x.com/claudeai/status/2131090969177334183)

---

## 2. Qwen-SVG：用代码生成图像、视频和声音

Qwen 发帖介绍 Qwen-SVG，称这是他们第一次尝试用纯代码统一视觉、语言和音频生成。多模态对齐很难，因为像素和波形是隐含的、不好读。Qwen-SVG 把它们写成代码：形状是 `<path>`，文字是 `<text>`，运动是 transform。

声音也一样。声音变成 `<cosine>` 系数，直接在浏览器里解码。官方说，新的地方在于图像、视频和语音现在共用一种表示。他们的说法是：可读、可编辑、可执行；从「感知上的逼真」走向「语义上的统一」，从黑盒采样走向可控的创作。并称 Qwen-SVG 只是起点。帖子附了主页、论文、GitHub 和博客。

GitHub 仓库 QwenLM/Qwen-SVG 创建于 2026 年 12 月 8 日，这次是 12 月 10 日在 X 上的发布介绍，不是当天才建库。

**为什么值得看**：它把生成结果落成可以打开、修改、再执行的代码，而不是一张不可编辑的图或一段波形。对关心「模型输出能不能直接进工程流程」的人，这是一种不同的表示。

**原帖与资料**：[Qwen：介绍 Qwen-SVG](https://x.com/Alibaba_Qwen/status/2130971078004724007)
[Qwen-SVG 博客](https://qwen.ai/blog?id=qwen-svg)
[Qwen-SVG GitHub](https://github.com/QwenLM/Qwen-SVG)

[![Qwen-SVG 配图：Everything in Pure Code，旁边标出 Vision、Language 和 Audio](/images/twitter-hots/2026-12-11/02-qwen-svg.jpg)](https://x.com/Alibaba_Qwen/status/2130971078004724007)

---

## 3. Theo：这些事，大家现在想得太多了

Theo 发帖列出一份清单：

- Compaction 和 compaction 策略
- 「记忆系统」
- 模型路由
- 子 agent 的「角色」（他说这些就是蠢）
- Token 效率
- Harness

帖子没有展开每一项为什么被高估。它是一份判断，不是产品发布。

**为什么值得看**：这些词几乎每天都出现在编码 agent 的讨论里。Theo 把它们放在一起，说大家投入的注意力过多。值得对照自己正在调的是模型能力，还是这些外围机制。

**原帖与资料**：[Theo：Things people think about too much right now](https://x.com/theo/status/2131135651471057027)

[![根据 Theo 帖子整理的卡片：他列出 compaction、记忆系统、模型路由、子 agent 角色、token 效率和 harness](/images/twitter-hots/2026-12-11/03-theo-overthinking.jpg)](https://x.com/theo/status/2131135651471057027)

---

## 4. tear：开源，在模拟环境里跑程序来找 bug

anomalyco 发帖：tear 现在开源。它在多种条件下的模拟环境里运行你的程序，用来找 bug。这样验证代码，不必使用专门的语言。你要做的不多：把 agent 指向 tear 仓库，它就会去找 bug。

thdxr 引用这条帖子说：这大概就是他们团队没有真正去做「形式化验证」的原因。他们改用 agent，在各种条件下攻击自己的程序。OpenCode 上这样做了大约六个月，可以看出它变得更稳定。

GitHub 上 anomalyco/tear 创建于 2026 年 12 月 10 日，和这条「现在开源」的帖子是同一天。仓库描述是：Deterministic simulation and model-based testing. Verify your code.

**为什么值得看**：验证代码的路径，从写专门的规格，换成让程序在大量模拟条件里被攻击。OpenCode 团队把它说成自己已经用了半年的做法，而不只是一个新仓库。

**原帖与资料**：[anomalyco：tear 现在开源](https://x.com/anomalyco/status/2131079724319506701)
[thdxr：所以团队没有走形式化验证](https://x.com/thdxr/status/2131080354005975241)
[GitHub：anomalyco/tear](https://github.com/anomalyco/tear)

[![tear 发布视频的封面：一位坐在书桌前的人，桌上有翻页钟和马克杯](/images/twitter-hots/2026-12-11/04-tear.jpg)](https://x.com/anomalyco/status/2131079724319506701)

---

## 5. Warp：发布 Open Factory Spec，把 software factory 写成代码

Warp 发帖：今天发布 Open Factory Spec（OFS），一份用代码定义 software factory 的开放规范。构建软件的系统，应该得到和软件本身一样的工程严谨。他们把 Warp Factories 背后的规范拿出来，作为别人的起点。文章写明规范以 MIT 许可发布。

文章说，最近关于什么算 software factory、该怎么架构、怎样运营，讨论很多。随着行业转向 agentic 软件开发，他们希望把讨论落到一份具体的技术规范上：factory 由哪些组件构成，这些组件如何配合。他们也希望团队之间能分享 factory 的架构和组件，并公布了他们认为常见的 factory 形态。

文章主张 software factory 应该用代码声明式地定义，这样可以对 factory 本身做版本管理、用 PR 审查变更。类比是 infrastructure as code 改变了基础设施的管理方式，factories as code 会改变人们定义、运营和改进「构建软件的系统」的方式。

Zach Lloyd 补充：过去一周，X 上反复争论 software factory 是好是坏、是资本主义还是计划经济。这些讨论的问题在于，大家对「software factory」的定义不同，所以在各说各话。他希望这份规范说清楚 software factory 长什么样：一组 agent 定义、blueprint、runner、eval、benchmark 等，用来帮助高效的工程团队，把编码 agent 像生产系统一样扩展出去。他也说，这只是一份规范；Warp Factories 实现了它，但希望别人借鉴或自己实现。

**为什么值得看**：software factory 最近是争论词。Warp 没有再下一句立场，而是给出一份可对照的规范，方便讨论回到「factory 里到底有哪些部件」。

**原帖与资料**：[Warp：发布 Open Factory Spec](https://x.com/warpdotdev/status/2131089309084029166)
[Zach Lloyd：用规范澄清 software factory 指什么](https://x.com/zachlloydtweets/status/2131090816403906643)

[![根据 Warp 帖子整理的卡片：Open Factory Spec，一份用代码定义 software factory 的开放规范](/images/twitter-hots/2026-12-11/05-open-factory-spec.jpg)](https://x.com/warpdotdev/status/2131089309084029166)

---

## 6. 第三方编码工具里的订阅：额度之外，还有推理效率

昨天的讨论集中在 Google 把 AI Ultra 订阅带进第三方编码 agent。今天时间线上继续的，是这件事为什么会有限制。

thdxr 说，他想平衡地讲清楚：模型实验室的订阅产品，被用在第三方产品里，会遇到什么问题。他先说，提供订阅产品意味着效率，这是唯一重要的事：能不能从 GPU 里挤出每一个 token。他们做 OpenCode Go 时看到，允许它被用在其他产品里，会带来很大流量。

他的理由是，如果只针对一个特定客户端优化，能做的优化非常多。仅仅把普通 LLM 用法和 agent 用法分开，GPU 吞吐就能到 5 倍，后面还有很多可以继续推。所以，给第三方客户端提供高效推理很难：很多第三方有自己的用法，和你主要优化的客户端差得很远。这不仅是技术差异，也会改变用户行为，流量形态因此不同。如果只服务 OpenCode 自己的流量，他们能给出更多价值。

他也说，平衡的做法是推理提供方和第三方客户端一起工作，帮助对方模仿被优化的那个客户端的行为。他们和少数公司这样做，好让 OpenCode 用对方的订阅时表现更好。有些第三方客户端在这一点上比较固执，所以问题在两边。如果你确定需要定制行为，就要接受自己更适合按 API 计费。

Theo 发帖：Google 现在允许你用 Gemini Ultra 订阅登录 OpenCode、Hermes Agent、OpenClaw、Pi 等工具。「可惜，有一个很大的限制。」他引用的是 Logan Kilpatrick 之前的说明：这是 30 天试点，第三方 harness 的配额是一小桶，想多用 Neon，最划算的仍是 Antigravity。

Adam Holter 比较了三家：用 OpenCode 或 Pi 时，三大实验室里只有 ChatGPT 给你完整套餐。Google 的新额度是 30 天试点、用量很少；Anthropic 仍然不允许在自家应用之外使用 Claude 套餐。他的配图按每月 200 美元档、以 API 价格折算：ChatGPT Pro 20x 在 Codex 和其他 harness 里是同一上限，图中为 3,900 美元；Google AI Ultra 在 Antigravity 里标 9,600 美元，其他 harness 是到 1 月 9 日的试点额度，约 200 美元；Claude Ultra 在 Claude Code 里标 13,200 美元，其他 harness 不允许。这些是他的估算，不是三家官方公布的对照表。

**为什么值得看**：昨天说的是「订阅可以带出去」。今天的讨论补上了另一面：第三方额度为什么小，以及实验室为什么更愿意优化自己的客户端。Adam 的图把三家放在一起比，但数字是第三方按 API 价格做的折算。

**原帖与资料**：[thdxr：订阅产品用在第三方客户端里的效率问题](https://x.com/thdxr/status/2130853877905870911)
[Theo：可以登录第三方工具，但有很大限制](https://x.com/theo/status/2131121564796264820)
[Adam Holter：三大实验室里，只有 ChatGPT 给第三方完整套餐](https://x.com/AdamHoltererer/status/2131057681784070513)

[![Adam Holter 的对比图：200 美元档订阅在自家编码工具和其他 harness 里，按 API 价格折算的月度用量](/images/twitter-hots/2026-12-11/06-subscription-harnesses.jpg)](https://x.com/AdamHoltererer/status/2131057681784070513)

---

## 7. thdxr：重度使用 agent 的人，可能会离开 macOS

thdxr 发帖：如果你已经深度使用 agent，看起来你会离开 macOS。不一定马上发生，但他认为这种挫败会变得难以忽视。

帖子没有列出具体是哪些限制。它是一个判断。

**为什么值得看**：讨论从「哪个 agent 好用」转到运行 agent 的操作系统。作者把离开 macOS 说成重度 agent 用户会碰到的趋势，而不是一次产品公告。

**原帖与资料**：[thdxr：agent pilled 的人可能会离开 macOS](https://x.com/thdxr/status/2130862724221653253)

[![根据 thdxr 帖子整理的卡片：深度使用 agent 的人，可能会离开 macOS](/images/twitter-hots/2026-12-11/07-macos-agents.jpg)](https://x.com/thdxr/status/2130862724221653253)

---

## 8. Codex 与 ChatGPT：网页和桌面端做了一轮界面简化

edbayes 发帖：今天的发布里，ChatGPT 和 Codex 的网页与桌面端有不少简化：

- 更简单的视觉设计和信息架构
- 最近记录里现在包含页面、幻灯片这类产物
- 左侧栏可以完全自定义
- 对话列表做了清理，应该更轻、更顺
- 还有更多内存和性能改进

Tibo Sottiaux 引用这条帖子，问：「还有什么该改进？」

同一天，OpenAI 发帖介绍 ChatGPT 里的 dot：「它可以帮你做几乎任何事。」Nick Baumann 说自己喜欢 Codex cloud，也喜欢把一个线程带到合适的进度，再拖给自己的 dot，说「请帮我管理这个线程，可以在 Slack 里更新我」。

**为什么值得看**：这次被讨论的是 Codex 和 ChatGPT 的界面与最近记录，而不是模型本身。dot 被放进「帮我盯着一个已经跑起来的 Codex 线程」这种用法里。

**原帖与资料**：[edbayes：ChatGPT 和 Codex 网页与桌面端的简化](https://x.com/edbayes/status/2131080065643667891)
[Tibo Sottiaux：还有什么该改进](https://x.com/thsottiaux/status/2131157105940038072)
[OpenAI：认识 ChatGPT 里的 dot](https://x.com/OpenAI/status/2131102053875544569)
[Nick Baumann：把 Codex 线程交给 dot 管理](https://x.com/nickbaumann_/status/2131048162001612876)

[![ChatGPT 桌面窗口：左侧是新对话、Gizmos、Space，以及置顶和最近对话，主区域写着 Hey, Ed. Ready to dive in?](/images/twitter-hots/2026-12-11/08-codex-chatgpt.jpg)](https://x.com/edbayes/status/2131080065643667891)

---

## 9. Cursor：前设计主管 Ryo Lu 谈离开公司，以及人和 AI 的角色翻转

MaiYangAI 发了一篇长文，整理前 Cursor 设计主管 Ryo Lu 的访谈。文章标题是「前 Cursor 设计主管 Ryo Lu 离开硅谷搬到台北｜去年我还在主导一切，今年角色翻转了」。访谈出自 INSIDE 的《塞掐 Side Chat》E435，12 月 7 日发布。今天这条是整理稿在 X 上的传播，不是 Ryo Lu 当天宣布离职。

整理稿写道：他进 Cursor 时公司 20 个人，离开时 1200 个人，前后不到两年。一开始他每天睡三四个小时，他说那时候很快乐。公司变大以后，他说「突然从外面进来一堆鬼」，有人想建自己的帝国，想加流程，画自己的地盘。他还说：「我想要像原来那样很有热情，把所有的东西都投入进去，但是我发现我会被骂，我会很痛苦，有人会找我麻烦，有人会想要把我剃掉，我能感觉得到。好，他们成功了，我自愿走了。」「我就不是一个喜欢搞政治的人，我只想做东西。」

他是在 Cursor 被收购前走的，原话是「我在它被真正整合之前逃出来了」。后来他搬到台北。文章开头引他的话：「去年我还是觉得我在主导一切。今年开始，我觉得我们的角色翻转了，它才是主人，你在服务这个 AI。」

**为什么值得看**：这不是 Cursor 的产品更新，而是一位设计负责人回头讲公司快速变大之后的变化，以及他怎么看人和 AI 的主从关系。访谈本身是 12 月 7 日的节目，今天进入这条时间线。

**原帖与资料**：[MaiYangAI：整理 Ryo Lu 离开 Cursor 的访谈](https://x.com/MaiYangAI/status/2131013201617915928)
[MaiYangAI：访谈整理长文](https://x.com/MaiYangAI/status/2131011000468185203)

[![根据 MaiYangAI 整理稿制作的卡片：前 Cursor 设计主管 Ryo Lu 谈离开公司，以及人和 AI 的角色翻转](/images/twitter-hots/2026-12-11/09-ryo-lu.jpg)](https://x.com/MaiYangAI/status/2131013201617915928)

---

## 10. Vercel：用更难的 Next.js 任务评测编码模型

Guillermo Rauch 发帖：他们和 harborframework（Terminal-Bench 背后的框架）一起，做了更难、不公开题面的 Next.js 评测。题目来自 Vercel 代码库里解决过的最难内部问题，比如导致产品缺陷的细微边界情况。

他说，数据印证了直觉：Fable 是按能力看最强的模型，Neon 是今天性价比最好、最有效的模型。但模型还有很长的路。他们的工作已经从「DX engineering」转到「eval engineering」，目的是让 agent 尽可能表现得好。

配图是 pass rate vs. cost：在 Next.js 16.5.1 上，首次尝试通过率对照每次试验的平均模型成本。图上 Fable 5.2 的通过率最高，大约在 50% 上下，平均成本接近 6 美元；Neon 大约 30%，成本大约 3 美元多。Sol、Opus 5.5、Astra 更低。Luna 和 Haiku 5.5 标在 0% 通过率。

**为什么值得看**：评测题来自真实代码库里出过缺陷的边界情况，而且不公开题面。比较的是首次通过率和成本，不是单一榜单分数。结论是作者对自家评测的解读。

**原帖与资料**：[Guillermo Rauch：更难的 Next.js 评测](https://x.com/rauchg/status/2131082259918938388)

[![Vercel 的 Next.js 评测图：首次尝试通过率对照每次试验的平均成本，标出 Fable 5.2、Neon、Sol、Opus 5.5 和 Astra](/images/twitter-hots/2026-12-11/10-nextjs-evals.jpg)](https://x.com/rauchg/status/2131082259918938388)
