---
layout: post
title: "AI Twitter 热点 · 2026-12-29"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Anthropic, Claude Desktop, Addy Osmani, OpenAI, Codex Cloud, Tibo, Greg Brockman, poteto, Google Antigravity, Gemini 4 Neon, Kimi K3.2 Flash, Moonshot, T3 Code, Theo, Mistral, ACP, Pi Roam, Mario Zechner, Armin Ronacher, Perplexity, Aravind Srinivas, Manus, Persistent Mode, Reflection AI, Beam, vLLM, MOBIUS-1 Flash
lang: zh
translation_key: ai-twitter-hots-2026-12-29
issue: 106
item_count: 10
headline: "Claude Desktop 反欺诈检测风波致官方紧急下线删数，Codex Cloud 手机直出 iOS 实时预览；Kimi K3.2 Flash 上线 API，Perplexity 编程十天破 3 万亿 Token"
highlights:
  - label: "信任与生态摩擦升级：Claude Desktop 撤回设备检测，T3 Code 批量关闭 Mistral 工单"
    text: "Anthropic 承认在 12 月 15–27 日面向不到 10% 的 Claude Desktop 个人账号测试反欺诈设备检测并紧急关停删数；另一边，T3 Code 突破百万用户的同时，Theo 因 ACP 协议适配与社区绕过方案争议，直接让模型批量关闭仓库内全部 Mistral 相关 Issue 与 PR。"
  - label: "移动端造 App 与长时自治：Codex Cloud 手机做 iOS，Manus 上线夜间持久模式"
    text: "OpenAI 推出 Codex Cloud 手机端直接生成并实时预览 iPhone App 的能力，Greg Brockman 零 Xcode 经验造出人生首个 iOS 应用；Manus 发布 Persistent Mode 主打夜间持续构建、测试与迭代，@poteto 分享的 3 个项目级 Skill 也引发自治工程方法论热议。"
  - label: "假期算力与低成本推理齐飙：Perplexity 十天 3 万亿 Token，Kimi 与开源推理再降门槛"
    text: "Perplexity 编程工具上线 10 天跨桌面与 CLI 突破 3 万亿 Token，Google Antigravity 再度全员重置 Gemini 额度；Kimi K3.2 Flash 以 1M 上下文与 $0.30/MTok 定价登陆 API，Pi Roam 插件破 1,300 个，Reflection AI Beam 与 MOBIUS-1 Flash 在开源长上下文与决策推理上同步提速。"
products: [Anthropic, Claude Desktop, OpenAI, Codex Cloud, Google Antigravity, Gemini 4 Neon, Kimi K3.2 Flash, T3 Code, Mistral, Pi Roam, Perplexity, Manus, Reflection AI Beam, vLLM, MOBIUS-1 Flash]
stats:
  - value: "3T"
    caption: "Perplexity 编程产品（Mac/Windows 桌面端与 CLI）上线 10 天内消耗的总 Token 量"
  - value: "1,300+"
    caption: "Pi Roam 社区目前已涌现的第三方插件数量"
  - value: "$0.30/MTok"
    caption: "Kimi K3.2 Flash API 的 1M 上下文输入单价（缓存命中低至 $0.006/MTok）"
stat:
  value: "3T"
  caption: "Perplexity 编程产品（Mac/Windows 桌面端与 CLI）上线 10 天内消耗的总 Token 量"
---

周二的 X 时间线呈现出罕见的双轨张力：一轨是产品信任与生态摩擦的集中爆发——**Anthropic** 因 **Claude Desktop** 隐藏反欺诈设备检测引发轩然大波并紧急撤回删数，**T3 Code** 在迈过百万用户门槛之际公开与 **Mistral** 的 ACP 适配决裂；另一轨则是编程 Agent 能力与推理效率的持续狂飙——**OpenAI Codex Cloud** 把 iPhone App 开发搬进手机对话与实时预览，**Google Antigravity** 与 **Codex** 继续年末额度大放送，**Perplexity** 十天跑出 3 万亿 Token，**Kimi K3.2 Flash**、**Pi Roam**、**Manus** 与开源推理生态也密集交出新进展。

