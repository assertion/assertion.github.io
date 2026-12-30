---
layout: post
title: "AI Twitter 热点 · 2026-12-30"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Google, Gemini 4 Hydrogen, Gemini 4 Carbon, Hugging Face, Clem Delangue, T3 Code, Theo, App Store, Grok Bot, Grok Build, poteto, Anthropic, Claude Desktop, Addy Osmani, OpenCode, OpenAI, Codex, Tibo, Google Antigravity, MCP Apps, Agent Orchestration, Devin, Multica Projects, Notion, Warp, Perplexity, Aravind Srinivas, MiniMax M4, DeepSeek, 刘胜与, Manus
lang: zh
translation_key: ai-twitter-hots-2026-12-30
issue: 107
item_count: 10
headline: "Google Gemini 4 模型代码圣诞节失窃引 FBI 介入，T3 Code 陷 App Store 下架倒计时；Grok Build 多项目无 PR 协作与 Perplexity 4 万亿 Token 刷屏"
highlights:
  - label: "安全防线与平台围墙双双承压：Gemini 4 代码失窃，T3 Code 遭 App Store 警告"
    text: "Google 披露攻击者在圣诞节期间借员工凭据漏洞侵入云端测试环境，窃取 Gemini 4 Hydrogen 与 Carbon 模型代码并由 FBI 介入调查；另一边，T3 Code 因应用描述提及 Claude 触发审核拉锯，面临 24 小时下架风险，Anthropic 则由 Addy Osmani 再度公开发文致歉。"
  - label: "多 Agent 工程进入「工厂模式」：Grok Build 无 PR 直推，编排范式全面转向"
    text: "@poteto 晒出 3 个 Grok Build Project 协作架构——协调器、功能引擎与性能引擎经唯一 Merge Queue 直推 main 且不走 PR；Multica Projects 开启 beta，Devin、Notion 与 Warp 也从层级编排、共享知识库与自动化验证三个维度勾勒 2027 年工程形态。"
  - label: "Agent 算力与评测体系齐演进：Perplexity 破 4 万亿 Token，MiniMax M4 飙至 900 tok/s"
    text: "Perplexity 编程产品 Token 消耗单日再涨 33% 突破 4 万亿，MiniMax M4 在 GB300 NVL72 单会话跑出约 900 tok/s 并预告开源权重；DeepSeek 工程师刘胜与撰文反思 AI 设计计算核的冲击，Manus 则公开「单维度 Agent-as-a-Judge」多模型评测与路由方法论。"
products: [Google, Gemini 4, Hugging Face, T3 Code, Grok Build, Anthropic, Claude Desktop, OpenAI, Codex, Google Antigravity, Devin, Multica Projects, Notion, Warp, Perplexity, MiniMax M4, DeepSeek, Manus]
stats:
  - value: "4T"
    caption: "Perplexity 编程产品跨桌面端与 CLI 的总 Token 消耗量（单日环比再增 33%）"
  - value: "~900 tok/s"
    caption: "MiniMax M4 在 GB300 NVL72 上跑出的单会话单用户推理吞吐"
  - value: "24h"
    caption: "T3 Code 因应用描述提及 Claude 引发审核拉锯后，距离 App Store 下架期限的倒计时"
stat:
  value: "4T"
  caption: "Perplexity 编程产品跨桌面端与 CLI 的总 Token 消耗量（单日环比再增 33%）"
---

周三的 X 时间线被两条极具冲击力的主线主导：一条是前沿实验室与分发平台的信任与安全震荡——**Google** 证实圣诞节期间云端测试环境遭入侵、**Gemini 4 Hydrogen / Carbon** 代码被窃并引发 FBI 介入，**T3 Code** 在高速增长中突遭 App Store 24 小时下架倒计时，**Anthropic** 反欺诈指纹风波也迎来官方公开致歉；另一条则是软件工程范式的实质跃迁——**Grok Build** 多项目无 PR 直推 `main`、**Google Antigravity** 跨端四连更、**Perplexity** 单日再增 33% 冲破 4 万亿 Token，以及 **MiniMax M4**、**DeepSeek** 与 **Manus** 在高并发推理、底层计算核与多模型路由评测上的密集输出。

