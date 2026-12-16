---
layout: post
title: "AI Twitter 热点 · 2026-12-16"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Claude Code, voice, Anthropic, harness, Pi, OpenCode, Codex, Vals AI, Harness Bench, Factory, Workstreams, poteto, agents, Antigravity, Google Workspace, Anthropic Institute, agent teams, thread start latency, Theo, T3 Code, xQc, Twitch, vibe coding, evals, hill climbing, addyosmani
lang: zh
translation_key: ai-twitter-hots-2026-12-16
issue: 93
item_count: 10
headline: "Claude Code 支持语音对话；harness 对 coding agent 成本和成功率的影响被多组基准讨论；Factory 推出 Workstreams"
highlights:
  - label: "Claude Code 语音"
    text: "ClaudeDevs 宣布现在可以和 Claude Code 进行语音对话：按下声波按钮，说出你想构建或修改的内容，Claude 会出声回答，并把内容交给你的会话。该功能以 beta 形式面向 Pro、Max、Ultra 和 Team 套餐，支持桌面端和网页端。"
  - label: "harness 对比"
    text: "Vals AI 发布 Harness Bench，测试 harness 对 coding agent 得分和成本的影响；Pi 团队引用其中的成本对比，说 GPT-6.2 Sol 在 Pi 上每个任务花费 1.33 美元，在 OpenCode 上是 3.18 美元。dani_avila7 的测试和 LangChain 的 Deep Agents 对比也在讨论同一个问题。"
  - label: "Factory Workstreams"
    text: "Factory 推出 Workstreams：面向整个团队的多人云端 agent，可以连续数天、数周甚至数月朝着一个目标运行。dexhorthy 说，Workstreams 提供的是围绕结果组织 agent 的基础构件，而不是模仿人类角色的分工。"
products: [Claude Code, Pi, OpenCode, Codex, Antigravity, Factory, Workstreams, T3 Code, Deep Agents]
stats:
  - value: "20"
    caption: "0xaneri 从 poteto 直播中总结的使用 agent 的经验条数"
  - value: "500"
    caption: "Anthropic 所说自 2025 年底以来 AI agent 工作小时数增长的倍数"
  - value: "10"
    caption: "本期收录的讨论条数"
stat:
  value: "20"
  caption: "0xaneri 从 poteto 直播中总结的使用 agent 的经验条数"
---

周三的时间线，最受关注的产品更新是 Claude Code 的语音对话。ClaudeDevs 说，按下声波按钮，就可以说出你想构建或修改的内容，Claude 会出声回答，并把内容交给你的会话。

harness 成了另一条讨论线。Vals AI 发布 Harness Bench，测试 harness 对 coding agent 得分和成本的影响；Pi 团队两次引用相关基准，强调 Pi 在成本上的优势。dani_avila7 测试了工具故障下各 harness 的表现，LangChain 则把自己的 Deep Agents 与 Pi、Codex 和 Claude Code 做了对比。Factory 推出 Workstreams，让团队的云端 agent 长时间朝着一个目标运行。

工程实践方面，0xaneri 总结了 poteto 一场 4.5 小时直播中使用 agent 的 20 条经验。Antigravity 现在支持 Google Workspace 账号，此前它修复了后台磁盘写入过多的问题。Anthropic Institute 发报告说，自 2025 年底以来 Anthropic 内部 AI agent 的工作小时数增长了约 500 倍。Codex 团队的 charliermarsh 说，通过更智能的预热，Codex 新线程的启动延迟降低了约 75%。Theo 贴出聊天记录统计，回应自己在 xQc 直播聊天区刷屏推广 T3 Code 的指控，随后发帖说网上的氛围让他怀疑自己为什么还要坚持。trq212 发帖说，Twitch 上排名前二的直播都在 vibe coding。addyosmani 讲解了 eval、hill climbing，以及 Claude Code 如何帮助构建 eval。

## 今日推荐

## 1. Claude Code：可以用语音对话

