---
layout: post
title: "AI Twitter 热点 · 2026-12-06"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, OpenAI, Anthropic, cryptography, Antigravity, Gemini, Tinsel Alpha, OpenCode, OpenRouter, Vercel, Devin, Cognition, T3 Code, MiniMax Code, MiniMax, Advisor Mode, Forge, Amazon Ergo, Token Pass
lang: zh
translation_key: ai-twitter-hots-2026-12-06
issue: 83
item_count: 8
headline: "OpenAI 与 Anthropic 联合声明，Antigravity 周活达 500 万，Tinsel Alpha 限时免费"
highlights:
  - label: "OpenAI 与 Anthropic"
    text: "两家公司在 12 月 5 日发表联合声明：测试未发布模型时，双方分别发现了保护互联网的部分密码学中的弱点。声明写明，弱点存在于底层数学、并非新产生，不影响 NIST 后量子标准，也不是对公众的即时威胁。两家公司将自身系统的迁移从数年之后提前到 2027 年上半年，关键系统更早完成。"
  - label: "Antigravity"
    text: "Antigravity 负责人 Varun Mohan 宣布，产品周活跃用户达到 500 万，并将为所有用户重置 Gemini 配额。DeepMind CEO Demis Hassabis 转发了这条说明。同一天官方账号还上线了冬季主题，属于外观更新。"
  - label: "Tinsel Alpha"
    text: "OpenRouter、OpenCode 和 Vercel 开发者账号都在窗口内介绍了隐身模型 Tinsel Alpha：面向大量编码和工具调用的小模型，上下文 100 万 token，当前免费。开发方未公布；OpenRouter 写明自己不是开发者、所有者或提供方。它不是开放权重，也不支持 Zero Data Retention。"
products: [OpenAI, Anthropic, Antigravity, Gemini, Tinsel Alpha, OpenCode, OpenRouter, Vercel, Devin, Cognition, T3 Code, MiniMax Code, MiniMax, Advisor Mode, Forge, Amazon Ergo, Token Pass]
stats:
  - value: "500 万"
    caption: "Antigravity 负责人 Varun Mohan 公布的周活跃用户数，并同步重置所有用户的 Gemini 配额"
  - value: "2027 上半年"
    caption: "OpenAI 与 Anthropic 联合声明中，两家公司把自身系统迁到后量子密码的目标时间；关键系统会更早完成"
  - value: "3 倍"
    caption: "T3 Code Mobile 2.5 的说明：在连接中断后恢复应用，速度最多可提升到原来的 3 倍"
stat:
  value: "500 万"
  caption: "Antigravity 负责人 Varun Mohan 公布的周活跃用户数，并同步重置所有用户的 Gemini 配额"
---

周日的时间线被一条罕见的联合声明打开。OpenAI 与 Anthropic 同时宣布：在测试尚未发布的模型时，双方分别发现了保护互联网的部分密码学中的弱点，并把自家系统迁到后量子密码的时间表提前到 2027 年上半年。编程工具这边，Antigravity 公布周活跃用户达到 500 万并重置 Gemini 配额；隐身模型 Tinsel Alpha 在 OpenRouter、OpenCode 和 Vercel AI Gateway 上限时免费；Devin 则上线了把本地 agent 配置一键迁到云端的 /cloud-setup。

## 今日推荐

- **OpenAI 与 Anthropic**：联合声明称，未发布模型分别发现了现有互联网密码学中的数学弱点；不影响 NIST 后量子标准，也不是对公众的即时威胁。两家公司将自身迁移提前到 2027 年上半年。
- **Antigravity**：负责人宣布周活跃用户达到 500 万，并为所有用户重置 Gemini 配额。
- **Tinsel Alpha**：面向大量编码和工具调用的隐身小模型，100 万 token 上下文，当前在 OpenRouter、OpenCode 和 Vercel AI Gateway 上免费；开发方未公布，也不是开放权重。