---

## 1. Google Gemini 4 Hydrogen 与 Carbon 代码圣诞节失窃、FBI 介入调查，开源阵营重申「模型集中即风险」

**Google** 安全工程副总裁 Heather Adkins 与 Google Cloud CISO Chris Betz 联合发布安全通告，证实 12 月 24 日至 25 日圣诞节期间，外部攻击者利用涉及员工凭据的漏洞侵入了一个托管 Gemini 模型的独立云端测试环境，并复制了两款已广泛发布模型——**Gemini 4 Hydrogen** 与 **Gemini 4 Carbon** 的版本代码。Google 表示已阻断访问，目前没有发现模型篡改、内部人员涉案，或客户数据、训练数据及未发布下一代模型受损的迹象，并已配合执法部门展开调查；《金融时报》随后报道 **FBI** 已介入调查。

事件在 X 迅速引发网络安全与开源路线的双重讨论。投资人 **Sarah Guo（@saranormous）** 直言，连向来以基础设施和安全见长的 Google 都在圣诞节失手并不得不向 SEC 提交 8-K 文件，说明传统网络安全先验假设已经失效；**@signulll** 则追问官方通告中「code」一词的准确边界——究竟只是模型实现代码，还是触及核心权重，二者风险量级截然不同。**Hugging Face** CEO **Clem Delangue（@ClementDelangue）** 借机重申开源立场：把超强能力高度集中在少数闭源实验室本身就是最危险的格局，因为权重终究会被窃取，唯有开源才能降低能力与权力的极端不对称。

**为什么值得看**：随着前沿模型成为国家级与商业级高价值目标，闭源实验室「靠围墙保安全」的假设正经受现实考验；这既会倒逼全行业收紧模型研发与测试环境的零信任边界，也在舆论层面为开源权重阵营提供了强有力的新论据。

