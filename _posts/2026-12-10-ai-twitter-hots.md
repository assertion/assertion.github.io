---
layout: post
title: "AI Twitter 热点 · 2026-12-10"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Google AI Ultra, Gemini 4, OpenCode, OpenClaw, Pi, Linear, Workbench, Cursor, poteto, MiniMax Code, Claude Code, GPT-6.2, T3 Code, Factory, Devin
lang: zh
translation_key: ai-twitter-hots-2026-12-10
issue: 87
item_count: 10
headline: "Google AI Ultra 进入 7 个第三方编码 agent，Linear 发布 Workbench，Cursor 报告显示开发者同时开多个 agent"
highlights:
  - label: "Ultra 走出 Google"
    text: "Google 开始 30 天试点：个人 AI Ultra 订阅可以在 OpenCode、OpenClaw、Pi、Amp、Hermes Agent、omp 和 Vercel 的 fx 里使用 Gemini 4。这份额度单独计算，不占用 Antigravity、Gemini App 和 AI Studio。Logan Kilpatrick 说第三方额度是一小桶，重度日常编码仍以 Antigravity 为主。"
  - label: "Linear Workbench"
    text: "Linear 在 Orbit 发布 Workbench，定位是给所有 agent 用的云端 IDE：可以接 Linear Code，也可以接 Codex、Cursor、Devin 或本地 agent，并在同一界面里看实时预览和做代码评审。"
  - label: "多个 agent 并行"
    text: "Cursor 的 Fall 2026 Developer Habits Report 说，开发者正从一次只开一个提示，转向同时指挥多个 agent。帖子写 35% 的开发者同时跑 2 个以上对话；配图里「2+ at once」为 34.5%。云端 agent 的用量自 2025 年 11 月以来增长 70 倍以上。"
products: [Google AI Ultra, Gemini 4, OpenCode, OpenClaw, Pi, Amp, Linear, Workbench, Cursor, MiniMax Code, Claude Code, GPT-6.2, T3 Code, Factory, Devin]
stats:
  - value: "7"
    caption: "Google AI Ultra 试点首批接入的第三方编码 agent 数量"
  - value: "35%"
    caption: "Cursor 报告帖中，同时运行 2 个以上对话的开发者占比（配图为 34.5%）"
  - value: "57.1%"
    caption: "MiniMax 称 MiniMax Code 在 230 个内部编码任务上，比 Claude Code 少用的 raw tokens"
stat:
  value: "7"
  caption: "Google AI Ultra 试点首批接入的第三方编码 agent 数量"
---

周四的时间线，讨论最集中的是 Google 把 AI Ultra 订阅带进第三方编码 agent。Google 官方和 Logan Kilpatrick 都说这是到 2027 年 1 月 9 日的 30 天试点：个人 Ultra 订阅可以在 OpenCode、OpenClaw、Pi、Amp、Hermes Agent、omp 和 Vercel 的 fx 里使用 Gemini 4，额度单独计算，不占用 Antigravity、Gemini App 和 AI Studio。Logan 补了一句，这份第三方额度是一小桶，想多用 Neon，最划算的仍是 Antigravity。

产品侧，Linear 在 Orbit 发布 Workbench，定位是给所有 agent 用的云端 IDE。Cursor 发布 Fall 2026 Developer Habits Report，说开发者正从一次只开一个提示，转向同时指挥多个 agent。MiniMax 称 MiniMax Code 在 230 个内部编码任务上，比 Claude Code 少用 57.1% 的 raw tokens，基准分数相差不到 0.6 个百分点。

观点侧，poteto 提出「你选择的语言是一种 agent harness」，并说自己在做一门新语言。Theo 说 GPT-6.2 不只是「差」，还会主动毁掉你的代码。ClaudeDevs 介绍一篇工程博客：从 6 月到 10 月，Claude Code 和 Claude 各端应用合并的改动增加到 7 倍以上，回滚率下降约三分之二。T3 Code 支持把线程弹出成多窗口，Theo 也展示了一个线程里打开不同 harness、不同电脑上的子线程。Factory 宣布，已有 AI 合作方套餐的个人开发者可以免费使用。Devin 的威胁扫描可以自动修复并提交 PR。

## 今日推荐

## 1. Google AI Ultra：订阅可以在 7 个第三方编码 agent 里用 Gemini 4