## 1. OpenAI 与 Anthropic 发表密码学联合声明，自身迁移提前到 2027 年上半年

12 月 5 日，Anthropic 与 OpenAI 几乎同时发布内容相同的联合声明。两家公司写道：近几个月在测试尚未发布的模型时，双方研究人员分别发现了保护互联网的部分密码学中的弱点。这些弱点存在于底层数学之中，而且一直都在。声明强调，这些发现不影响 NIST 的后量子标准，也不是对公众的即时威胁。

声明说，他们已迅速向美国政府报告，并就披露内容和时机保持密切磋商。政府在 12 月 2 日的公告中提到了这些发现。两家公司支持加快转向后量子密码，因为新标准依赖不同的数学原理，并不共享这些弱点。声明还写明，这些弱点与 Anthropic 近期关于格密码的论文无关。

关于自身系统，两家公司的表述是：把迁移从数年之后大幅提前到 2027 年上半年，关键系统会更早完成。他们不会公布方法或确切的发现时间，并已限制对这些发现的访问、加强对最强模型的安保；同时提高商用和内部模型的防护，避免它们被用来开发针对广泛使用密码学的新攻击。声明还引用图灵奖得主 Shafi Goldwasser 本周的文章：放慢正当研究，并不会阻止对手做出类似发现。路透社随后报道了同一声明。

**为什么值得看**：这不是又一篇产品更新，而是两家前沿实验室第一次就「未发布模型发现了现有密码学弱点」共同发声。它和前一天 NSA 呼吁立即转向后量子密码、以及昨天日报里 Grok Build 的迁移模板，处在同一条新闻线上，但具体弱点、方法与时间表都没有公开。阅读时应以联合声明原文为准，不要把这件事和 Anthropic 此前公开的格密码研究混为一谈。