ClaudeDevs 发帖：You can now have a voice conversation with Claude Code! 帖子说，按下声波按钮，就可以说出你想构建或修改的内容；Claude 会出声回答，并把内容交给你的会话。该功能以 beta 形式面向 Pro、Max、Ultra 和 Team 套餐，支持桌面端和网页端。

附带的视频演示了一次语音会话：用户说产品页感觉很慢，请 Claude 看一下；Claude 回答后读取文件、运行命令，找到原因是页面要等所有评论加载完才显示内容，并询问是否改为之后再加载评论。用户同意后，Claude 开始重新测量产品页。

addyosmani 转发了这条发布帖。回复里，有人把 Claude Code 的语音对话和前一天发布的 OpenAI Skydive 放在一起比较，认为这是两种不同的语音驱动 AI 的思路；也有人提到 xQc 上周在直播里对着 Claude Code 的 agent 喊话。

**为什么值得看**：语音对话让开发者可以用说话的方式描述要做的改动，并听到 Claude 的回答，这改变了和 Claude Code 交互的方式。演示视频展示了一次完整的来回：提出问题、Claude 查找原因、确认后再修改。

**原帖与资料**：[ClaudeDevs：Claude Code 支持语音对话](https://x.com/ClaudeDevs/status/2132951643415367772)
[addyosmani 转发 ClaudeDevs 的发布帖](https://x.com/addyosmani/status/2132955091825234259)

[![Claude Code 语音会话画面：用户说产品页很慢，Claude 回答找到原因是页面在等所有评论加载完，并询问是否之后再加载](/images/twitter-hots/2026-12-16/01-claude-code-voice.jpg)](https://x.com/ClaudeDevs/status/2132951643415367772)

---

## 2. harness 对比：同一个模型，不同 harness 的成本和成功率

Vals AI 发帖介绍 Harness Bench：How much does the harness actually matter for agents? 这个基准测试 harness 对 coding agent 得分和成本的影响。他们让 Claude Opus 5.5、GPT-6.2 Sol 和 Gemini 4 Neon 分别在三种 harness 上运行：Pi、OpenCode，以及模型自家的 harness（Claude Code、Codex 和 Antigravity）。结论是，得分变化不大，但有些 harness 明显降低了成本。这条帖子发布于 12 月 15 日上午，随后被 Pi 团队引用。

Pi 团队引用 Vals AI 的帖子说：“GPT-6.2 Sol cost $1.33 per task on Pi versus $3.18 on OpenCode at roughly equivalent scores. Claude Opus 5.5 cost $19.95 per task on Pi versus $26.29 on Claude Code, with a slightly higher score on Pi.”

更早一些，Pi 团队还引用了 dani_avila7 的测试：Do more with less. “pi was the cheapest and outperformed opencode, codex and Claude Code in both success rate and cost”。dani_avila7 的帖子比较了 fx、pi、opencode、codex 和 Claude Code 五个 harness。他通过放在模拟服务前面的 MCP 代理注入故障，确保每个 harness 收到完全相同的错误数据。在故障下的成功率和每个成功任务的成本分别是：fx 81%、0.39 美元；pi 76%、0.23 美元；opencode 74%、0.26 美元；codex 72%、0.28 美元；Claude Code 69%、0.33 美元。他说 fx 成功率最高，但也最贵；只有 fx 和 pi 位于 Pareto 前沿。

LangChain 也发帖说，他们把 Deep Agents 与 Pi、Codex 和 Claude Code 做了对比，发现与模型厂商自家的 harness 相比，Deep Agents 常常能以更低的成本取得相近的得分。hwchase17 补充说，测试用了四个数据集：Terminal Bench、Terminal Bench Science、Legal AI Benchmark 和 APEX Agents。yb2698 介绍了 Hugging Face 上的 harness-leaderboard：同一个模型、同样的 197 个任务，外面套上 20 种不同的 agent harness，DeepSeek V4.1 Flash 在一种 harness 下解决了其中 43%，在另一种下解决了 73%。

**为什么值得看**：这几组测试都在回答同一个问题：模型不变时，外面的 harness 会带来多大差别。Vals AI 的结论是得分差别不大、成本差别明显；dani_avila7 和 Hugging Face 的 harness-leaderboard 则显示，在工具故障或不同任务设置下，成功率也可能拉开差距。对同时使用多个 coding agent 的团队来说，harness 本身也值得单独比较。

**原帖与资料**：[Vals AI：发布 Harness Bench](https://x.com/ValsAI/status/2132641253888315603)
[Pi 团队：引用 Harness Bench 的成本对比](https://x.com/pidotdev/status/2132910288299254116)
[dani_avila7：故障注入下的 harness 对比](https://x.com/dani_avila7/status/2132714087033217431)
[Pi 团队：引用 dani_avila7 的测试](https://x.com/pidotdev/status/2132828027310543059)
[LangChain：Deep Agents 与 Pi、Codex、Claude Code 的对比](https://x.com/LangChain/status/2132898661306712098)
[hwchase17：四个测试数据集](https://x.com/hwchase17/status/2132899733375160542)
[yb2698：同一个模型、20 种 harness](https://x.com/yb2698/status/2132835919971676653)

[![Vals AI Harness Benchmark 图表：按 harness 比较得分与成本，包括 GPT-6.2 Sol、Gemini 4 Neon、Claude Opus 5.5 在 Pi、OpenCode 和厂商自家 harness 上的结果](/images/twitter-hots/2026-12-16/02-harness-benchmarks.jpg)](https://x.com/ValsAI/status/2132641253888315603)

---

## 3. Factory Workstreams：面向团队的多人云端 agent

Factory 发帖：Introducing Workstreams. Multiplayer cloud agents for your entire team that run continuously towards an outcome for days, weeks, and even months.

Factory 在后续帖子里说明了工作方式：团队设定一个目标，例如修复所有 CVE 或降低 AWS 花费；一个 orchestrator 规划任务并分配给云端 agent；任何团队成员都可以介入并调整方向；agent 之间共享上下文、skill、记忆和策略；Workstream 会随时间改进。另一条帖子说，可以从漏洞修复、迁移、自动研究等模板开始，也可以自己创建。

Factory 联合创始人兼 CEO Eno Reyes 引用发布帖说，未来的公司由一个大规模多人 AI 系统运行，它持续地定义、实现并优化业务各个环节的结果，Workstreams 是朝这个愿景迈出的第一步。dexhorthy 引用发布帖说，他喜欢 Workstreams 不去做模仿人类角色的分工，而是提供围绕结果组织 agent 的基础构件。他说，最近和很多软件负责人、开发者效率负责人聊过，大家反复提到两点：许多资深工程师在搭建个人的 software factory，并试图推广给团队；组织层面不认为全公司会只有一个 software factory，开发者效率团队的工作是提供构件，让每个团队都能搭出自己的系统。他认为 Workstreams 就是这样的构件，并说他们什么都用 Workstreams，多人协作功能甚至取代了他们过去很多用 Slack 做的事。

ausyao 引用发布帖说，他们的小组把一个 Workstream 当作 agentic PM 使用：它给新进来的 ticket 分类，记住每位工程师在做什么，再把 ticket 分配给合适的人或团队，这样开会时不用再逐条过 backlog。

**为什么值得看**：Workstreams 把 agent 的工作单位从单个任务扩展到持续数天到数月的目标，并让多个团队成员一起参与。dexhorthy 的评论把这件事放进了 software factory 的讨论里：团队需要的是可以组合的构件，而不是一套固定的分工。

**原帖与资料**：[Factory：介绍 Workstreams](https://x.com/factory/status/2132899014794490058)
[Factory：Workstreams 如何工作](https://x.com/factory/status/2132899026676973635)
[Factory：从模板开始](https://x.com/factory/status/2132899038559346825)
[Eno Reyes：未来公司的愿景](https://x.com/EnoReyes/status/2132900467776888879)
[dexhorthy：围绕结果组织 agent 的构件](https://x.com/dexhorthy/status/2132901437520924925)
[ausyao：把 Workstream 当作 agentic PM](https://x.com/ausyao/status/2132902874225283202)

[![Factory Workstreams 视频画面：任务列表中有等待处理的 Rollout plan，以及进行中的同步生产副本、验证数据完整性等任务](/images/twitter-hots/2026-12-16/03-factory-workstreams.jpg)](https://x.com/factory/status/2132899014794490058)

---

## 4. poteto 直播回顾：使用 agent 的 20 条经验

0xaneri 发帖：Last night, @poteto's 4.5-hour stream was a masterclass in building with agents. Here's a recap of the best learnings. 帖子列出 20 条：

1. 给 agent 起名字，并给每个 agent 分配一项工作
2. 把工作交给专门的 agent
3. 让它复述你说的话
4. 迷路了？问 agent 该用什么词
5. 向它提问，而不只是下命令
6. 但要让它先做调研，并自己选定默认方案
7. 派 agent 去做调研
8. 要求简短的版本
9. 不要什么都用 max mode
10. 把 swarm 留给可以并行的工作
11. 让它汇报进度
12. 和它做一次一对一，请它给出诚实的反馈
13. 给它做一次绩效评估
14. 试试 calm rage prompting
15. 限定反馈的范围，否则就换掉这个 agent
16. 提高要求
17. 让它给你做一个反馈按钮
18. 让 agent 做试玩测试
19. 一天结束时写一份交接说明
20. 使用 ElevenLabs

poteto 转发了这条回顾。

**为什么值得看**：这 20 条经验大多是和 agent 沟通、分工和验收的具体做法，例如让 agent 复述需求、要求简短回答、一天结束时写交接说明。它们来自一场长时间的直播，按顺序列出来，方便对照自己的用法。

**原帖与资料**：[0xaneri：poteto 直播中使用 agent 的 20 条经验](https://x.com/0xaneri/status/2132897573266772327)
[poteto 转发这条回顾](https://x.com/poteto/status/2132903442490527817)

[![0xaneri 回顾视频画面：第 1 条「Name your agents and give each one a job」，左侧是 poteto 的直播画面，右侧是 agent 的工作界面](/images/twitter-hots/2026-12-16/04-poteto-stream-agent-learnings.jpg)](https://x.com/0xaneri/status/2132897573266772327)

---

## 5. Antigravity：支持 Google Workspace 账号，并修复后台磁盘写入

Antigravity 官方账号发帖：Google Antigravity is now available for @GoogleWorkspace accounts, across the Antigravity app, CLI, and supported IDE extensions. 帖子说，管理员可以选择 Gemini Team 套餐来获得按用户计算的额度，或者充值预付费额度按量付费。他们也知道大家一直在等这个功能，并说很快会推出更多面向多用户组织的功能。

Antigravity 团队的 _mohansolo 发帖说，从今天起 Google Workspace 账号使用 Antigravity 不再需要配置 Google Cloud，管理员几分钟就能让团队用上。Google 的 Logan Kilpatrick 发帖说，现在可以通过 Google Workspace 账号注册 Antigravity 付费套餐，也为之前使用时遇到的不便道歉。

同一天早些时候，_mohansolo 发帖：Cut a release today (2.41.0) that fixes excessive background disk writes. Thanks for catching this! 他引用的是 NullNekoAI 12 月 13 日的帖子，后者说 2.36/2.37 版本中大量写入 SSD 的问题在 2.40.0 中仍然存在。

**为什么值得看**：Workspace 账号支持让使用 Google Workspace 的团队不用再配置 Google Cloud 就能使用 Antigravity。2.41.0 修复的后台磁盘写入问题，则关系到日常使用时对开发者硬盘的占用。

**原帖与资料**：[Antigravity：支持 Google Workspace 账号](https://x.com/antigravity/status/2132979003937968482)
[_mohansolo：Workspace 账号不再需要配置 Google Cloud](https://x.com/_mohansolo/status/2132978458607411581)
[Logan Kilpatrick：通过 Workspace 账号注册付费套餐](https://x.com/OfficialLoganK/status/2132981504137744639)
[_mohansolo：2.41.0 修复后台磁盘写入过多](https://x.com/_mohansolo/status/2132740550780686522)

[![Antigravity 宣传画面：Now available for Google Workspace，右侧是 Sign in to Antigravity 和 Continue with Google 按钮](/images/twitter-hots/2026-12-16/05-antigravity-workspace.jpg)](https://x.com/OfficialLoganK/status/2132981504137744639)

---

## 6. Anthropic Institute：agent 团队如何改变 Anthropic 的研究方式

Anthropic 发帖：New from the Anthropic Institute: How teams of agents are changing the nature of research at Anthropic. 帖子说，自 2025 年底以来，Anthropic 内部 AI agent 的工作小时数增长了约 500 倍。他们的中位数研究者同时和最多 10 个 agent 一起工作；38% 的 agent 在 100 个或更多 agent 组成的团队中工作。

Anthropic 说，agent 团队的扩展极大地改变了他们的研究工作：内部公开消息中有 99% 现在是写给 agent 或由 agent 写出的；通过增加同时处理一个任务的 agent 数量，他们常常能在困难的研究任务上取得进展。报告还初步介绍了 agent 团队可能如何以类似的方式改变科学发现，以及这些 agent 团队带来的安全和安保问题。

Anthropic 的 RLanceMartin 发帖：at Anthropic, there's been a 500x increase in the hours of agent work over the past year. 他附上的图表显示，以 2025 年秋季为基准，agent 工作小时数增长到 500 倍，其中在 10 个或更多 agent 组成的团队中的工作小时数增长到 330 倍，员工人数增长到 2.7 倍。AndrewCurran_ 引用 Anthropic 的帖子说：The invisible frontier.

**为什么值得看**：这份报告给出了 Anthropic 内部使用 agent 的具体数字，包括同时协作的 agent 数量和内部消息中与 agent 相关的比例。它把「同时使用多个 agent」从个人用法扩展到了研究团队的工作方式。

**原帖与资料**：[Anthropic：agent 团队如何改变研究方式](https://x.com/AnthropicAI/status/2132907661876142081)
[RLanceMartin：agent 工作小时数增长 500 倍](https://x.com/RLanceMartin/status/2132918539640258691)
[AndrewCurran_：The invisible frontier](https://x.com/AndrewCurran_/status/2132908620023206248)

[![RLanceMartin 分享的图表：以 2025 年秋季为基准，Anthropic 的 agent 工作小时数增长到 500 倍，团队形式的 agent 工作小时数增长到 330 倍，员工人数增长到 2.7 倍](/images/twitter-hots/2026-12-16/06-anthropic-agent-teams.jpg)](https://x.com/RLanceMartin/status/2132918539640258691)

---

## 7. Codex：新线程启动延迟降低约 75%

Codex 团队的 charliermarsh 发帖：We reduced thread start latency in Codex by ~75% (3.34s to 0.87s on macOS) via more intelligent prewarming. 他解释说，这里的启动延迟是指在新线程中按下回车，到发出第一个模型请求之间的时间。

附带的图表显示，macOS 上新线程启动延迟的中位数在 11 月到 12 月上旬大多在 2.5 秒到 3.3 秒之间，12 月 8 日前后标为 3.34 秒，之后迅速下降，到 12 月 15 日前后标为 0.87 秒。steipete 转发了这条帖子。

同一天，charliermarsh 还提醒，Codex for OSS 计划已在 9 月续期，并把可用名额翻倍到 10,000 个，包含六个月的 ChatGPT Pro。

**为什么值得看**：新线程启动的等待时间是每次开始新任务都会遇到的延迟。charliermarsh 给出了优化前后的具体数字，并说明改进来自更智能的预热。

**原帖与资料**：[charliermarsh：Codex 新线程启动延迟降低约 75%](https://x.com/charliermarsh/status/2132941377189110236)
[steipete 转发 charliermarsh 的帖子](https://x.com/steipete/status/2132983322712437069)
[charliermarsh：Codex for OSS 计划的提醒](https://x.com/charliermarsh/status/2132966720578953538)

[![Codex 新线程启动延迟中位数图表：12 月 8 日前后为 3.34 秒，随后下降，12 月 15 日前后为 0.87 秒](/images/twitter-hots/2026-12-16/07-codex-thread-start-latency.jpg)](https://x.com/charliermarsh/status/2132941377189110236)

---

## 8. Theo：对 T3 Code 争议的回应，和「怀疑自己为什么还要坚持」

围绕 xQc 直播中聊天区大量提到 T3 Code 的争议，Theo 在 12 月 15 日继续回应。他引用 aGim_asf 的帖子说：This goes really hard until you realize that T3 Code was mentioned by over 300 of his chatters before I even showed up. 他说，片段里 xQc 发火是在他最后一次提到 T3 Code 两天之后，而且是 xQc 的团队联系他，请他加入直播。Theo 说自己的消息不到所有 T3 Code 提及的 0.4%，xQc 显得不感兴趣后他就停了。

他附上的统计图显示，12 月 11 日的直播中共有 2,116 条提到 T3 的消息，其中 8 条来自 Theo；在 Theo 第一次提到 T3 之前，已有 302 个其他账号提到过。

随后 Theo 发帖：I'm not going to lie, the vibe on the site has me question why I even bother. 他说自己投入了大量时间、精力和金钱，做一个解决自己和朋友在构建产品时遇到的问题的开源方案，得到的却是不断的指责和骚扰。他说 T3 Code 做得越好，他受到的对待越差，并在最后为这段发泄道歉。

codewithantonio 引用这条帖子，回忆 Theo 从 2023 年起就一直支持和推荐他的作品，说他不明白 Theo 为什么每天都会受到攻击，并希望 Theo 知道他对别人产生了多少积极影响。Theo 也发帖说，他想找 5 位在旧金山的 T3 Code 用户，去看他们怎么工作并做一批修复，确保自己没有过度针对自己的使用习惯做优化。

**为什么值得看**：这场争论的起因是主播直播中的聊天区刷屏，但它也反映出开源工具作者在推广自己作品时面临的舆论压力。Theo 贴出的聊天记录统计，是他回应「刷屏」指控的依据；随后的发泄帖和开发者的回应，则显示了社区对这件事的不同看法。

**原帖与资料**：[Theo：回应 T3 Code 刷屏的指控](https://x.com/theo/status/2132725367463190838)
[Theo：怀疑自己为什么还要坚持](https://x.com/theo/status/2132728018254930356)
[codewithantonio：回忆 Theo 的支持](https://x.com/codewithantonio/status/2132861943215980638)
[Theo：想去看旧金山的 T3 Code 用户怎么工作](https://x.com/theo/status/2132712112728498456)

[![Theo 分享的统计图：xQc 12 月 11 日直播聊天中共有 2,116 条提到 T3 的消息，其中 8 条来自 Theo，在 Theo 第一次提到之前已有 302 个其他账号提到](/images/twitter-hots/2026-12-16/08-theo-t3-code-chat-logs.jpg)](https://x.com/theo/status/2132725367463190838)

---

## 9. trq212：Twitch 上排名前二的直播都在 vibe coding

trq212 发帖：The top two steams on Twitch are vibe coding（原帖如此拼写）。配图是 Twitch 上两个直播的截图：左边是 xQc 的直播，显示 50K viewers，画面中是一个 agent 对话界面；右边是 zackrawr 的直播，标题写着 UNBANNED VIBECODING，显示 44.9K viewers。

前几天，xQc 在直播里用 Codex 做游戏，聊天区推他去用 T3 Code，这件事在开发者社区引起了不少讨论。

**为什么值得看**：两位观看人数排在 Twitch 前列的主播同时在直播中用 AI 写代码，说明 vibe coding 已经进入了大众直播的视野。这也是前几天 xQc 直播引发开发者讨论的延续。

**原帖与资料**：[trq212：Twitch 前二的直播都在 vibe coding](https://x.com/trq212/status/2133000468104413515)

[![trq212 分享的 Twitch 截图：xQc 的直播显示 50K viewers，zackrawr 标题为 UNBANNED VIBECODING 的直播显示 44.9K viewers](/images/twitter-hots/2026-12-16/09-twitch-vibe-coding-streams.jpg)](https://x.com/trq212/status/2133000468104413515)

---

## 10. addyosmani：eval、hill climbing，以及 Claude Code 如何帮忙

addyosmani 发帖：What are evals, hill climbing and how can Claude Code help you with them? 他说，eval 就是一组真实的工作样本，加上对每个样本「成功」的定义。以代码审查为例，可以是 20 个已知有 bug 的 pull request，「成功」就是审查者有没有找出这些 bug。

他说，没有 eval 时，人们改一点 prompt，在几个例子上看看效果，再凭感觉判断改动好不好；有了 eval，就能看到改动是否真的带来改进、是否破坏了其他地方，还能让整个团队对成功的定义达成一致。他把 eval 比作记分板，hill climbing 则是改进它的方法：做一次改动，评估，变好就保留，变差就回退，如此反复。他还建议保留一些调优时不用的测试用例，如果只在调优用过的例子上变好，就不算真正的改进。

他介绍了 Claude Code 中的几个命令。如果你的应用使用 Claude API，可以在 Claude Code 中运行 /claude-api build-eval，它会在代码库里和你一起构建 eval，由你检查样本和评分方式；然后运行 /claude-api hillclimb，一次一个改动地改进应用，并保留一部分样本不用，以便发现过拟合。对于代码审查，/eval-builder 可以从代码库中曾经上线又被修复的 bug 构建 eval：它找出引入 bug 的 pull request，由你确认，然后在这些 pull request 上运行 /code-review，显示审查找出了什么、漏掉了什么，以及在没有已知 bug 的相似 PR 上有多吵。之后可以找一个它没发现的 bug，在 REVIEW.md 里为这类 bug 写一条规则，再运行 eval，看这条规则是否值得保留。

addyosmani 引用的是 ClaudeDevs 发布 /eval-builder 的帖子：We're making it easier to build your own code review evals. 这条发布帖发布于 12 月 15 日上午。BHolmesDev 引用同一条帖子说，不要止步于代码审查，而是要评估 agent 流程的每个环节，例如加入调研 agent 是否能让第一版代码更好，spec 是否能提高代码质量，以及 agent 能否评估风险、自动合并自己的工作。

**为什么值得看**：这篇帖子把 eval 和 hill climbing 讲成了一套可以照着做的流程，并对应到 Claude Code 中的具体命令。它的重点是用自己代码库里真实发生过的 bug 来评估审查效果，而不是凭感觉判断 prompt 改得好不好。

**原帖与资料**：[addyosmani：eval、hill climbing 和 Claude Code](https://x.com/addyosmani/status/2132929517748642068)
[ClaudeDevs：用 /eval-builder 构建代码审查 eval](https://x.com/ClaudeDevs/status/2132635379463537078)
[BHolmesDev：评估 agent 流程的每个环节](https://x.com/BHolmesDev/status/2132885209217470571)

[![根据 addyosmani 帖子整理的卡片：eval 是记分板，hill climbing 是改进它的方法；以及 /claude-api build-eval、/claude-api hillclimb 和 /eval-builder 三个命令](/images/twitter-hots/2026-12-16/10-evals-hill-climbing.jpg)](https://x.com/addyosmani/status/2132929517748642068)