---

## 1. Claude Desktop 反欺诈设备检测引爆隐私争议，Anthropic 紧急停测、删数并移码

围绕 **Claude Desktop** 客户端内嵌加密反欺诈模块的逆向分析在 X 与 Hacker News 迅速发酵，引发开发者社区对本地设备隐私与桌面客户端透明度的强烈质疑。面对舆论压力，**Addy Osmani（@addyosmani）** 发布正式更新并附上官方说明页，宣布全面结束该项测试、删除已采集数据，并通过客户端更新彻底移除相关代码。

据官方披露，该测试运行于 12 月 15 日至 27 日，原本用于识别批量养号与倒卖账号行为，覆盖不到 10% 的 Claude Desktop 个人版（Free / Pro / Max / Ultra）用户，未涉及 Team、Enterprise、API 或终端版 **Claude Code**。Anthropic 坦言，尽管本意仅是采集有限的反滥用信号，但实际加入客户端的代码权限范围超出了测试所需，可能触及并未计划采集的数据，并承诺未来开展类似测试时会提高透明度。社区里，**Pietro Schirano（@skirano）** 与 **swyx（@swyx）** 也顺势复盘了 Anthropic 近期的口碑波动。

**为什么值得看**：随着编程工具从浏览器走向具备本机全权限的桌面端与常驻 Agent，开发者对「黑盒遥测」与「反欺诈越界」的容忍度极低；信任赤字一旦形成，往往比模型评测分数更容易动摇主力工具选择。