**原帖与资料**：[Anthropic 官方：联合声明](https://x.com/AnthropicAI/status/2129264898932899987)
[OpenAI 官方：联合声明](https://x.com/OpenAI/status/2129265016436334731)
[Anthropic 声明原文](https://www.anthropic.com/news/joint-statement-cryptography)
[OpenAI 声明原文](https://openai.com/index/joint-statement-recent-advances-cryptography/)
[NSA 12 月 2 日公告](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
[Shafi Goldwasser 在 Fortune 的文章](https://fortune.com/2026/12/04/ai-quantum-computing-cryptography-goldwasser-anthropic-lattice/)
[路透社报道](https://www.reuters.com/technology/openai-anthropic-speed-up-efforts-prevent-cryptography-attacks-2026-12-05/)

[![OpenAI 与 Anthropic 联合声明的官方配图](/images/twitter-hots/2026-12-06/01-joint-statement.jpg)](https://x.com/AnthropicAI/status/2129264898932899987)

---

## 2. Antigravity 周活跃用户达到 500 万，并为所有用户重置 Gemini 配额

Antigravity 负责人 Varun Mohan 发帖说，产品正在快速增长，周活跃用户刚刚达到 500 万，并且「正在为所有人重置 Gemini 配额」。他同时感谢用户反馈，并说后面还有更多更新。DeepMind CEO Demis Hassabis 转发了这条说明。

同一天稍早，Antigravity 官方账号还宣布「冬季主题已解锁」，并配了短视频。这是外观层面的更新，和 500 万周活、配额重置不是同一件事。昨天的日报已经写过周末那一轮远程与本地体验对齐、以及 Chrome DevTools 等相关更新；今天新增的，是周活数字和全员配额重置。

**为什么值得看**：500 万周活是官方自己公布的使用规模，不是第三方估计。配上一轮全员配额重置，对正在用 Antigravity 或快要用完 Gemini 额度的人更直接。数字口径是周活跃用户，不要把它理解成日活或付费用户。

**原帖与资料**：[Varun Mohan：500 万周活并重置配额](https://x.com/_mohansolo/status/2129336314948681895)
[Demis Hassabis 转发](https://x.com/demishassabis/status/2129355455936037050)
[Antigravity 官方：冬季主题](https://x.com/antigravity/status/2129274607651692890)

[![Varun Mohan 宣布 Antigravity 周活跃用户达到 500 万、并为所有用户重置 Gemini 配额](/images/twitter-hots/2026-12-06/02-antigravity-5m.jpg)](https://x.com/_mohansolo/status/2129336314948681895)

---

## 3. Tinsel Alpha：面向编码 agent 的隐身小模型，限时免费

OpenRouter 官方账号在窗口刚开始时宣布上线隐身模型 `stealth/tinsel-alpha`：一个面向高并发编码和工具调用的小模型，可免费使用，上下文 100 万 token，适合做有针对性的代码编辑、工具调用，以及从文档里抽取关键信息。模型页写明上下文为 1,048,576 token，输入支持文本、图像、视频、文件和音频，输出为文本，并支持工具调用和结构化输出。页面标注的发布日期是 2026 年 12 月 4 日；OpenRouter 同时写明，自己只做路由，并不是该模型的开发者、所有者或提供方。它是为收集反馈而免费提供的隐身模型。提示和补全可能被提供方保留，但不会用于训练，其余条款遵循 Stealth Model Terms。

随后，Vercel 开发者账号和 OpenCode 官方账号也在窗口内发帖。Vercel 说 Tinsel Alpha 已在 AI Gateway 上以隐身预览免费提供，定位是可扩展的编码和 agent 工作流，尤其是重复的编码子任务和工具调用；在多模型流程里，可以用更大的推理模型做规划和复杂工作，把聚焦的编辑、工具调用和检查交给它。官方 changelog 注明日期是 12 月 4 日，并明确它不支持 Zero Data Retention。调用名是 `stealth/tinsel-alpha`，可通过 AI SDK、兼容的 API，或把编码 agent 接到 AI Gateway 来使用。

OpenCode 官方的说明是：Tinsel Alpha 在接下来几天免费，具备 100 万上下文、多模态、数据不用于训练，面向大量编码和工具调用，只在部分地区提供。第三方目录把它记为 `opencode/tinsel-alpha-free`，最大输出为 524,288 token，与 OpenRouter 页面上的最大输出数字并不完全相同。免费结束日期没有公布。当天晚些时候，OpenCode 还发了一则「mr deepseeks」的短视频，OpenCode 的 thdxr 引用说他们从 DeepSeek 相关的双关语里得到了不少乐趣——这是玩笑，不是对模型身份的官方确认。开发方目前仍未公布。

**为什么值得看**：这是一个明确面向编码 agent 子任务的免费隐身模型，而且同时出现在 OpenRouter、OpenCode 和 Vercel 三条常用通路上。需要分清几件事：它不是开放权重；开发方未公布；不支持 Zero Data Retention；免费期只有「接下来几天」或「隐身期间」这种模糊表述。适合拿来试重复性的改代码和工具调用，不适合把敏感代码送进去。

**原帖与资料**：[OpenRouter 官方：stealth/tinsel-alpha](https://x.com/OpenRouter/status/2129023077044670466)
[Vercel 开发者：AI Gateway 隐身预览](https://x.com/vercel_dev/status/2129056611050070019)
[OpenCode 官方：接下来几天免费](https://x.com/opencode/status/2129061559817076877)
[OpenRouter 模型页](https://openrouter.ai/stealth/tinsel-alpha)
[Vercel changelog](https://vercel.com/changelog/tinsel-alpha-is-now-available-in-stealth-for-free-on-ai-gateway)

[![Vercel 官方配图：Tinsel Alpha 已在 AI Gateway 上以免费隐身预览提供](/images/twitter-hots/2026-12-06/03-tinsel-alpha.jpg)](https://x.com/vercel_dev/status/2129056611050070019)

---

## 4. Devin 推出 /cloud-setup：一条命令把本地环境带到云端

Devin 开发者账号宣布推出 `/cloud-setup`：用一条命令把本地环境带到云端。官方帖列出的内容包括 skills、rules 和子 agent，MCP 和插件，密钥与环境变量，memory，以及一份草稿形态的环境 blueprint。它还可以从其他编码 agent 导入，官方写明的名单是 Claude Code、Codex、Copilot、Antigravity、Gemini CLI，以及 Grok Build（Cursor 和 CLI）。Nader Dabit 随后转发说明了同一份名单。完整文档在 [docs.devin.ai](https://docs.devin.ai/work-with-devin/cloud-setup)。

文档写清了工作方式和边界。你需要在 Devin Desktop 里打开项目的本地会话，发送 `/cloud-setup`，再在卡片上勾选要发送的内容。扫描只做读取，不运行项目代码或安装程序，也不会改动、移动或删除项目文件；在你点击发送之前，文件内容留在本机。密钥在扫描阶段只记录名称和所在文件，数值只有在你选中并发送时才会进入 Devin Cloud。企业版组织默认不显示 Secrets 卡片，需要使用 `/cloud-setup secrets`。自助套餐默认开启该功能；部分企业组织也默认开启，若不可用需要联系 Cognition 客户团队。

**为什么值得看**：这把「在笔记本上调好的 agent 环境」和 Devin Cloud 接了起来，而且官方同时兼容一批主流本地 agent 的目录和规则文件。关键不在口号，而在文档里那些发送前仍留在本地、密钥需单独勾选的约束。如果你已经在本地用 Claude Code 或 Codex，又想把同一套技能和规则搬到云端会话，这是值得对照文档试一次的命令。

**原帖与资料**：[Devin 开发者：介绍 /cloud-setup](https://x.com/devindevelopers/status/2129055548788117924)
[Nader Dabit：支持的 agent 名单](https://x.com/dabit3/status/2129067820885426512)
[官方文档](https://docs.devin.ai/work-with-devin/cloud-setup)

[![Devin 官方视频封面：在本地会话中输入 /cloud-setup，把配置发到 Devin Cloud](/images/twitter-hots/2026-12-06/04-devin-cloud-setup.jpg)](https://x.com/devindevelopers/status/2129055548788117924)

---

## 5. T3 Code 0.1.14：把未完成的任务带到另一台机器，移动端恢复最多快 3 倍

T3 Code 团队的 Julius 发布 0.1.14。如果你的 agent 还在笔记本上跑、你却要离开，可以让它把工作挪到别处，或选择「Continue on another machine」。官方说明是：对话、分支和未提交的改动会一起带走，agent 从停下的地方继续。

同一版还补回了 Antigravity 的用量限制显示。Julius 稍后补充：「Antigravity 的用量限制回来了」，并感谢 DeepMind 提供了官方支持的探测接口。这是对前几日「T3 Code 将补回 Antigravity 用量信息」的落地，而不是又一项未兑现的计划。

临行前他又发布了 T3 Code Mobile 2.5：可配置字体，线程列表的自定义与桌面端对齐，模型选择器也有小幅升级。官方写明，连接中断后重新打开应用，速度最多可提升到原来的 3 倍。Theo 引用这些更新说，这是 Neon 移动端性能改进的开始；另外，自上一版以来他们几乎重写了 Antigravity 的绑定，「现在应该会稳定得多」。后一句是作者自己的判断，不是独立评测。

**为什么值得看**：把进行中的 agent 会话连同本地改动一起挪到另一台机器，是很具体的工作流问题。用量限制重新可见，也让 Antigravity 用户少一层「额度用没了却看不到」的麻烦。移动端「最多快 3 倍」针对的是断线后恢复，不是所有操作都快三倍。

**原帖与资料**：[Julius：T3 Code 0.1.14，可在另一台机器继续](https://x.com/jullerino/status/2129312986062094424)
[Julius：Antigravity 用量限制已恢复](https://x.com/jullerino/status/2129353716734267722)
[Julius：T3 Code Mobile 2.5](https://x.com/jullerino/status/2129346016906465749)
[Theo：这是 Neon 移动端性能改进的开始](https://x.com/theo/status/2129348596642525664)
[Theo：Antigravity 绑定已重写](https://x.com/theo/status/2129348795649704357)

[![Julius 介绍 T3 Code 0.1.14：可把进行中的任务连同分支和未提交改动带到另一台机器](/images/twitter-hots/2026-12-06/05-t3-code.jpg)](https://x.com/jullerino/status/2129312986062094424)

---

## 6. MiniMax Code 的 Advisor Mode：Flash 执行，旗舰模型只做纠偏

MiniMax Code 官方账号介绍 Advisor Mode：让两个模型分担同一项任务。便宜、速度快的 M3.1-Flash 从头到尾执行任务并使用全部工具；旗舰 M4 不接触任何工具，只在关键节点查看对话快照，给出简短纠偏。官方帖给出的成绩是公司自己的测试：在低资源语言检索这类难题上，成功率从单独使用 M3.1-Flash 的 33.3% 升到 49.5%，补上了与 M4 差距的 79%；M4 平均每项任务只被调用 3.6 次，旗舰输出减少超过 95%；每项任务成本只比单独使用 M3.1-Flash 高 15%，比单独使用 M4 低 27%，在三种设置里单位成功任务成本最低。

更完整的数字和设置说明在 MiniMax 的 Jiachen 写的长文里。文章给出公开 API 单价（每百万 token，输入 / 输出 / 缓存读取）：M4 为 0.80 / 3.10 / 0.05 美元，M3.1-Flash 为 0.15 / 0.60 / 0.015 美元。按这些价格，Advisor Mode 单次任务约 1.29 美元，单独 Flash 约 1.12 美元，单独 M4 约 1.78 美元；折合每个成功任务 2.61 美元，比两种单模型设置（3.36 和 3.34 美元）低 22%。命令示例是 `mcode --model minimax/MiniMax-M3.1-Flash --advisor minimax/MiniMax-M4`。文章也写了适用边界：约束多、跨文件修改或长调试链时收益大；短任务或线索极度冷僻、且从未进入上下文的材料，只读顾问帮不上忙。这些都是厂商自己的评测，完整结果还要等后续的 MiniMax Code 技术报告。

**为什么值得看**：这不是再发一个更大的模型，而是把「便宜模型跑全程、旗舰模型偶尔看一眼」做成了产品里的一种模式。如果你已经在用 MiniMax Code，官方数字和长文里的失败案例（顾问介入前后步数、费用差很多）值得对照；但它们还不是独立基准。

**原帖与资料**：[MiniMax Code 官方：Advisor Mode](https://x.com/MiniMax_Code/status/2129132865522933774)
[Jiachen：完整说明与评测](https://x.com/yujiachen_y/status/2129119869828579500)

[![MiniMax Code 官方帖：介绍 Advisor Mode 的分工和厂商评测数字](/images/twitter-hots/2026-12-06/06-minimax-advisor.jpg)](https://x.com/MiniMax_Code/status/2129132865522933774)

---

## 7. MiniMax 分享 Forge V2.0：支撑 M4 的大规模 Agentic RL 系统

MiniMax 的 Ryan Lee 发帖「What we changed in RL」，指向一篇 Hugging Face 博文：《Forge V2.0: Cluster-Scale Agentic RL Systems and Algorithms Behind MiniMax M4》。MiniMax 官方账号随后转发。博文注明日期是 12 月 4 日，也就是 M4 发布当天；今天窗口内出现的是这篇技术说明被正式转发和讨论。同一条线程里，稍早于本窗口（12 月 5 日 00:39 UTC）还有一条推文说「M4 只是开始」「我们已经找到扩展 RL 的正确路径，M4.1 在路上」，并写明「我不会承诺它超过 Opus 5.5，但差距会继续缩小」。那条预告本身不在本窗口内，只作为同一讨论的背景。

博文回顾：Forge V1.0 解决的是能否对黑盒和白盒 agent 做端到端 RL；V2.0 则把规模推到约 3 万亿参数、100 万上下文，以及 1 万张加速卡的集群。M4 开发期间，每天有数十个 Domain-Expert RL 和 Multi-Teacher On-Policy Distillation（MOPD）任务并行。文章介绍了预测式 rollout 调度、Encode–Prefill–Decode 分离、低延迟的 Fast MegaEngine、把 agent 编排抽成独立框架 AFlow，以及统一的 Checkpoint Service 和备机池。这些是公司对自己训练系统的说明，不是对 M4 能力的新一轮独立评测。

**为什么值得看**：M4 的发布已经写过；这篇是训练基础设施的补全，适合关心 agent 强化学习怎么在集群上跑稳的读者。阅读时注意日期：博文是 12 月 4 日的，今天是官方把「RL 上改了什么」这份说明推到前台。M4.1 仍只是预告。

**原帖与资料**：[Ryan Lee：What we changed in RL](https://x.com/RyanLeeMiniMax/status/2129046726778687931)
[MiniMax 官方转发](https://x.com/MiniMax_AI/status/2129376855816056867)
[Hugging Face 博文：Forge V2.0](https://huggingface.co/blog/MiniMaxAI/forge-v2)

[![MiniMax Forge V2.0 博文中的系统架构图：介绍支撑 M4 的集群级 Agentic RL](/images/twitter-hots/2026-12-06/07-minimax-forge.jpg)](https://x.com/RyanLeeMiniMax/status/2129046726778687931)

---

## 8. Amazon Ergo 1.0 进入 Vercel Token Pass

Vercel 开发者账号宣布，Amazon Ergo 1.0 现已进入 Vercel Token Pass。官方帖把它概括为：为 agentic coding 训练、100 万 token 上下文、支持 Zero Data Retention，并写明 Token Pass 的价格是每月 30 美元，可获得 150 美元代币。对应的 changelog 注明日期是 12 月 4 日，X 上的介绍出现在今天的窗口里。

Changelog 把 Ergo 1.0 称为 Amazon 的开放权重模型，可用于 agentic coding，具备 100 万 token 上下文和工具调用，并支持 Zero Data Retention。Token Pass 是面向 Pro 团队的早期访问订阅：每个团队每月 30 美元，获得 150 美元额度，可在接到 AI Gateway 的编码 agent 或应用里使用，包括 fx、Claude Code、Codex、Cline、OpenCode，以及用 AI SDK 搭建的应用。用量按模型标价扣减。Vercel 写明，同样 30 美元买到的 Ergo token，相当于按提供方原价购买的 5 倍。这是 Vercel 对套餐兑换比例的说明，不是对模型质量的评测。模型标识为 `amazon/ergo-1.0`。需要分清：这不是 Ergo 1.0 的首次发布，而是它被加入 Token Pass 的精选模型。

**为什么值得看**：如果你已经在用 Vercel AI Gateway 或 Token Pass，这是多了一个可在 Claude Code、Codex 等工具里直接选的开放权重编码模型，而且官方写明支持 Zero Data Retention。不要把它读成今天新开源了一个模型；开源权重本身在此之前就已经存在。

**原帖与资料**：[Vercel 开发者：Ergo 1.0 进入 Token Pass](https://x.com/vercel_dev/status/2129048065734574207)
[Vercel changelog](https://vercel.com/changelog/amazon-ergo-1-0-is-now-available-in-token-pass)

[![Vercel 官方配图：Amazon Ergo 1.0 已加入 Token Pass](/images/twitter-hots/2026-12-06/08-ergo-token-pass.jpg)](https://x.com/vercel_dev/status/2129048065734574207)
