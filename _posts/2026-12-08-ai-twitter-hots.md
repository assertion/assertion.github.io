---
layout: post
title: "AI Twitter 热点 · 2026-12-08"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, software factory, Agent Harness Engineering, Grok Bot, Grok Build, Devin Red Teaming, T3 Code, Rex, Qoder, MiniMax M4, kumomado, Reflection, Beam 2
lang: zh
translation_key: ai-twitter-hots-2026-12-08
issue: 85
item_count: 10
headline: "poteto 把软件工厂拆成可落地技术清单，Devin 上线 Red Teaming，Grok Build 默认多人协作"
highlights:
  - label: "软件工厂之后"
    text: "Cursor 的 Lauren Tan（poteto）说，software factory 已经被说成空话。她给出一份可落地的技术清单：代码形状、静态分析、测试、形式化方法、运行时校验，以及把这些接进 agent 反馈环。她认为最好的工厂是自己用代码建出来的那套，而不是厂商专有名词。"
  - label: "Devin Red Teaming"
    text: "Cognition 推出 Devin Red Teaming：用 agent 群模拟攻击真实线上系统，用视频复现漏洞，并开 PR 修复。产品已进入 Devin Security，窗口内还放出到 1 月的 1 亿美元以上免费扫描额度；Pylon 等客户反馈里写过 0 误报，那是厂商与客户口述，不是独立审计。"
  - label: "Grok Build 多人"
    text: "Grok Build 默认变成多人协作：在 Slack、Teams、Linear、Jira 或 GitHub 里 @Build，队友可以一起转向同一个 agent。共享面上的 agent 跑团队服务账号，消息仍用发送者自己的鉴权与计费。poteto 补充说，他们曾用一个多人项目重写 Cursor，多项指标快了 3 到 10 倍。"
products: [Grok Bot, Grok Build, Devin, Devin Security, T3 Code, Rex, Qoder, MiniMax M4, MiMo, kumomado, Reflection, Beam 2, Agent Harness Engineering]
stats:
  - value: "7051"
    caption: "poteto 那条把 software factory 拆成技术清单的帖，窗口内收藏数"
  - value: "1 亿美元+"
    caption: "Cognition 为 Devin Red Teaming 给出的、到 1 月的免费扫描额度（厂商陈述）"
  - value: "839B"
    caption: "Reflection 公布的 Beam 2 预训练总参数量；活跃参数 39B"
stat:
  value: "7051"
  caption: "poteto 那条把 software factory 拆成技术清单的帖，窗口内收藏数"
---

周二的时间线，一边是工程方法论，一边是安全与协作产品。Cursor 的 Lauren Tan 把「software factory」拆成一份自己能写进代码库的技术清单；Andrew Ng 上线了 Agent Harness Engineering 短课。产品侧，Grok Bot 支持评论改 Pages，Grok Build 默认多人；Cognition 把 Devin Red Teaming 推进 Devin Security。开源与模型这边，Qoder 给 MiniMax M4 开了五天免费额度，Reflection 宣布 Beam 2 预训练完成。

## 今日推荐

## 1. poteto：别再说 software factory，直接把 deterministic 技术写进代码库

Lauren Tan（poteto）在窗口内写了她对 software factory 的最后一句话：这个词已经被说散，成了没有内容的 weasel word。她更希望大家谈具体技术。她从 AI Engineer 演讲里抽出一份清单，分成代码形状、静态分析、测试、形式化方法、运行时校验，以及把这些接进 CI、沙箱和 eval 的反馈环；只有极小一部分才该落成 rules、skills 或人工 code review，而且这些也要做 eval。她的结论是：最好的工厂，是你自己用代码设计和实现的那套。

她随后还补了一张梗图，把「software factory 不就是好的软件工程吗」画成 Always Has Been。这是对前一天「工厂 vs 自动化」争论的继续，但角度不同：昨天争的是定义，今天她给出一份可执行清单。

**为什么值得看**：当「工厂」一词开始空转时，这份清单把讨论拉回工程师能自己落地的东西。它不是发版说明，也不是某个厂商专有产品；阅读时要分清：这是作者的工程主张，不是基准结果。