**原帖与资料**：[Addy Osmani：发布 Claude Desktop 反欺诈设备检测正式更新与官方撤回说明](https://x.com/addyosmani/status/2137717905844519226)
[Hacker News：讨论 Anthropic 工程师确认 Claude Desktop 内置反欺诈模块](https://x.com/newsycombinator/status/2137398505824194850)
[Pietro Schirano：复盘过去一周 Anthropic 面临的信任风波](https://x.com/skirano/status/2137578976478458326)
[swyx：对比 Anthropic 2025 与 2026 年的社区口碑转向](https://x.com/swyx/status/2137692204474978510)

[![Addy Osmani 发布 Claude Desktop 反欺诈测试撤回与删除数据的官方说明](/images/twitter-hots/2026-12-29/01-claude-desktop-antifraud.jpg)](https://x.com/addyosmani/status/2137717905844519226)

---

## 2. OpenAI Codex Cloud 支持手机直出并实时预览 iPhone App，Tibo 调侃竞品并拆解 Token 计价迷思

**OpenAI Developers（@OpenAIDevs）** 宣布 **Codex Cloud** 上线移动端开发新体验：无论在桌面端还是 iPhone 上，开发者只需用自然语言描述想法，即可在对话旁直接交互式预览生成的 iOS 应用并持续迭代，全程无需本地配置 Xcode。OpenAI 联合创始人 **Greg Brockman（@gdb）** 第一时间晒出实测感慨：「写了快 20 年程序却从没做过 iOS 应用，今天直接在手机上做出了人生第一个。」

与此同时，Codex 负责人 **Tibo（@thsottiaux）** 一边用「原本考虑发点间谍软件，但还是按剧本下午 4 点（PST）继续重置额度」的辛辣段子暗讽竞品风波，一边在长帖中系统拆解了行业对「每百万 Token 单价」的执念：同一句 27 字节的日语「お誕生日おめでとう」在 GPT-3 与 GPT-4 中分别是 14 个和 9 个 Token；即便分词器完全相同，在推理、工具调用、重试与 Agent 循环叠加下，真正该比较的也不是「单 Token 便宜多少」，而是「成功完成一项任务的总成本」。

**为什么值得看**：「无 Xcode 手机造 iOS App」把云端沙盒与移动端实时渲染打通，大幅拓宽了个人构建原生应用的入口；而 Tibo 对「按任务成功成本而非按 Token 单价计价」的提醒，直击当下编程模型选型的核心盲区。

**原帖与资料**：[OpenAI Developers：Codex Cloud 现已支持在 iPhone 上直接开发与实时预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604)
[Greg Brockman：写代码近 20 年首次用手机做出自己的第一个 iOS App](https://x.com/gdb/status/2137635018843603293)
[Tibo：调侃竞品风波并宣布太平洋时间下午 4 点再次重置 Codex 额度](https://x.com/thsottiaux/status/2137685978311720999)
[Tibo：长帖拆解「不存在通用 Token」，真正该算的是任务成功总成本](https://x.com/thsottiaux/status/2137718503365054966)

[![OpenAI Codex Cloud 演示在 iPhone 上直接对话构建并实时预览 iOS 应用](/images/twitter-hots/2026-12-29/02-codex-ios-preview.jpg)](https://x.com/OpenAIDevs/status/2137619257206976604)

---

## 3. @poteto 分享 3 个项目级 Agent Skill，直指 2027 年自治工程方法论

资深工程师 **lauren（@poteto）** 分享了自己在新项目中高频使用的 3 个基础 Agent Skill，在开发者圈层引发大规模收藏与共鸣：

- `/design-principles`：沉淀做技术与产品取舍时长期稳定的设计原则；
- `/project-goals`：明确整个项目及各个子系统如何量化衡量成功；
- `/empirical-research`：每当出现新需求或新点子时，对照既有原则与技能做实证化调研与校验。

她判断，进入 2027 年，开发者或许只需要把这 3 个「元技能」打磨扎实，就能让编程 Agent 具备更高的自治度——前期仍需人类深度在环，把原则、目标和评测标准写透，一旦积累足够且配有 Eval 校验，模型就能够非常可靠地替人做出工程决策。

**为什么值得看**：相比不断堆砌零散的提示词模板或工具胶水，将「设计原则 + 成功指标 + 实证调研」固化为可复用的项目级 Skill，本质上是把资深架构师的判断框架显性化，让 Agent 从「听指令写代码」迈向「按原则做权衡」。

**原帖与资料**：[@poteto：分享 /design-principles、/project-goals 与 /empirical-research 三个基础项目级 Skill](https://x.com/poteto/status/2137630422595231887)

[![@poteto 分享支撑高自治编程 Agent 的三个核心项目级 Skill](/images/twitter-hots/2026-12-29/03-poteto-three-skills.jpg)](https://x.com/poteto/status/2137630422595231887)

---

## 4. Google Antigravity 年底再度全员重置 Gemini 额度，Theo 力赞 Gemini 4 Neon

**Google Antigravity** 负责人 **Varun Mohan（@_mohansolo）** 宣布再次为全体 Antigravity 用户重置 Gemini 使用额度，且不影响原有每周刷新周期，希望帮助开发者在年底用 **Neon** 与 **Helium** 完成最后一波冲刺。**@antigravity** 官方账号随即发起作品征集帖，评论区迅速涌入大量年底上线项目。

几乎同一时间，知名开发者 **Theo（@theo）** 也发帖直言：「**Gemini 4 Neon** 依然是一款令人惊叹的模型。」在多家厂商年底密集发放假期额度的背景下，Google 凭借 Antigravity 终端与 Gemini 4 系列模型口碑，持续稳住重度开发者的年末留存。

**为什么值得看**：年末假期已经演变成编程 Agent 平台的「算力诚意赛」；Antigravity 不动周刷新时间、直接追加全员重置的做法，叠加 Neon 在社区里的实战口碑，使其成为除 Codex 之外假期讨论度最高的编程主力之一。

**原帖与资料**：[Varun Mohan：宣布再次为全体 Antigravity 用户重置 Gemini（Neon & Helium）额度](https://x.com/_mohansolo/status/2137657618319728735)
[Google Antigravity：转发额度重置消息并征集用户年底作品](https://x.com/antigravity/status/2137659072765911178)
[Theo：称赞 Gemini 4 Neon 依然是极其出色的模型](https://x.com/theo/status/2137657105649742063)

[![Varun Mohan 宣布 Google Antigravity 再次为全体用户重置 Gemini 额度](/images/twitter-hots/2026-12-29/04-antigravity-gemini-reset.jpg)](https://x.com/_mohansolo/status/2137657618319728735)

---

## 5. Kimi K3.2 Flash 正式上线 API：1M 上下文 + 原生音视频理解，主打高速低价 Agent 工作流

**Moonshot AI（@Kimi_Moonshot）** 宣布 **Kimi K3.2 Flash** 正式登陆 Kimi API，定位于高吞吐、低成本的编程、推理与 Agentic 工作流。新模型提供 **1M Token 上下文窗口**，并支持**原生图像与视频输入**。

价格策略颇具侵略性：输入 **$0.30/MTok**、缓存命中输入 **$0.006/MTok**、输出 **$1.20/MTok**。在长上下文代码库检索、多模态前端调试以及高频工具调用的 Agent 编排场景下，极低的缓存输入单价直接降低了循环上下文重放的账单压力。

**为什么值得看**：当编程 Agent 进入多步循环与大规模仓库常驻阶段，「百万上下文 + 极低缓存命中价 + 原生视觉/视频输入」正在成为高性价比副模型与主干路由模型的标配组合。

**原帖与资料**：[Kimi / Moonshot AI：宣布 Kimi K3.2 Flash 上线 API，支持 1M 上下文与原生图像视频输入](https://x.com/Kimi_Moonshot/status/2137580165806903682)

[![Kimi K3.2 Flash 上线 API 官方海报与价格信息](/images/twitter-hots/2026-12-29/05-kimi-k32-flash.jpg)](https://x.com/Kimi_Moonshot/status/2137580165806903682)

---

## 6. T3 Code 突破百万用户：飞机上跨机迁移 Agent 会话，因 ACP 争议批量关闭 Mistral 工单

**T3 Code** 创始人 **Theo（@theo）** 宣布产品用户数突破 **100 万**，并顺手吐槽在 Azure 规范签名后仍遭微软系统弹窗警告（随后微软团队迅速介入修复）。在产品演示侧，他晒出一段颇具代表性的工作流：在飞机上直接发一句提示词「我在飞机上，想把这个会话从笔记本迁走，帮我挑一台更好的机器」，Agent 自动完成跨机切换与续跑；同时他还在公开征集 GitHub Issue/PR 来实测自家的 **T3 Bots / Captains / Squads** 多 Agent 协作能力。

但引发最大争议的，是他写的一篇「为什么不喜欢与 **Mistral** 合作」的长帖：T3 Code 通过统一标准 **ACP（Agent Client Protocol）** 接入了数十家厂商，其中 Antigravity 等维护良好，而 Mistral 的 ACP 适配欠佳；社区有人提交了一份约 9,000 行代码、绕过 ACP 直连服务端且涉嫌违反服务条款的 PR，关闭后引发争议；在向 Mistral 员工求证第三方应用能否直连 App Server 却只得到一句答非所问的「ACP is supported」后，Theo 直接让 Opus 批量关闭了 T3 Code 仓库里所有与 Mistral 相关的 Issue 与 PR，并晒出执行截图。

**为什么值得看**：这起风波真实暴露了多模型编程客户端的「协议治理难题」——当上层 Harness 试图用 ACP 等开放协议统一接入模型厂商时，底层厂商的协议维护质量与官方边界表态，正直接决定谁会被第三方热门客户端边缘化。

**原帖与资料**：[Theo：宣布 T3 Code 突破 100 万用户并呼吁微软修复签名警告](https://x.com/theo/status/2137579480575099305)
[Theo：演示在飞机上一句话将 Agent 会话从笔记本迁移至更强机器](https://x.com/theo/status/2137617162399559894)
[Theo：长帖复盘 T3 Code 与 Mistral 的 ACP 适配及 9k 行 PR 争议](https://x.com/theo/status/2137680009653592282)
[Theo：晒出让模型批量关闭 T3 Code 仓库内 Mistral 相关工单的截图](https://x.com/theo/status/2137681169143705844)

[![Theo 展示在飞机上用自然语言将 T3 Code 会话迁移到其他机器](/images/twitter-hots/2026-12-29/06-t3-code-cross-machine.jpg)](https://x.com/theo/status/2137617162399559894)

---

## 7. Pi Roam 插件生态突破 1,300 个，Mario Zechner 谈「可塑形编程 Agent」设计渊源

Flask 作者 **Armin Ronacher（@mitsuhiko）** 晒出最新生态进度：**Pi Roam** 社区目前已涌现超过 **1,300 个插件**，并附上自动生成的部分代表插件分类报告，折射出开发者围绕轻量级、可扩展 Agent 内核二次创作的爆发力。

与此同时，Pi 作者 **Mario Zechner（@badlogicgames）** 贴出未完成长文《wtf is pi roam?》的节选，公开回应社区关于设计先驱的讨论：他高度认同 **DeepSeek** 通过 **Cordis / DSH** 在更通用的架构层面率先探索了这套方向，同时指出初代 Pi 是最早全面押注「**可塑形编程 Agent（malleable coding agents）**」的产品之一——允许 Agent 通过插件持续改造自身能力。**@pidotdev** 也转发了两分钟核心理念讲解视频，帮助新用户快速理解 Pi Roam 的设计哲学。

**为什么值得看**：超过 1,300 个插件说明开发者不再满足于「黑盒固定功能」的 IDE，而是希望编程 Agent 像 Emacs 或 Vim 一样具备自我演化能力——让 Agent 自己写插件来扩展自己，正成为开源 Harness 的下一条护城河。

**原帖与资料**：[Armin Ronacher：Pi Roam 社区插件数已超过 1,300 个并附上分类报告](https://x.com/mitsuhiko/status/2137496337520410627)
[Mario Zechner：分享《wtf is pi roam?》草稿节选，探讨可塑形编程 Agent 与 Cordis/DSH 渊源](https://x.com/badlogicgames/status/2137579888844636208)
[Pi 官方账号：转发两分钟 Pi Roam 理念讲解](https://x.com/pidotdev/status/2137613884689379665)

[![Armin Ronacher 分享 Pi Roam 超过 1,300 个插件的生态分类报告](/images/twitter-hots/2026-12-29/07-pi-roam-plugins.jpg)](https://x.com/mitsuhiko/status/2137496337520410627)

---

## 8. Perplexity 编程产品上线 10 天突破 3 万亿 Token，Aravind 晒假期「Agent 不放假」曲线

**Perplexity** CEO **Aravind Srinivas（@AravSrinivas）** 公布最新里程碑：**Perplexity for Engineering**（覆盖 Mac 桌面端、Windows 桌面端与 CLI）在发布仅 **10 天**内便突破 **3 万亿（3T）Token** 用量。他强调这套编程 Harness 的核心卖点在于简单直观——可在同一工作流中自由切换前沿模型、配置多台远程与本地运行环境，并无缝调用开源权重模型。

稍早他还晒出一张假期用量曲线并配文「人类在度假，Agent 照常干活」。在假期补贴额度叠加限时免单策略的助推下，Perplexity 正把自己在搜索与多模型路由上的积累迅速外溢到工程开发赛道。

**为什么值得看**：10 天 3 万亿 Token 印证了「多模型 + 多运行机 + 桌面与 CLI 一体化 Harness」的冷启动速度；假期曲线不降反升，也再次呼应了编程 Agent 正在改变软件团队算力峰谷规律的趋势。

**原帖与资料**：[Aravind Srinivas：Perplexity 编程产品上线 10 天跨桌面端与 CLI 突破 3 万亿 Token](https://x.com/AravSrinivas/status/2137596350699278678)
[Aravind Srinivas：晒出假期用量曲线「人类度假时 Agent 仍在工作」](https://x.com/AravSrinivas/status/2137413646980698120)

[![Aravind Srinivas 晒出 Perplexity Agent 在假期期间持续攀升的使用曲线](/images/twitter-hots/2026-12-29/08-perplexity-3t-tokens.jpg)](https://x.com/AravSrinivas/status/2137413646980698120)

---

## 9. Manus 发布 Persistent Mode：设定高验收标准，让 Agent 夜间持续构建、测试与打磨

**Manus（@ManusAI）** 宣布推出 **Persistent Mode（持久模式）**，主打长周期、高标准的无人值守交付：「罗马不是一天建成的，好在 Manus 晚上也干活。」用户只需设定清晰的高标准目标，即可放手让 Manus 投入更长时间循环执行构建、测试与细化打磨，直至产出达到要求。

这一发布与近期编程与通用 Agent 普遍向「异步后台长跑」「过夜自主迭代」演进的方向高度一致，核心难点也正从单次生成质量转向过程验证、失败自愈与停止条件判断。

**为什么值得看**：从「即时问答式副驾驶」到「过夜把活干到验收达标的持久模式」，Agent 产品正在把评测闭环内置进执行引擎——用户交付的不再是每一步操作指令，而是最终的质量门槛。

**原帖与资料**：[Manus：发布 Persistent Mode，支持夜间持续构建、测试与迭代直至达标](https://x.com/ManusAI/status/2137564796338008564)

[![Manus 发布 Persistent Mode 演示视频封面](/images/twitter-hots/2026-12-29/09-manus-persistent-mode.jpg)](https://x.com/ManusAI/status/2137564796338008564)

---

## 10. 开源推理与决策提速双线突破：Reflection AI Beam 4 卡跑百万上下文，vLLM 生态推出 MOBIUS-1 Flash

底层模型部署与路由推理迎来两项亮眼进展。一方面，**Reflection AI（@reflection_ai）** 宣布与 **NVIDIA**、**SGLang**、**vLLM**、**TRT-LLM** 及 **TokenSpeed** 等团队深度协作，为 **Beam** 模型推出 Day-0 开源 **FP8** 与 **NVFP4** 量化权重，将 **1M 上下文**的部署门槛从 8 张 **B300 GPU** 砍半至 **4 张**，同时保持约 **99%** 的 BF16 基准质量；在单用户 100 tok/s 与 50 tok/s 目标下，4 卡 NVFP4 相比 8 卡 BF16 分别实现 **4.2×** 与 **6.0×** 的单卡吞吐提升。

另一方面，**vLLM 项目（@vllm_project）** 与 **Xunzhuo Liu（@XunzhuoLiu）** 重点展示了面向决策与路由场景的 9B 开源权重 Loop Transformer 模型 **MOBIUS-1 Flash**：单次决策延迟 **70 ms**，在 Decision Bench 上达到 **93.1%**，支持文本、图像、视频与 PDF 输入；配合 **vLLM Semantic Router**，在单张 AMD Instinct MI325X（FP8）上，只需读取一次 2,000 Token 文档即可并行回答 64 个问题，实测耗时 **222 ms**（对比 64 次独立调用的 **4.5 s**）。

**为什么值得看**：编程 Agent 要真正实现全天候低成本自治，既离不开长上下文主模型把显存与吞吐压到极致（如 Beam 的 4 卡 NVFP4 百万上下文），也离不开毫秒级专用小模型接管路由、门控与批量判断（如 MOBIUS-1 Flash），两者共同决定了下一代 Agent 系统的经济可行性。

**原帖与资料**：[Reflection AI：联合 NVIDIA 与主流推理框架开源 Beam FP8/NVFP4 权重，4 卡 B300 跑 1M 上下文](https://x.com/reflection_ai/status/2137595364379427284)
[vLLM Project：展示 MOBIUS-1 Flash 搭配 vLLM Semantic Router 222 ms 并行回答 64 题](https://x.com/vllm_project/status/2137540469546754534)
[Xunzhuo Liu：发布 9B 开源权重决策模型 MOBIUS-1 Flash（70 ms/决策，93.1% Decision Bench）](https://x.com/XunzhuoLiu/status/2137520806909673636)

[![MOBIUS-1 Flash 9B 开源决策模型与 vLLM Semantic Router 演示封面](/images/twitter-hots/2026-12-29/10-inference-beam-mobius.jpg)](https://x.com/XunzhuoLiu/status/2137520806909673636)