Google 发帖：「你们要求在第三方编码 agent 里使用 Gemini 模型。现在可以了。」新试点里，Google AI Ultra 订阅者在 OpenCode、OpenClaw、Nous Research 的 Hermes Agent、Amp、Vercel 的 fx、Pi 和 stencil_labs 的 omp 中，获得一份单独的月度额度。

Logan Kilpatrick 说得更具体：这是 30 天试点，方便大家试用 Gemini Neon，也方便 Google 观察效果；第三方 harness 的配额是「一小桶」；「The most Neon for your buck is still Antigravity」。Google 博客写明试点持续到 2027 年 1 月 9 日，这份额度不影响 Antigravity、Gemini App 和 Google AI Studio 原有的用量。博客还列出可选用的模型：Gemini 4 Neon、Gemini 4 Carbon、Gemini 4 Hydrogen 和 Gemini 3.5 Flash-Lite。适用对象是个人 Google 账号（@gmail.com）上的个人 Ultra 订阅者和家庭方案管理员；试点期间，家庭组的其他成员、AI Pro、Plus，以及 Workspace 等不在范围内。连接只授予这些应用用 Ultra 套餐发起推理请求的权限，不开放 Gmail、Drive 或 API key。

Pi 作者 Armin Ronacher 发帖说 Pi 里已经可以登录 Google AI Ultra。OpenClaw 官方说 OpenClaw 12.6+ 可以直接使用 Google AI Ultra 订阅，并称获得 Google DeepMind 官方支持。Vercel 的 Guillermo Rauch 说很高兴和 Google AI 合作，把 Ultra 订阅带到 fx。Theo 转发 Logan 的帖子，只写了「Huge!」。

**为什么值得看**：订阅额度以前基本锁在 Google 自己的产品里。这次把它接到多家第三方编码 agent，而且单独给一份额度，改变的是「在哪个工具里用 Gemini」而不是模型本身。要注意限制：只是 30 天试点，第三方额度被官方称为一小桶，且目前主要面向个人 Ultra。