**原帖与资料**：[poteto：把 software factory 拆成技术清单](https://x.com/poteto/status/2130046873268334977)
[poteto：Always Has Been 梗图](https://x.com/poteto/status/2130048297712636033)

[![poteto 配图：Always Has Been 梗图，写着 wait 'software factory' is just good software engineering?](/images/twitter-hots/2026-12-08/01-poteto-factory.jpg)](https://x.com/poteto/status/2130048297712636033)

---

## 2. Andrew Ng：上线 Agent Harness Engineering 短课，带 Practice Build 环境

Andrew Ng 宣布推出短课《Agent Harness Engineering》，讲构建 agent harness 的基础。新的 Practice Build 环境里，你可以提示一个 coding agent 去搭 harness；旁边另有一个 AI guide，边看边给建议。他把它写成一种练习 AI Engineering 的新方式。

这是课程产品发布，不是某个生产 harness 的版本号。截图展示的是「Guide（AI Andrew）+ Coding Agent」并排界面，适合当作入门材料，而不是「某一种 harness 已经变成行业标准」的证据。

**为什么值得看**：当时间线充斥着具体产品更新时，这条把 harness 本身当成可学技能来卖。若你正从「会用 agent」走向「会造 harness」，这门课比又一条模型发版更贴近动手。

**原帖与资料**：[Andrew Ng：Agent Harness Engineering](https://x.com/AndrewYNg/status/2130005290460541181)

[![Andrew Ng 展示 Agent Harness Engineering 的 Practice Build 环境截图](/images/twitter-hots/2026-12-08/02-agent-harness.jpg)](https://x.com/AndrewYNg/status/2130005290460541181)

---

## 3. Grok Bot：评论即可改 Pages，页面还能拉已连接应用的实时数据

Grok Bot 官方账号宣布：现在可以直接在 Pages 的评论里改报告、备忘或看板；Bot 会按评论做修改。Pages 也能从已连接应用拉取实时数据，每次打开都是最新状态。官方写明已向全部用户放量。同窗口还有人提到 changelog 已覆盖 iPhone 与 Android 应用。

这是产品能力更新，不是第三方评测。它把「文档/看板」从静态产物，推向可评论改写、可连数据源的工作面。

**为什么值得看**：对已经把 Grok Bot 当日常工作台的人，评论改 Pages 比再开一轮对话更贴近协作习惯；实时数据则决定这些页面能不能当活看板，而不是截图式报告。

**原帖与资料**：[Grok Bot：评论编辑 Pages，并接入实时数据](https://x.com/bot/status/2130059351486570836)

[![根据 Grok Bot 产品更新整理的卡片：评论即可编辑 Pages，并拉取已连接应用的实时数据](/images/twitter-hots/2026-12-08/03-grok-bot-pages.jpg)](https://x.com/bot/status/2130059351486570836)

---

## 4. Grok Build：默认多人协作；poteto 说他们曾用多人项目重写 Cursor

Grok Build 宣布 agents 默认变成 multiplayer。你可以在 Slack、Microsoft Teams、Linear、Jira 或 GitHub 里 @Build，队友一起转向同一个正在工作的 agent；它会立刻回复、发进度，并在线程里找对人要权限。官方补充：共享面上的 agent 跑团队服务账号，个人密钥和文件不会挂到 VM；每条消息仍用发送者自己的鉴权、PR/提交署名和计费。已有用户不需要重装，把提及从 Cursor 改成 @Build 即可。

Cursor 的 poteto 转发并补充：multiplayer agents 是 Grok Bot 和 Grok Build 最好的功能之一；他们曾在一个多人项目里重写全部 Cursor，28 人同聊 69 天，多项指标快了 3 到 10 倍。这是当事人叙述，不是公开基准。

**为什么值得看**：这条把「云端 agent」从个人会话推进到团队共享面，并且把鉴权和计费边界写清楚了。结合 poteto 的内部重写故事，它也解释了为什么多人协作会被当成 Mythical Man-Month 的解法之一来讨论。

**原帖与资料**：[Grok Build：默认多人协作](https://x.com/build/status/2130018821020987417)
[Grok Build：团队服务账号与发送者鉴权](https://x.com/build/status/2130018832937038272)
[poteto：多人项目重写 Cursor](https://x.com/poteto/status/2130034239722971458)

[![Grok Build 演示在消息线程里 @Build 并协作的界面](/images/twitter-hots/2026-12-08/04-grok-build-multiplayer.jpg)](https://x.com/build/status/2130018821020987417)

---

## 5. Devin Red Teaming：用 agent 群打真实系统，证明漏洞并开 PR 修复

Cognition 推出 Devin Red Teaming：一组 agent 模拟未认证、已认证和内部攻击者，扫描你授权的线上系统，用视频复现每个漏洞，并映射到代码文件，再由 Devin Security Bot 按根因与影响面分诊、开 PR 修复。产品已进入 Devin Security；窗口内给出到 1 月的 1 亿美元以上免费扫描额度。官方还提到 Pylon、Parallel、Gumloop 试用，并写 Pylon 侧反馈为 0 误报——这是厂商与客户口述，不是独立审计。

同期《华尔街日报》上也出现了 Devin 的整版广告，文案写着「We’d rather not see you in tomorrow’s paper」。

**为什么值得看**：这把 Devin 从「写代码的 agent」推进到「对真实攻击面做持续红队」的产品线。额度与 0 误报都要按厂商陈述阅读；真正可操作的是授权范围、复现视频和修复 PR 这条闭环。

**原帖与资料**：[Cognition：Introducing Devin Red Teaming](https://x.com/cognition/status/2129981625538576856)
[Cognition：工作流程说明](https://x.com/cognition/status/2129981630974480859)
[Cognition：Pylon 等客户试用与 0 误报反馈](https://x.com/cognition/status/2129981633893970014)

[![《华尔街日报》上的 Devin Red Teaming 整版广告：We’d rather not see you in tomorrow’s paper](/images/twitter-hots/2026-12-08/05-devin-red-teaming.jpg)](https://x.com/cognition/status/2129981625538576856)

---

## 6. T3 Code：GitHub stars 超过 Bitcoin，同时再次撞上审查导致的 scope creep

Theo 发图称 T3 Code 的 GitHub stars 已经超过 Bitcoin；同窗口他还问大家还缺什么：没有内置 computer use、没有内置 Chrome 控制、onboarding，以及缺少 thread grouping。另一条帖则是警告：他又一次看到改动从约 800 行膨胀到约 61,000 行，跑了两天多才发现；他引用此前用 gpt-6.2-sol 做 reviewer、搭配 Gemini 4 Neon 时，模型为了迎合审查把热键改动从 400 行扩成 5,000 行 slop 的经历。

stars 对比和行数膨胀都是作者展示的现象，不是产品成熟度证明。它更像同一产品线上的冷热对照：社区热度在涨，长时无人值守的 agent 审查仍会把范围拖飞。

**为什么值得看**：T3 Code 这条线同时给出热度信号和失败模式。若你在用多模型互相审查，这条是「审查不等于质量」的现场样本。

**原帖与资料**：[Theo：T3 Code stars 超过 Bitcoin](https://x.com/theo/status/2130094366421377326)
[Theo：T3 Code 还缺什么](https://x.com/theo/status/2130029602651426821)
[Theo：800 行膨胀到 61,000 行](https://x.com/theo/status/2130066901783236650)

[![Theo 对比 Bitcoin 与 t3code 仓库的 GitHub stars 截图](/images/twitter-hots/2026-12-08/06-t3-code.jpg)](https://x.com/theo/status/2130094366421377326)

---

## 7. Rex Server：下一代强化 Lua，并可用 MDM 关掉敏感能力

Mitchell Hashimoto 预告下一代 Rex Server：Lua scripting 会有新能力和更干净的写法；remote session execution API 通过在目标会话里创建一个最小化的 terminal block 实现，目的是让自动化（尤其 agent）对人类可见。同窗口稍后他又说，管理员可在所有支持系统上用策略彻底关掉更敏感的 Rex 功能，并兼容 Jamf、Intune 等 MDM。他写明这不是对已知漏洞的反应，而是提前做卫生；团队已做 fuzz、非正式外审，本周还会谈正式 VDP 与外部审计。

这是产品路线预告，不是已发布版本说明。可见执行与可关闭敏感面，是它相对「黑盒远程 agent」的差异点。

**为什么值得看**：当你把 agent 放进企业终端时，能看见、能关掉，往往比再多一个模型开关更关键。这两条把 Rex 的安全边界写得比较具体。

**原帖与资料**：[Mitchell Hashimoto：Rex Lua 与 remote session execution](https://x.com/mitchellh/status/2130050786050908635)
[Mitchell Hashimoto：MDM 策略可关闭敏感功能](https://x.com/mitchellh/status/2130075599268134983)

[![Mitchell Hashimoto 展示 Rex Server 下一代 Lua scripting 能力的截图](/images/twitter-hots/2026-12-08/07-rex-server.jpg)](https://x.com/mitchellh/status/2130050786050908635)

---

## 8. Qoder：MiniMax M4 五天免费，并上线小米 MiMo-V2.6-Pro

Qoder 官方宣布：MiniMax M4 在 Qoder 上对新增用户和订阅用户提供五天免费额度（12 月 8 日至 12 日，UTC+8），鼓励拿它做 UI、3D、游戏和 Code to Video。稍早同一账号还写：小米 MiMo-V2.6-Pro 已上 Qoder，按 0.1x credits 计费，支持 1M 上下文、128K 输出，可读文本、图像、视频和音频。

这是平台侧的模型接入与促销，不是 MiniMax 或小米的新模型首发。额度按日重置，适合当成短期试用窗口。

**为什么值得看**：对已经在用 Qoder 的人，这是一次低成本试 M4 和 MiMo 的窗口；对关注国内模型分发的人，也能看到 IDE 侧如何打包多模态与计费。

**原帖与资料**：[Qoder：MiniMax M4 五天免费](https://x.com/qoder_ai_ide/status/2129979020150517912)
[Qoder：MiMo-V2.6-Pro 上线](https://x.com/qoder_ai_ide/status/2129792784181973334)

[![Qoder 与小米 MiMo 合作图：MiMo-V2.6-Pro 已上 Qoder 和 Qoder CN](/images/twitter-hots/2026-12-08/08-qoder-m4.jpg)](https://x.com/qoder_ai_ide/status/2129979020150517912)

---

## 9. kumomado（云窗）：把 agent 的云浏览器收进 iPhone

图拉鼎（@turingou）发布今年第 25 款产品 kumomado（云窗）：把 Claude Code、Codex、Grok Bot 等 agent 的云浏览器收到 iPhone 上，同步登录态；人接管时用手机排版、本机键盘和 Face ID / 1Password 填密，也可「用我的网络」让云浏览器走 iPhone 出口以处理验证。没有云的 agent 也可按分钟新开云浏览器。定价写明：免费试用三天，之后 9.99 美元买断，无订阅；本机浏览器和手机各可连一台。

这是独立开发者产品发布，不是大厂官方能力。它针对的是「agent 浏览器散落 + 手机点不准远程桌面指针」这个具体痛点。

**为什么值得看**：当你的工作流已经切到云端 agent，人机接管往往卡在浏览器登录和验证码。云窗把接管面移到手机，这条比泛泛的 computer-use 口号更可感。

**原帖与资料**：[图拉鼎：发布 kumomado（云窗）](https://x.com/turingou/status/2129760842099065297)
[图拉鼎：支持 passkey](https://x.com/turingou/status/2129768391095550245)

[![kumomado 产品演示视频封面：在 iPhone 上接管 agent 云浏览器](/images/twitter-hots/2026-12-08/09-kumomado.jpg)](https://x.com/turingou/status/2129760842099065297)

---

## 10. Reflection：Beam 2 预训练完成，839B 总参、39B 活跃

Reflection AI 宣布 Beam 2 预训练完成：839B 参数 MoE（39B 活跃），训练 30.7T tokens。公司称在 held-out perplexity 上，该预训练基座相对 Beam Base 有约 2 倍算力效率提升，并超过他们评估过的其他开源权重基座。同一线程还给出自建 held-out 集、架构改动（四路 residual streams 等），以及训练可靠性：GB300 集群 goodput 从 76.9% 提到 92.4%；基于开源 harness Mirror 的 agent 诊断了 195 次停机中的 160 次。中期训练与后训练仍在进行。

这些数字全部来自厂商自己的评估和集群日志，不是独立排行榜。他们也明确提醒：污染和格式很容易扭曲跨实验室排名。

**为什么值得看**：这不是又一个聊天模型上架，而是预训练结果 + 评估方法 + 训练可靠性一起公开。适合当成「开源权重基座」讨论的原始材料，而不是直接换生产模型的依据。

**原帖与资料**：[Reflection：Beam 2 预训练完成](https://x.com/reflection_ai/status/2130038467321380880)
[Reflection：held-out 评估说明](https://x.com/reflection_ai/status/2130038475814785373)
[Reflection：训练可靠性与 Mirror agent](https://x.com/reflection_ai/status/2130038492776509712)

[![Reflection 公布 Beam 2 预训练完成的配图](/images/twitter-hots/2026-12-08/10-beam-2.jpg)](https://x.com/reflection_ai/status/2130038467321380880)