**原帖与资料**：[Sarah Guo：评 Google 圣诞节 Gemini 代码失窃并提交 SEC 8-K 打破传统安全先验](https://x.com/saranormous/status/2137970470494564745)
[signüll：追问 Google 通告中「code」与模型权重的边界差异](https://x.com/signulll/status/2138007921112043748)
[Clem Delangue：前沿模型集中化极不安全，权重终将被盗，更需要开源生态](https://x.com/ClementDelangue/status/2137962226292031755)
[Hacker News：讨论 Google 披露攻击者复制 Gemini 4 Hydrogen 与 Carbon 代码](https://x.com/newsycombinator/status/2137919199796478173)
[Financial Times：报道 FBI 介入调查 Google 前沿 AI 模型失窃案](https://x.com/FT/status/2137997383917080877)

[![Sarah Guo 分享 Google 披露 Gemini 4 测试环境遭入侵与 SEC 8-K 详情](/images/twitter-hots/2026-12-30/01-gemini-code-theft.jpg)](https://x.com/saranormous/status/2137970470494564745)

---

## 2. T3 Code 遭遇 App Store 24 小时下架倒计时危机，同步打通 Grok Bot MCP 并引爆「告别 SSH 控 Agent」论战

**T3 Code** 创始人 **Theo（@theo）** 发文告警，称 T3 Code 可能在 24 小时内被苹果从 App Store 下架。起因是应用描述中提及了 Claude：苹果于 12 月 23 日发出标记并给出 7 天整改期限，团队在 1 小时内即按要求修改完毕，但苹果审核方拖延超过 5 天才复审，不仅拒绝发布更新，还在确认商标问题已修复后又抛出两项源于对应用误解的新问题；即便团队 10 分钟内补交了视频说明，倒计时仍在逼近。

产品与工程层面，T3 Code 过去一天同样动作频频：Theo 演示了在 **Grok Bot** 中通过 `cmd+k "mcp"` 四步接入 T3 Code 及既有订阅的流程；发布 22 分钟长视频并辅以航班弱网实测，直指通过 SSH 远程操控终端 Agent 时按键延迟动辄超过 3 秒、远不如原生客户端流畅，引发开发者关于 SSH 与专用控制面的激烈争论；同时还正面回击了「T3 Code 比原生 Codex 浪费 Token」的质疑（指出对方样本中原生 Codex 单任务约 10k Token、T3 Code 约 11k Token），并晒出 T3 Code 登上 **TypeScript** 官方发布素材的时刻。

**为什么值得看**：移动端遥控本地与云端编程 Agent 正在成为高频刚需，但 App Store 对竞品商标提及与漫长复审周期的硬摩擦，暴露出独立 AI 开发者工具在移动分发渠道上的脆弱性；与此同时，「专用多 Agent 控制面 vs 传统 SSH 终端」的体验分水岭也越来越清晰。

**原帖与资料**：[Theo：T3 Code 因描述提及 Claude 陷 App Store 24 小时下架倒计时](https://x.com/theo/status/2138016006954193180)
[Theo：演示在 Grok Bot 中四步通过 MCP 接入 T3 Code 与既有订阅](https://x.com/theo/status/2137803098911539676)
[Theo：发布 22 分钟视频剖析为什么不该再靠 SSH 远程操控编程 Agent](https://x.com/theo/status/2138014122327544253)
[Theo：航班弱网实测对比 T3 Code 与 SSH 跑 Claude Code 的按键延迟](https://x.com/theo/status/2138076332819161459)
[Theo：回应 T3 Code 相对原生 Codex 额外 Token 开销质疑](https://x.com/theo/status/2137815821040943262)
[Theo：T3 Code 出现在 TypeScript 官方发布材料中](https://x.com/theo/status/2138027380623241645)

[![Theo 晒出苹果 App Store 审核通知与 24 小时下架预警](/images/twitter-hots/2026-12-30/02-t3-code-appstore.jpg)](https://x.com/theo/status/2138016006954193180)

---

## 3. @poteto 晒出 Grok Build 多人多 Project 自治工程战报：少写非结构化 Skill，靠强机制约束与极致「左移」

工程师 **@poteto** 公开了新项目完全托管在 **Grok Build** 上的工程架构与统计数据，成为当天 AI 工程实践区热度最高的分享。她介绍，整个项目由 3 个协同运转的 Grok Build Project 组成：她本人深度参与主 **Coordinator**（负责策略、分诊与审计），由它统筹另外两个子 Project——**Feature Engine**（核心构建与修复）和她戏称为「Perf Demon」的 **Performance Engine**（专攻构建与运行时速度），另有 4 名人类协作者共同在多人 Project 中实时配合。

最引发共鸣的是她的工程哲学：这套多 Agent 流水线完全不走传统 PR 流程，所有变更经由唯一的 **Merge Queue**（单写者、单批不超过 3 项、核心变更单独合并）直接进入 `main` 分支且不保留 merge commit；同时她刻意减少非结构化提示词与 Skill 文本的堆砌，转而依靠大量确定性的**机械式门禁约束（mechanical enforcement）**与极致的**测试左移（extreme Shift Lefts）**来保证代码质量。

**为什么值得看**：当团队从「单人带一个 Agent 提 PR」演进到「多人共享多个自治 Project 并行合码」，瓶颈早已不是让模型多读几段 Prompt，而是如何用自动化门禁、队列串行化与极致左移验证替代人工 Code Review。

**原帖与资料**：[poteto：分享 Grok Build 3 个多人协作 Project 无 PR 直推 main 的工程架构与统计](https://x.com/poteto/status/2137749795133354178)

[![poteto 展示 3 个 Grok Build Project 经 Merge Queue 直推 main 的协作架构图](/images/twitter-hots/2026-12-30/03-grok-build-poteto.jpg)](https://x.com/poteto/status/2137749795133354178)

---

## 4. Anthropic 反欺诈指纹风波后续：Addy Osmani 公开致歉，OpenCode 创始人 Dax 质疑安全审查与封号风险

继前一日宣布紧急停测并删数后，**Anthropic** 团队的 **Addy Osmani（@addyosmani）** 再次发布个人长文向开发者社区郑重致歉。他坦承，**Claude** 桌面应用中的系统指纹检测本应做到高透明度，且实际发版的代码权限范围远超所需，「无论出于什么理由，这都完全不可接受」。他明确回应了社区对「怎么发出去的」追问：发版决策由人类做出，这次变更本不该以这种方式上线，目前面向所有用户的测试已彻底关闭，团队正在强化发版前审查机制，并把在新年赢回开发者信任列为头号任务。《金融时报》也跟进报道了 Anthropic 在「间谍软件」指控下撤回隐藏测试一事。

风波也进一步外溢到整个生态对平台权力的担忧。**OpenCode** 联合创始人 **Dax（@thdxr）** 发帖直言，虽然自己已较少使用 Claude，但不禁开始思考：当一家公司持有高度极端的安全观、习惯把一切拔高到「灭绝级威胁」叙事时，自己作为生态里的竞争者或异见者，是否随时可能被单方面吊销访问权限？这番表态迅速引起大量独立工具开发者共鸣。

**为什么值得看**：技术事故本身可以通过撤回代码和加强审核收尾，但一旦开发者群体开始普遍担忧「黑盒客户端权限」与「单一厂商随时断供」，多模型兼容与可替换的开放 Harness 就会从加分项变成刚性保险。

**原帖与资料**：[Addy Osmani：就 Claude 应用系统指纹检测风波发布公开致歉与整改承诺](https://x.com/addyosmani/status/2137782466043654191)
[Dax（@thdxr）：质疑 Anthropic 的安全立场是否会演变为对异见者的访问吊销](https://x.com/thdxr/status/2137983842539417993)
[Financial Times：报道 Anthropic 在间谍软件质疑下关停隐藏反欺诈测试](https://x.com/FT/status/2137974804682535180)

[![Addy Osmani 就 Claude 应用系统指纹检测风波公开发文致歉](/images/twitter-hots/2026-12-30/04-anthropic-apology-card.jpg)](https://x.com/addyosmani/status/2137782466043654191)

---

## 5. OpenAI Codex 年末需求大征集与额度节奏互动，社区热议「无 Xcode 浏览器 iOS 运行时」与苹果分发壁垒

年末最后两天，**OpenAI Codex** 负责人 **Tibo（@thsottiaux）** 连续抛出两条高互动短帖：先是面向开发者公开征集「明年开工最该优先改进什么、哪些流程还太复杂或不够顺手」，随后又发出一句意味深长的「什么时候是好时机？」，引发评论区对新一轮额度重置与新年首波更新的集体许愿。

与此同时，前一日 **Codex Cloud** 上线手机端直出 iOS 应用预览的余温持续发酵。开发者 **@trq212** 拆解指出，这套体验之所以能完全绕开 Xcode，核心在于浏览器端运行了一套 iOS 兼容运行时，技术实现相当惊人；而 **Theo（@theo）** 则用一段辛辣对话点出当下 AI 造 App 的最大讽刺：用 AI 花 1.5 小时、约 30 美元 Token 就能把酝酿数月的大型游戏做出来，可真想让朋友装到 iPhone 上，却立刻撞上苹果每年 100 美元开发者账号、3 天起步权限等待、长达一个月的上架审核，以及「你用的是 Windows，手边有 Mac 吗？」的生态高墙。

**为什么值得看**：AI 已经把「写完一个应用」的边际成本压缩到小时级和几十美元，真正的瓶颈正在从编码实现迁移到操作系统的签名、编译与商店分发制度；谁能先把云端运行时与分发体验打通，谁就能释放最大规模的个人软件创造力。

**原帖与资料**：[Tibo：向社区征集 OpenAI Codex 2027 年首波最优先改进清单](https://x.com/thsottiaux/status/2137980066672112019)
[Tibo：互动预热「什么时候是好时机？」](https://x.com/thsottiaux/status/2138064766333804799)
[trq212：点出 Codex Cloud 手机做 iOS 应用背后采用浏览器端 iOS 兼容运行时](https://x.com/trq212/status/2137766204886409402)
[Theo：调侃 1.5 小时 $30 Token 造出游戏却卡死在苹果开发者门槛与审核周期](https://x.com/theo/status/2137744405453037792)

[![Tibo 公开征集 OpenAI Codex 2027 年首波改进需求](/images/twitter-hots/2026-12-30/05-codex-2027-card.jpg)](https://x.com/thsottiaux/status/2137980066672112019)

---

## 6. Google Antigravity 跨 Web 与桌面端上线四项更新：远程文件预览、Web 会话分叉、交互式 MCP 应用与跨端插件同步

**Google Antigravity（@antigravity）** 宣布面向 Web 端与最新桌面客户端同步推出四项核心功能更新，现已向个人 Google 账号开放，其中增强文件预览器也已同步覆盖 Workspace 与 Enterprise 计划：

1. **桌面端增强文件预览器（Enhanced File Viewer）**：原本在 Web 端远程 Agent 中的富媒体侧边栏预览正式登陆桌面应用，支持 HTML、图表、表格、Markdown、Notebook 以及图片/SVG 的即时检视。
2. **Web 端远程会话分叉（Fork in New Sandbox）**：在浏览器中可一键将正在运行的远程会话分叉到全新沙盒副本，完整保留当前代码与文件状态，让两个 Agent 并行探索不同思路。
3. **远程 Web 对话内置交互式 MCP Apps**：连接 MCP 插件后不再只能看原始 JSON 或纯文本返回，可直接在浏览器聊天窗与侧边栏操作实时仪表盘、预览界面和工具 UI。
4. **桌面与 Web 跨端插件同步**：Marketplace 插件只需安装并登录一次即可双端同步，且包含 hooks 的同步插件会在桌面端激活前暂停等待本地审核。

**为什么值得看**：从「会话分叉并行试错」到「MCP 从纯文本升级为交互式 UI」，再到「带 Hook 插件的本地安全审核」，Antigravity 正在把云端沙盒与本地 IDE 之间的断层补齐，代表了新一代 Agent 开发环境向富交互与多分支协作演进的清晰方向。

**原帖与资料**：[Google Antigravity：总览 Web 与桌面端同步上线的四项新能力](https://x.com/antigravity/status/2138005673271075090)
[Google Antigravity 1/：桌面端增强文件预览器支持 HTML、图表与 Notebook](https://x.com/antigravity/status/2138005702023004354)
[Google Antigravity 2/：Web 端「Fork in New Sandbox」支持远程会话分叉并行](https://x.com/antigravity/status/2138005729738993972)
[Google Antigravity 3/：远程 Web 对话原生支持交互式 MCP Apps 仪表盘与工具 UI](https://x.com/antigravity/status/2138005733710938573)
[Google Antigravity 4/：桌面与 Web 跨端插件同步及 Hook 本地安全确认](https://x.com/antigravity/status/2138005739515846728)

[![Google Antigravity 跨 Web 与桌面端四项核心更新总览](/images/twitter-hots/2026-12-30/06-antigravity-updates.jpg)](https://x.com/antigravity/status/2138005673271075090)

---

## 7. 2027 软件工程 Agent 编排范式大讨论：层级式总控、Multica Projects Beta、Notion 共享知识层与 Warp「工厂工程」

迈向 2027 年前夕，多家 AI 工程产品负责人围绕「多 Agent 软件工程到底该怎么编排」给出了高度趋同的路线图。**Nader Dabit（@dabit3）** 梳理出 15 条高杠杆 Agent 编排架构原则，涵盖主动式顶层总控与递归委派、按需弹性的 VM/GPU 算力、模型无关与「旗舰主控 + 性价比副手」分层搭配、独立身份与预算边界、持续复利的共享记忆、浏览器/模拟器闭环验证、同级 Agent 横向协作以及近乎零运维的开箱即用体验，并同步放出 **Devin** 2026 年度能力全景演示（覆盖 Devin Bots、云端 iOS/Android 模拟器、Memory & Dreaming 与安全红队扫描）。

同一天，**@jiayuan_jy** 正式发布 **Multica Projects (beta)**，提出与「以 Bot 为中心」截然不同的「以项目为中心」协作模型——每个 Project 配备一位 Lead Agent 负责拆解目标与推进进度，上下文与任务天然沉淀在团队共享空间里；**Notion（@NotionHQ）** 用一句「写一次，让所有 Agent 都能读」精准点出共享文档作为跨 Agent 统一知识层的价值；**Warp** CEO **Zach Lloyd（@zachlloydtweets）** 则强调软件工程已进入「工厂工程（factory engineering）」阶段，重心不再是手把手带单个 Agent 写 PR，而是构建包含属性测试、形式化验证与 Agentic QA 的自动化验证体系。

**为什么值得看**：行业共识正在快速收敛：单兵作战的聊天框编程即将见顶，2027 年真正的竞争焦点是「项目级共享上下文 + 多模型层级调度 + 自动化验证闭环」构成的系统级工程底座。

**原帖与资料**：[Nader Dabit：总结迈向 2027 的软件工程最高杠杆 Agent 编排架构](https://x.com/dabit3/status/2137937637969125448)
[Nader Dabit：5 分钟全景演示 Devin 2026 年度全套新功能](https://x.com/dabit3/status/2138026150945337485)
[jiayuan_jy：正式发布「以项目为中心」的 Multica Projects (beta)](https://x.com/jiayuan_jy/status/2137881101792387276)
[Notion：提出共享知识库作为多 Agent 统一阅读层](https://x.com/NotionHQ/status/2137751048836252108)
[Zach Lloyd：阐述「工厂工程」——软件工程已从驱动单个 Agent 转向构建 Agent 系统](https://x.com/zachlloydtweets/status/2137958027474948460)
[Zach Lloyd：推荐属性测试、形式化验证与 Agentic QA 等 Agent 验证方法](https://x.com/zachlloydtweets/status/2138010931678339208)

[![Nader Dabit 绘制的 2027 软件工程多 Agent 层级编排架构图](/images/twitter-hots/2026-12-30/07-agent-orchestration.jpg)](https://x.com/dabit3/status/2137937637969125448)

---

## 8. Perplexity 编程 Token 单日再涨 33% 冲破 4 万亿，Aravind Srinivas 预言迈向「千万亿」时代

就在前一日突破 3 万亿 Token 后，**Perplexity** CEO **Aravind Srinivas（@AravSrinivas）** 再度更新战报：Perplexity 原生桌面端与 CLI 编程产品的总 Token 消耗量已冲破 **4 万亿（4T）**，单日环比增速高达 **33%**，支持开发者自由调用各类前沿闭源与开源权重模型。

Aravind 随后晒出 Token 构成图并强调「数字会说话」：Perplexity 平台上的绝大多数 Token 消耗已来自自主运行的 Agent，且随着企业通过 **Perplexity Teammates** 部署越来越多常驻型 Agent，这一占比还将继续扩大。他更感慨，行业计量单位已经从万亿（trillions）跨入千万亿（quadrillions），接下来值得思考的是多久之后就要用百京（quintillions）来衡量。

**为什么值得看**：从 3T 到 4T 仅隔一天，直观印证了「常驻 Agent + 多模型 CLI/桌面端」对推理吞吐的指数级拉动；当 Token 消费主体从人类问答彻底切换为后台持久运行的 Agent 团队，云厂商与推理引擎的容量规划逻辑也将随之重写。

**原帖与资料**：[Aravind Srinivas：宣布 Perplexity 编程 Token 破 4 万亿、日环比增长 33%](https://x.com/AravSrinivas/status/2138001208426246513)
[Aravind Srinivas：晒出数据称平台绝大多数 Token 来自 Agent 与 Perplexity Teammates](https://x.com/AravSrinivas/status/2138040222042685441)
[Aravind Srinivas：感慨 Token 计量从万亿迈向千万亿时代](https://x.com/AravSrinivas/status/2137809436303622604)

[![Aravind Srinivas 分享 Perplexity 平台 Agent Token 占比数据图](/images/twitter-hots/2026-12-30/08-perplexity-4t-tokens.jpg)](https://x.com/AravSrinivas/status/2138040222042685441)

---

## 9. MiniMax M4 在 GB300 NVL72 跑出 ~900 tok/s 单会话吞吐，DeepSeek 工程师刘胜与年终长文谈 AI 设计计算核

国产模型与底层系统工程在过去 24 小时交出两份硬核信号。**MiniMax（@MiniMax__AI）** 公布 **MiniMax M4** 在 SemiAnalysis InferenceX 基准上的实测表现：在 **GB300 NVL72** 集群上，单会话单用户输出速度达到 **约 900 tok/s**；即便拉高到 **960 个并发会话**的高压场景，单用户仍能维持 **130+ tok/s** 的流畅吞吐。官方称该模型借助 **MSA2** 与 **MFlashKV** 架构专为高并发 Agent 负载打造，并明确预告「开源权重即将到来」，同时致谢 SemiAnalysis、SGLang 与 vLLM 团队完成联合基准测试。

另一边，一篇编译自 **DeepSeek** 研究员**刘胜与**（前北京大学未名超算队队长，2025 年 4 月加入 DeepSeek 并主导交付 DeepSeek V4.1 核心注意力计算核）年终随笔的文章登上 Hacker News 热门并在 X 引发热议。他在文中直面 AI 从「辅助写代码」跨越到「直接设计底层计算核（computing kernels）」的剧变——即便自己正亲手训练可能让这项顶尖专长过时的模型，仍坚持探讨开源与闭源路线之争、中美 AI 竞速以及工程师在新时代的身份定位。

**为什么值得看**：高并发下的极速推理（130+ tok/s @ 960 并发）正把多 Agent 并行编排的成本与延迟压进生产可用区间；而一线底层 Kernel 工程师对「AI 反噬自身最硬核护城河」的坦诚反思，也折射出整个系统软件行业正在经历的深层重塑。

**原帖与资料**：[MiniMax：公布 MiniMax M4 在 GB300 NVL72 跑出 ~900 tok/s 单会话吞吐并预告开源权重](https://x.com/MiniMax__AI/status/2137724823216517544)
[Hacker News：热议 DeepSeek 工程师刘胜与年终反思——AI 从辅助编码走向设计计算核](https://x.com/newsycombinator/status/2137768305880658100)

[![MiniMax 公布 MiniMax M4 在 GB300 NVL72 上的高并发推理实测数据](/images/twitter-hots/2026-12-30/09-minimax-m4-card.jpg)](https://x.com/MiniMax__AI/status/2137724823216517544)

---

## 10. Manus 公开多任务模型评估与路由方法论：拆解「单维度 Agent-as-a-Judge」为何优于 1–10 分综合打分

**Manus（@ManusAI）** 发布工程长文与配套图解，系统公开了其内部跨任务评估并动态路由不同模型的方法论。团队指出，外部公开榜单大多只测单轮问答、竞赛数学或有固定标准答案的算法题，根本无法反映真实 Agent 工作流中的多轮迭代、指令遵循与成品交付质量——擅长多轮改代码的模型未必能写出扎实的研究报告，强推理模型也可能把财务表格公式搞错，没有任何单一模型在所有任务上都稳居第一。

在具体评测设计上，Manus 明确否定了「让 LLM 给整份报告、PPT、表格或网站打一个 1–10 综合分」的偷懒做法，因为笼统总分会掩盖具体短板。取而代之的是将用户打开成品后的真实体验拆解为彼此独立的**单一维度指标**（如研究报告的事实可核查性、表格公式联动、网页双端流畅度），再交由 **Agent-as-a-Judge** 逐项回答窄问题，从而保证大规模自动评测的一致性与可复现性，并与脱敏聚合的生产交付数据和用户反馈持续对齐校验。

**为什么值得看**：随着多模型路由成为通用 Agent 产品的标配，真正拉开体验差距的不再是「接了多少个模型 API」，而是有没有一套能贴合最终交付物、与线上真实反馈闭环校准的评测体系；Manus 把这套工程实践摊开，对所有在做 Agent Harness 的团队都颇具参考价值。

**原帖与资料**：[Manus：公开内部跨任务模型评估与动态路由工程方法论](https://x.com/ManusAI/status/2137928338861961449)

[![Manus 公开跨任务模型评估与 Agent-as-a-Judge 评测体系图解](/images/twitter-hots/2026-12-30/10-manus-model-evals.jpg)](https://x.com/ManusAI/status/2137928338861961449)