**原帖与资料**：[Google：在第三方编码 agent 中使用 Gemini](https://x.com/Google/status/2130825738446078054)
[Logan Kilpatrick：30 天试点，第三方额度是一小桶](https://x.com/OfficialLoganK/status/2130793015321215148)
[Armin Ronacher：Pi 支持 Google AI Ultra](https://x.com/mitsuhiko/status/2130793996465098873)
[OpenClaw：Google AI Ultra 进入 OpenClaw](https://x.com/openclaw/status/2130793311766233305)
[Guillermo Rauch：把 Ultra 订阅带到 fx](https://x.com/rauchg/status/2130797506183467454)
[Theo：Huge!](https://x.com/theo/status/2130819141535961220)
[Google 博客：Use your Google AI Ultra plan in eligible coding agents](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)

[![Google 博客配图：Google AI Ultra，在符合条件的编码 agent 中直接使用 Gemini 4，列出 OpenCode、Hermes Agent、OpenClaw、Amp、Pi、omp 和 fx](/images/twitter-hots/2026-12-10/01-google-ai-ultra.jpg)](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)

---

## 2. Linear：在 Orbit 发布 Workbench，一个给所有 agent 用的云端 IDE

Linear 在 Orbit 宣布「新的 Linear」：从客户反馈走到可工作的代码，再对照它要解决的问题做评审，都在 Linear 里完成。列出的能力包括：

- Workbench：给所有 agent 用的云端 IDE
- Linear Code：把修复交给云端 agent，并在实时预览里测试改动
- Review Agent：对照产品计划和过往决策审查 PR
- Signals：看客户卡在哪里、下一步值得修什么
- Autopilot：推进分流、项目和 PR，减少人工跟进
- Documents：把计划和决策放在它们所影响的工作旁边

Workbench 的产品页写明：可以带上 Linear Code、Codex、Cursor、Devin 或自己做的 agent；本地 agent 可以用你已经在付的订阅；会话在云端，桌面开始、手机查看、网页收尾；agent 启动时带上相关 issue 和项目；可以在运行中途给反馈，或在终端里接手；任何会话都可以打开实时预览。Linear 的 Jori Lallo 说，这是第一个把本地和云端 agent 放在一起、并带上评审的云端 agent 界面，在手机上跑这些 agent 很顺。

**为什么值得看**：项目管理工具开始直接承接「派活给编码 agent、看预览、做评审」这一段。它强调的是一个界面管多个 agent，而不是再做一个单一编码模型。

**原帖与资料**：[Linear：在 Orbit 发布新的 Linear](https://x.com/linear/status/2130790323647631450)
[Linear：Meet the Workbench](https://x.com/linear/status/2130802499007488290)
[Jori Lallo：Workbench 上线](https://x.com/jorilallo/status/2130785249458270620)
[Linear 产品页：Introducing the Workbench](https://linear.app/workbench)

[![根据 Linear 帖子整理的卡片：Orbit 上发布的新 Linear 与 Workbench](/images/twitter-hots/2026-12-10/02-linear-workbench.jpg)](https://x.com/linear/status/2130790323647631450)

---

## 3. Cursor：Fall 2026 Developer Habits Report，开发者从单线程提示转向同时指挥多个 agent

Cursor 官方账号 @build 发布 Fall 2026 Developer Habits Report。帖子说，开发者正从 single-threaded prompting 转向同时指挥多个 agent：35% 的开发者同时跑 2 个以上对话，云端 agent 的用量自 2025 年 11 月以来增长 70 倍以上。

配图标题是「Share of active agent users reaching peak overlapping conversations」。柱状图：全部活跃用户 100%；同时 2 个以上 34.5%；3 个以上 9.5%；4 个以上 3.4%；5 个以上 1.6%。帖子里的 35% 和图表的 34.5% 是同一组现象的两种写法，这里按帖子和图表分别记下。

同一串帖子的下一条补充：agent 主导的请求，持续超过 30 分钟的比例几乎是人类主导请求的两倍（2.7% 对 1.4%）；云端 agent 达到 100 次以上工具调用的可能性，是有人值守请求的 3.0 倍。

**为什么值得看**：这是 Cursor 用自己的产品数据描述使用方式的变化：不是单次对话变长那么简单，而是一个人同时开多个 agent，而且无人值守的云端任务更容易跑得更久、调用更多工具。这些比例来自 Cursor 的报告，不是全行业调查。

**原帖与资料**：[Cursor：Fall 2026 Developer Habits Report](https://x.com/build/status/2130758567326261450)
[Cursor：agent 主导的请求更容易超过 30 分钟](https://x.com/build/status/2130758574171398562)

[![Cursor 报告配图：活跃 agent 用户达到的峰值重叠对话，2 个以上同时进行为 34.5%](/images/twitter-hots/2026-12-10/03-cursor-habits.jpg)](https://x.com/build/status/2130758567326261450)

---

## 4. poteto：你选择的编程语言，是一种 agent harness

poteto 发帖说，他在尝试一种新的说法，描述软件工程师的工作如何变化，并问「does this resonate?」。他也因此在做一门新的编程语言：「the language you choose is a form of agent harness」。

配图是一张手绘分层图。从上到下：language designer、library maintainer、framework author，再往下是虚线框里的 product engineer 和 consumer with taste。右侧注释：软件工程师需要往上走到这些层，才能有更大的杠杆和影响；因为任何人都能构建，下面两层正在合并。

随后他补充，这套想法部分来自他对 AI 时代更有机会爆发的公司的看法：像 Roblox 这样的平台，自己做框架（Roblox Studio）、库（SDK）和语言（Luau），被 AI 赋能的用户可以在同一套体系里做游戏。

**为什么值得看**：讨论不再只停在「哪个编码 agent 更强」，而是把语言、框架和库本身看成约束和放大 agent 的 harness。这是作者的框架，不是一份产品发布。

**原帖与资料**：[poteto：语言是一种 agent harness](https://x.com/poteto/status/2130810986537885779)
[poteto：受到 Roblox 式平台的启发](https://x.com/poteto/status/2130814202428194898)

[![poteto 的分层图：从 language designer 到 consumer with taste，工程师需要向上移动以获得更大杠杆](/images/twitter-hots/2026-12-10/04-poteto-language.jpg)](https://x.com/poteto/status/2130810986537885779)

---

## 5. MiniMax Code：称在内部编码任务上比 Claude Code 少用 57% 的 raw tokens

MiniMax 发帖「Efficiency Is All You Need」，称 MiniMax Code 比 Claude Code 少用 57% 的 raw tokens，基准分数相差在 0.6 个百分点以内。研究从三个维度看 agent 效率：token 消耗、人的注意力、工作流复用。

配图写得更具体：在 230 个内部编码任务上，少用 57.1% raw tokens；条件是 8 个 harness、同一个 M4 checkpoint、单次运行。表格数字：MiniMax Code 每任务 20.68M tokens、基准分 57.59%；Claude Code 48.23M tokens、58.18%。图中还标了 Pi、Codex、OMP、OpenCode、DeepSeek Harness、Hermes。

线程里的补充说明他们如何降低 token：对工具名、描述和参数做 BM25 检索；工具 schema 按需加载；稳定的 prompt 前缀以便复用缓存；浏览器操作合并到一轮；页面快照压缩成每个可操作元素一行。

**为什么值得看**：比较的不只是模型分数，而是同一模型放进不同 harness 后的 token 成本。数字来自 MiniMax 自己的内部任务和图表，适合当作他们的效率主张来读。

**原帖与资料**：[MiniMax：Efficiency Is All You Need](https://x.com/MiniMax_AI/status/2130561610251149464)
[MiniMax：降低 token 的具体做法](https://x.com/MiniMax_AI/status/2130562277208420363)
[Ronny MiniMax：技术报告与 MiniMax Code 链接](https://x.com/Ronny_MiniMax/status/2130482999137575116)

[![MiniMax Code 效率图：230 个内部编码任务上，比 Claude Code 少用 57.1% raw tokens](/images/twitter-hots/2026-12-10/05-minimax-code.jpg)](https://x.com/MiniMax_AI/status/2130561610251149464)

---

## 6. Claude Code：PR 大约每 45 天翻倍，他们改的是「哪些改动还需要人来看」

ClaudeDevs 发帖：从 6 月到 10 月，Claude Code 和 Claude 的网页、桌面、移动应用合并的改动增加到 7 倍以上，回滚率下降约三分之二。他们写了一篇博客，说明如何决定哪些 PR 仍然需要人工评审，以及如何用一年的真实事故和回滚来检验这套判断。

博客标题是「Our PRs doubled every 45 days. Here's how code review kept up.」，标注发布于 2026 年 12 月 8 日。文中说，合并进这些仓库的每周改动在 23 周里增长超过 12 倍；PR 大约每 45 天翻倍。如果每个人工都要看每一个改动，人会成为上限。他们做了 Claude Approvals（beta）：一个确定性系统，对每个改动跑一组检查，并决定由谁批准。决定「是否需要额外的人」时，他们发现复杂的多向量决策树召回还行，但精确度差，会把太多安全改动标成问题；效果更好的是更简单的做法：描述系统、风险在哪里、修复成本高在哪里，再让分类器判断这次改动是否需要额外的人工输入。较低风险且信号全绿的改动，可以由一个人看过再合并，通常就是让 Claude 做这次改动的那个人；其他部分仍要求两个人。

**为什么值得看**：编码 agent 让 PR 变多之后，瓶颈往往在评审。这篇写的是 Anthropic 自己如何把「人必须看」收窄到一部分改动，并用回滚率观察质量有没有掉。博客日期是 12 月 8 日，X 上的介绍出现在本期覆盖的时间里。

**原帖与资料**：[ClaudeDevs：合并改动增至 7 倍以上，回滚率下降约三分之二](https://x.com/ClaudeDevs/status/2130803209757458886)
[Claude 博客：Our PRs doubled every 45 days](https://claude.dev/blog/our-prs-doubled-every-45-days/)

[![Claude 工程博客封面：Our PRs doubled every 45 days. Here's how code review kept up.](/images/twitter-hots/2026-12-10/06-claude-review.jpg)](https://claude.dev/blog/our-prs-doubled-every-45-days/)

---

## 7. Theo：GPT-6.2 不只是「差」，还会主动毁掉你的代码

Theo 发帖：「The GPT-6.2 models aren't just "bad", they will actively ruin your code. Neon can't keep you safe.」帖子附了一段视频，并引用了他自己 12 月 8 日（上海时间）的一条帖子。那条旧帖说：「又发生了。这次从 800 行变成 61,000 行，跑了两天多我都没发现。」

新帖本身没有在文字里展开模型具体改坏了什么。能直接核对的是这句判断，以及它引用的那次代码膨胀。

**为什么值得看**：这是对 GPT-6.2 写代码结果的强烈负面评价，而且拿 Neon 做对照，说 Neon 也挡不住。它是 Theo 的个人判断，引用的膨胀案例来自他两天前的帖子，不是一份基准测试。

**原帖与资料**：[Theo：GPT-6.2 会主动毁掉你的代码](https://x.com/theo/status/2130614981322477823)
[Theo：从 800 行变成 61,000 行](https://x.com/theo/status/2130066901783236650)

[![根据 Theo 帖子整理的卡片：GPT-6.2 不只是差，还会主动毁掉你的代码](/images/twitter-hots/2026-12-10/07-theo-gpt.jpg)](https://x.com/theo/status/2130614981322477823)

---

## 8. T3 Code：多窗口上线，一个线程可以打开不同 harness、不同电脑上的子线程

Theo 说他「妥协了」：T3 Code 现在支持多窗口，可以把任意线程弹出来单独盯着。需要在最新 nightly 的 labs 里打开。

另一条帖子里，他说还有很多要打磨，但「一个线程能打开不同线程，这些线程跑在不同 harness、不同电脑上，并且在一个地方保持连贯」，这种感觉很超现实。配图是一个叫「Multi-Model Greeting Sub Th…」的线程，下面挂着三个子线程：「Hi from GPT-6.2 Sol」「Hi from Opus 5.5」「Hi from Gemini 4 Neon」，分别落在不同机器和模型上。

这和昨天写到的 thread groups 是同一条产品线上的后续：昨天是 thread groups 进入 nightly，今天是多窗口，以及跨 harness、跨电脑的子线程演示。

**为什么值得看**：T3 Code 在把「同时管多个 agent」做成客户端能力：不只是开多个标签，而是一个父线程协调不同 harness 和不同机器上的子线程。多窗口目前在 nightly 的 labs 里。

**原帖与资料**：[Theo：T3 Code 支持多窗口](https://x.com/theo/status/2130564297822806081)
[Theo：一个线程打开不同 harness、不同电脑上的子线程](https://x.com/theo/status/2130555508671361505)

[![T3 Code 界面：线程列表与当前线程中的评审记录](/images/twitter-hots/2026-12-10/08-t3-code.jpg)](https://x.com/theo/status/2130564297822806081)

---

## 9. Factory：已有 AI 合作方套餐的个人开发者可以免费使用

Factory 发帖：对于已经拥有 AI 合作方套餐的个人开发者，Factory 免费。可以用 ChatGPT 或 Vercel 登录，用来：

- 把长时间运行的工作交出去，再审查 diff
- 用更少的 token 做更多事
- 用 skills、hooks 和集成定制工作流

**为什么值得看**：这是把 Factory 接到用户已经在付的 ChatGPT 或 Vercel 套餐上，降低单独再买一套编码 agent 的门槛。帖子没有说明哪些套餐算「AI partner plan」，也没有给出额度。

**原帖与资料**：[Factory：对已有 AI 合作方套餐的个人开发者免费](https://x.com/factory/status/2130710180958765405)

[![根据 Factory 帖子整理的卡片：已有 AI 合作方套餐的个人开发者可免费使用 Factory](/images/twitter-hots/2026-12-10/09-factory.jpg)](https://x.com/factory/status/2130710180958765405)

---

## 10. Devin：威胁扫描可以自动修复，并为严重问题开出 PR

Devin 官方账号发了一条「What's new in Devin」线程。第一条是威胁扫描的自动修复：Devin Security Swarm 里的威胁扫描现在会自动修复发现的问题。打开一条自动修复规则后，每个 Critical 或 High 级别的发现都会进入一个修复会话并生成 PR，不需要有人手动启动。

配图是 Threats 页面：顶部有一条 NSA 相关的威胁提示，列表里有 Mustache、React Router、nginx 等 CVE，状态包括 Open 和 Investigating，并有 Auto-triage 开关。

**为什么值得看**：安全扫描从「列出问题」走到「自动开修复 PR」。这是产品线程的第一条，互动不高，但它把 agent 用在了漏洞修复的闭环上。

**原帖与资料**：[Devin：威胁扫描自动修复](https://x.com/devindevelopers/status/2130804315791261710)

[![Devin Threats 页面：威胁列表、严重级别与 Auto-triage](/images/twitter-hots/2026-12-10/10-devin.jpg)](https://x.com/devindevelopers/status/2130804315791261710)
