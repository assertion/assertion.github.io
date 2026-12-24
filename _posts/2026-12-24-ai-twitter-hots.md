---
layout: post
title: "AI Twitter 热点 · 2026-12-24"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Claude Code, Boris Cherny, Claude, Claude Opus 5.6, Anthropic, Lean, GLM-5.4, Z.ai, Loop Transformer, OpenAI, GPT-Ada, Agents API, Codex, Sam Altman, Devin, Cognition, OpenCode, Code Mode, SubQ Savant, Google Antigravity, Gemini Helium, Gemini Neon, Google DeepMind, Rex, Mitchell Hashimoto, Lua, T3 Code, Atlassian, GitHub, Git 2.98, gh secure, Linear, Replit, Sherlock, Exa for Open Source, Microsoft Security
lang: zh
translation_key: ai-twitter-hots-2026-12-24
issue: 101
item_count: 10
headline: "Claude Code 之父公开 12 条新工作流；智谱开源 Loop Transformer 旗舰 GLM-5.4；Devin 向 ChatGPT 用户免费开放 30 天、OpenCode 默认切入 Code Mode"
highlights:
  - label: "编码工作流全面转向云端与自治"
    text: "Claude Code 创始人 Boris Cherny 分享最新 12 条实战经验：95% 工作迁移至云端 Projects 与自动化 Routines，强调端到端自检与少写死板规则；OpenCode 发布技术长文准备将 Code Mode 设为默认，用写代码组合工具替代膨胀的前置工具表。"
  - label: "架构与产品边界持续外扩"
    text: "智谱 Z.ai 正式开源首个基于 Loop Transformer 架构的旗舰模型 GLM-5.4，与社区对「隐空间推理」的讨论形成呼应；OpenAI 展示 GPT-Ada 代码驱动动画世界、Agents API Beta 推出三款内置工程 Agent 并升级 Codex 立体声音频生成。"
  - label: "获客补贴与工程基建齐头并进"
    text: "Cognition 首次向 ChatGPT 订阅用户限时赠送 30 天免费 Devin 额度；Linear 赠送代码审查 Agent 额度，GitHub 发布 Git 2.98 与 gh secure，Exa 投入 120 万美元赞助开源维护者；Theo 与 Mitchell Hashimoto 则从 SQLite 优化和嵌入式 Lua 切入，给出 Agent 能力边界与系统设计的务实视角。"
products: [Claude Code, Claude, Anthropic, GLM-5.4, Z.ai, OpenAI, GPT-Ada, Codex, Devin, Cognition, OpenCode, Google Antigravity, Gemini Helium, Gemini Neon, Rex, T3 Code, GitHub, Linear, Replit, Exa]
stats:
  - value: "95%"
    caption: "Claude Code 创始人 Boris Cherny 披露如今在 Projects 中完成的工作占比（其余 5% 在 Slack Tag）"
  - value: "106T"
    caption: "OpenCode Go 在促销期间披露的推理吞吐总量（tokens），覆盖 144.7K 用户"
  - value: "$1.2M"
    caption: "Exa for Open Source 宣布向开源维护者提供的现金与额度赞助总额"
stat:
  value: "95%"
  caption: "Claude Code 创始人 Boris Cherny 披露如今在 Projects 中完成的工作占比（其余 5% 在 Slack Tag）"
---

周四的 X 时间线信息密度极高，几乎构成了一份 2026 年底 AI 编程工程实践的横截面：一方面，Claude Code 创始人 Boris Cherny 系统更新了自己的 12 条工作流，OpenCode 阐释默认切入 Code Mode 的底层逻辑，OpenAI 将内部 PR 审查与 CI 排障 Agent 封装进 Agents API Beta；另一方面，智谱开源采用 Loop Transformer 架构的 GLM-5.4，Devin 罕见向 ChatGPT 订阅用户开放 30 天免费额度，Google Antigravity 迎来一周年回顾，GitHub、Linear、Replit、Rex 与 T3 Code 也密集交出面向真实工程场景的答卷。

---

## 1. Claude Code 与 Anthropic：Boris Cherny 公布 12 条最新工作流；移动端小组件与 Lean 形式化数学库同步发布

Claude Code 创始人 **Boris Cherny** 发表长文，全面复盘自己在 2026 年底使用 Claude Code 的 12 条核心习惯，称如今的用法已与一年前截然不同：

- **95% 在 Projects，5% 在 Slack Tag，全面上云**：不再在本地维护一堆终端标签页和 git worktree，约半年前已把几乎所有开发迁移到云端运行，让 Agent 连续无人值守工作数小时甚至数周，自己只保留极少数本地专属任务。
- **全量开启 Auto Mode + 端到端自检**：由第二个 Claude 负责工具调用审批；最经久不衰的经验依然是给 Claude 提供端到端验证手段（内置云端 iOS 模拟器、Chrome 扩展或 Docker 服务），并在 `.claude/skills/` 中沉淀可嵌套的 `verify` skill。
- **高频使用 Routines 与自动化 Code Review**：每周靠定时 Routines 清理死代码、Fuzzing 找崩溃、修 flaky test、压缩构建体积和优化 CI；在 Anthropic 内部，大部分代码审查、PR 托管与批准已由 Claude 完成。
- **少写死板脚手架，敢提「看起来太难」的任务**：他在回复中明确建议开发者先删掉陈旧的 `CLAUDE.md` 脚手架与图谱 MCP，再按需回补；用 `docs/PRODUCT.md`、`DESIGN.md`、`SECURITY.md` 传递原则与威胁模型，并对 Opus 5.6 直接下达更高层、更大范围的目标，同时善用交互式 Artifact 与讲解视频理解复杂系统。

该长文迅速引发开发者社区刷屏，不少人呼吁直接把整串帖子发给自己的 Coding Agent 提炼三条立刻可落地的改进。同日，Anthropic 还升级了 iPhone 与 Android 端 **Claude 小组件**（支持向 Opus 5.6 描述风格生成匹配组件并添加到锁屏、控制中心与操作按钮），并联合数学家 David Jordan 发布了用 **Lean** 形式化量子拓扑领域的开源数学库方法论文章。

**为什么值得看**：工具发明者亲口宣告「从本地 CLI 转向云端 Projects + 定时 Routines + 端到端验证闭环」，清晰标定了 2026 年底顶级 AI 编程团队的真实工作水位——瓶颈已不再是写补丁的速度，而是验证环境、威胁模型与目标抽象的质量。

**原帖与资料**：[Boris Cherny：我今天如何使用 Claude Code（12 条长文）](https://x.com/bcherny/status/2135821781680509089)
[Boris Cherny：1/ 95% 在 Projects，5% 在 Tag](https://x.com/bcherny/status/2135821783450460597)
[signulll：把这串帖子发给你的 Agent 提炼 3 条改进](https://x.com/signulll/status/2135830521242669242)
[Claude：iPhone 与 Android 小组件更新](https://x.com/claudeai/status/2135828725987987575)
[Anthropic：用 Lean 形式化量子拓扑数学库](https://x.com/AnthropicAI/status/2135847190467641383)

[![Boris Cherny 展示 Claude Code Projects 工作流](/images/twitter-hots/2026-12-24/01-claude-code-bcherny-projects.jpg)](https://x.com/bcherny/status/2135821783450460597)

---

## 2. 智谱 Z.ai：开源旗舰模型 GLM-5.4，首次采用 Loop Transformer 架构并呼应「隐空间推理」热议

智谱海外品牌 **Z.ai** 正式宣布开源旗舰模型 **GLM-5.4** 权重（同步在 Hugging Face 上架 `zai-org/GLM-5.4` 与 `GLM-5.4-BF16`）。官方指出，这是其首款基于 **Loop Transformer** 架构打造的旗舰模型，开箱即支持 **SGLang、vLLM、TokenSpeed 与 Transformers** 主流推理与部署生态。

这一架构选择恰好与同日 X 上另一场前沿讨论形成呼应：有观察者援引外媒报道称，OpenAI 的 GPT-Ada 同样被认为采用了循环复用网络层的 Looped Transformer 思路——在不额外输出大量思维链 token 的前提下，通过重复计算同一组层让模型「想得更深」；AI 工程社区代表 **swyx** 也借此讨论了「隐空间推理（neuralese）」相比显式 Chain of Thought 的能力优势，以及随之而来的可解释性与对齐挑战。

**为什么值得看**：Loop Transformer 从论文与闭源传闻正式走进主流开源旗舰权重，且第一时间适配 SGLang 与 vLLM，意味着开发者和研究团队终于可以在生产级开源模型上实测「循环深度思考」对编程与长程推理的延迟与效果收益。

**原帖与资料**：[Z.ai：GLM-5.4 正式开源，首发 Loop Transformer 架构](https://x.com/Zai_org/status/2135764857261838341)
[swyx：关于 neuralese 与 Chain of Thought 的讨论](https://x.com/swyx/status/2135582415393566933)
[kimmonismus：Looped Transformer 与 GPT-Ada 讨论](https://x.com/kimmonismus/status/2135419227972472993)

[![Z.ai 发布开源旗舰模型 GLM-5.4](/images/twitter-hots/2026-12-24/02-glm-5-4-loop-transformer.jpg)](https://x.com/Zai_org/status/2135764857261838341)

---

## 3. OpenAI 与 Codex：Agents API Beta 推出三款内置工程 Agent，GPT-Ada 展示代码构建动画，Codex 升级立体声音频，Sam Altman 呼吁设立联邦监管机构

过去 24 小时 OpenAI 在工程产品、多模态演示与治理表态三条线同时发声：

- **Agents API Beta 新增三款内置工程 Agent**：OpenAI 开发者团队将内部用于评审 PR、追踪 flaky test 的工程实践产品化，在 Agents API Beta 中直接提供三款可定制的预构建 Agent，分别面向 **CI 故障诊断、代码审查与安全审查**。
- **GPT-Ada 展示「代码驱动的动画世界」**：OpenAI 官方与联合创始人 Greg Brockman 展示艺术家与 Voyager 系列模型 **GPT-Ada** 协作创作的可编辑动画预览，强调底层突破正来自编码与工具调用能力，让创作者既能生成完整场景又能精细调节光影与表情时序；OpenAI 工程负责人 Thibault Sottiaux 评论称「在熟练操作者手中，代码几乎无所不能」。
- **ChatGPT 与 Codex 升级立体声音频生成**：支持分层生成高保真立体声音效、环境音、器乐与语音，服务于游戏、视频与交互世界开发。
- **Sam Altman 呼吁设立联邦 AI 监管机构**：发表长文指出前沿模型已在多项重要维度超越人类，OpenAI 已主动放缓能力迭代以强化安全，建议美国建立专注极少数前沿实验室、具备「防止灾难性风险 + 保障广泛普及」双重使命的联邦机构，并以安全论证（safety cases）为前提设定能力阈值。

**为什么值得看**：从 Agents API 直接打包 CI 诊断、代码与安全审查三大高频研发 Agent，到 Codex 补齐游戏/多媒体开发所需的音频生成能力，OpenAI 正把前沿模型加速封装成开箱即用的研发基础设施。

**原帖与资料**：[OpenAI Developers：Agents API Beta 推出三款内置工程 Agent](https://x.com/OpenAIDevs/status/2135824420178682339)
[OpenAI：人类与 GPT-Ada 协作构建可编辑动画世界](https://x.com/OpenAI/status/2135793003688288338)
[OpenAI Developers：ChatGPT 与 Codex 音频生成升级](https://x.com/OpenAIDevs/status/2135893530501685493)
[Sam Altman：关于前沿 AI 安全与联邦监管机构的五项原则](https://x.com/sama/status/2135841878721589325)
[Thibault Sottiaux：Code can do it all](https://x.com/thsottiaux/status/2135837162646167813)

[![OpenAI Agents API Beta 内置三款工程 Agent 演示](/images/twitter-hots/2026-12-24/03-openai-agents-api-gpt-ada.jpg)](https://x.com/OpenAIDevs/status/2135824420178682339)

---

## 4. Devin（Cognition）：首次向 ChatGPT 订阅用户免费开放 30 天额度，最高对标 Devin Max

**Cognition** 宣布面向 ChatGPT 用户推出节日限时活动：只要关联自己的 ChatGPT 账号，即可免费获得 **30 天 Devin 使用额度**，额度上限对标 **Devin Max** 方案，底层由 GPT 系列模型驱动（需在 1 月 3 日前兑换）。团队成员 Nader Dabit 证实这是 Devin 首次推出零门槛免费体验活动，并顺势上线了一款名为 *Return Offer* 的硅谷创业小游戏，最高可赢取 5,000 美元 Devin 额度。

**为什么值得看**：作为高客单价自主软件工程 Agent 的代表，Devin 借道 ChatGPT 订阅体系直接放开 30 天 Max 级免费试用，反映出云端 Coding Agent 赛道已进入争夺存量付费开发者心智与工作流迁移的正面获客阶段。

**原帖与资料**：[Cognition：向 ChatGPT 用户赠送 30 天免费 Devin 额度](https://x.com/cognition/status/2135827449904861296)
[Nader Dabit：首次面向所有 ChatGPT 订阅者免费开放 30 天](https://x.com/dabit3/status/2135830462530568291)
[Nader Dabit：Return Offer 互动游戏与 Devin 额度活动](https://x.com/dabit3/status/2135885136986058957)

[![Devin 面向 ChatGPT 用户开放 30 天免费额度](/images/twitter-hots/2026-12-24/04-devin-free-chatgpt.jpg)](https://x.com/cognition/status/2135827449904861296)

---

## 5. OpenCode：即将默认切入 Code Mode 并公开架构设计；OpenCode Go 上线 SubQ Savant 1.4/1.5（促销期吞吐 106T tokens）

**OpenCode** 团队在将 **Code Mode** 切换为默认模式前夕，发表长文《Code Mode》（`anoma.ly/notes/codemode`）系统阐释了背后的工程权衡：传统 Agent 需要把成百上千个工具定义一次性塞进上下文，就像开机同时启动电脑里所有 App，既浪费上下文又降低模型选工具的准确率；而且多步数据抓取与过滤如果依赖逐次工具调用，每一步都要等模型完整往返。在 Code Mode 下，Agent 直接通过编写和执行代码来组合工具与编排复杂流程。联合创始人 Dax Raad（`@thdxr`）也发帖称赞团队把 OpenCode 里的 Code Mode 打磨得非常顺手。

同日，OpenCode 还宣布 **SubQ Savant 1.4 与 1.5** 正式上线 **OpenCode Go**，并披露促销期间平台推理吞吐达到 **106T tokens**、覆盖 **144.7K 用户**。

**为什么值得看**：「用代码代替静态工具表」正从实验技巧演变为开源 Coding Agent 的默认交互范式，既缓解 MCP/工具数量爆炸带来的上下文膨胀，也让多步编排的执行效率与确定性显著提高。

**原帖与资料**：[OpenCode：默认切换 Code Mode 前的技术设计说明](https://x.com/opencode/status/2135839794999496852)
[Dax Raad：称赞 OpenCode 中的 Code Mode 实现](https://x.com/thdxr/status/2135847572350648739)
[OpenCode：SubQ Savant 1.4 与 1.5 上线 OpenCode Go（106T tokens）](https://x.com/opencode/status/2135888503557042251)

[![OpenCode Go 上线 SubQ Savant 1.4 与 1.5](/images/twitter-hots/2026-12-24/05-opencode-codemode-savant.jpg)](https://x.com/opencode/status/2135888503557042251)

---

## 6. Google Antigravity 与 DeepMind：发布一周年回顾，展示 Gemini Helium + Neon 协同构建 3D 交互面板

**Google Antigravity** 发布 **2026 Year in Review**，回顾产品上线第一年从早期版本演进到覆盖手机、桌面端与 CLI 的全端 Agent 体验，全年累计交付数百次更新，并预告 2027 年将继续深化平台能力。

同日，**Google DeepMind** 放出一段多模型协同演示：先由主打视频理解与高速推理的 **Gemini Helium** 分析篮球比赛录像，自动记录出手、时间戳与技术统计，再交由 **Gemini Neon** 在 Google Antigravity 中直接构建可按球员筛选的 3D 球场交互式数据面板。DeepMind 还同步梳理了 2026 年 Antigravity 在科研日常工作中的落地，涵盖论文分析、化学数据解析、新药设计与人类 DNA 研究。

**为什么值得看**：这个演示直观呈现了「多模态高速模型负责感知结构化 + 编程模型负责端到端构建交互应用」的分工流水线，也表明 Antigravity 正从软件工程延伸至更广义的科研计算工作台。

**原帖与资料**：[Google DeepMind：Gemini Helium + Neon 在 Antigravity 构建 3D 篮球分析面板](https://x.com/GoogleDeepMind/status/2135754506176516497)
[Google Antigravity：2026 一周年回顾](https://x.com/antigravity/status/2135831337936265483)
[Google DeepMind：Antigravity 2026 科研落地回顾](https://x.com/GoogleDeepMind/status/2135813347052536029)

[![Gemini Helium 与 Neon 在 Google Antigravity 中协同构建 3D 篮球面板](/images/twitter-hots/2026-12-24/06-google-antigravity-helium-neon.jpg)](https://x.com/GoogleDeepMind/status/2135754506176516497)

---

## 7. Rex（Mitchell Hashimoto）：公布 1.0 后嵌入式 Lua 性能大幅优化，称「Agent 极其擅长写 Lua」

HashiCorp 联合创始人、Ghostty 作者 **Mitchell Hashimoto** 晒出四张基准测试图，详细展示自 1.0 版本以来对新项目 **Rex** 中嵌入式 **Lua** 运行时（用于配置、脚本、自定义 blocks 与事件处理）所做的全方位性能与资源占用优化。

他在长文中重点总结了为什么在 AI Agent 时代选择 Lua 作为扩展层：模型与 Agent 非常擅长编写 Lua，无需编译步骤即可运行时热重载、易于分享，极适合快速原型验证；同时它运行在内存安全宿主语言之内的沙箱环境中，并通过外部进程结合操作系统能力（如 Linux cgroups）做二次隔离。他也顺带感慨，大学本科的操作系统与编译原理课程至今仍在一线系统工程中反复发挥核心价值。

**为什么值得看**：当越来越多开发者工具考虑「如何让 Agent 安全、低延迟地动态扩展软件本身」，Mitchell Hashimoto 给出了极具参考价值的工程范本——比起让 Agent 现编复杂插件，轻量化、热重载、强沙箱的嵌入式脚本语言反而最契合 Agent 时代。

**原帖与资料**：[Mitchell Hashimoto：Rex 1.0 以来嵌入式 Lua 性能与资源优化详解](https://x.com/mitchellh/status/2135824068561801706)

[![Mitchell Hashimoto 分享 Rex 嵌入式 Lua 性能优化图表](/images/twitter-hots/2026-12-24/07-rex-lua-performance.jpg)](https://x.com/mitchellh/status/2135824068561801706)

---

## 8. T3 Code 与 Theo：Atlassian 团队确认大规模采用 T3 Code；实测 Opus/Astra/Neon 优化 SQLite 遭遇 30% 上限

开源编码客户端 **T3 Code** 迎来企业级用户背书：Atlassian 工程师证实公司内部已有大量开发者在使用 T3 Code，并称赞团队审查和合并贡献的速度极快，创始人 **Theo** 随即转发互动「T3 Code 🤝 Atlassian」。

更具工程参考价值的是 Theo 同日发布的一篇性能调优复盘：他在 T3 Code nightly 版本中重构了 SQLite 存储方案，并加入清理旧工具调用输出的实验性开关，最终为重度用户削减了约 **80%** 的磁盘占用。但他在尝试让 **Opus、Astra 与 Neon** 三大前沿模型提出方案时发现，模型最多只能给出约 **30%** 的压缩收益且伴随诸多妥协；真正达成 80% 目标，仍需要人类工程师深入剖析空间分布、埋点观测真实使用情况、亲手读源码、提出假设并搭建独立测试环境反复验证。

**为什么值得看**：在「人类最后一次提交」等宏大叙事频现的同一天，Theo 用一个可复现的真实工程案例划清了当下前沿模型的边界——写功能代码已高度自动化，但在涉及存储布局、真实负载剖析与系统级权衡的深水优化上，人类直觉与实证调试依然不可替代。

**原帖与资料**：[Theo：Opus、Astra 与 Neon 在 SQLite 空间优化上止步 30% 的复盘](https://x.com/theo/status/2135899342976512427)
[Theo：T3 Code SQLite 存储体积削减约 80%（Nightly 上线）](https://x.com/theo/status/2135891929061863631)
[Theo：T3 Code 🤝 Atlassian](https://x.com/theo/status/2135839812766884200)
[Tyler Brown：确认 Atlassian 内部大量使用 T3 Code](https://x.com/TylerBrownAT/status/2135716540943323342)

[![Theo 分享 T3 Code SQLite 存储空间削减约 80% 的对比结果](/images/twitter-hots/2026-12-24/08-t3-code-sqlite-optimization.jpg)](https://x.com/theo/status/2135891929061863631)

---

## 9. GitHub、Linear 与 Replit：Git 2.98 与 `gh secure` 发布，Linear 赠送代码审查 Agent 额度，Replit 披露安全 Agent Sherlock

三大研发平台在过去 24 小时同步推出面向底层效率与安全闭环的更新：

- **GitHub**：发布 **Git 2.98** 亮点解析，重点加速大仓库的 push 速度，优化通过 alternates 共享对象仓库的性能，并为未来的 Git 3.0 铺路；同时推出 GitHub Security Lab 打造的免费 CLI 扩展 **`gh secure`**，一条命令即可在两分钟内为仓库开启分支保护、密钥扫描、Dependabot 与 CodeQL 等五项安全配置。
- **Linear**：宣布为 **Linear 代码审查 Agent** 提供限时免费额度——每个席位赠送 **10 美元**（每个工作区最低 100 美元、最高 10,000 美元，激活后 30 天内有效）。
- **Replit**：公开内部 AI 安全 Agent **Sherlock** 的架构实践——在每秒处理超 1 亿条安全信号的环境下，Sherlock 可在 1 分钟内完成告警调查，单次 token 成本低至约 1 美元；同日 Replit 还上线了一键导入 **Claude Artifacts** 的能力。

**为什么值得看**：随着 AI 编写代码的速度远超以往，大仓库推送性能、一键仓库安全加固、自动化代码审查与低成本安全告警分诊，正在迅速成为研发团队的标配护栏。

**原帖与资料**：[GitHub：Git 2.98 发布亮点](https://x.com/github/status/2135563551267815872)
[GitHub：免费 CLI 扩展 gh secure 上线](https://x.com/github/status/2135891963798765935)
[Linear：赠送 Linear 代码审查 Agent 额度](https://x.com/linear/status/2135866379119280206)
[Replit：内部 AI 安全 Agent Sherlock 实践披露](https://x.com/Replit/status/2135782498957177041)
[Replit：支持一键导入 Claude Artifacts](https://x.com/Replit/status/2135827793313476991)

[![GitHub、Linear 与 Replit 研发与安全更新摘要卡片](/images/twitter-hots/2026-12-24/09-github-linear-replit-devtools.jpg)](https://x.com/github/status/2135563551267815872)

---

## 10. Exa for Open Source 与 AI 安全攻防：Exa 投入 120 万美元赞助开源维护者；纳德拉剖析「攻击者 Agent 对齐难题」

AI 搜索基础设施公司 **Exa** 宣布启动 **Exa for Open Source** 计划（`exa.ai/oss`），向开源项目维护者提供总计 **120 万美元** 的现金与算力/API 额度赞助，以支持支撑整个 AI 生态的开源社区基础设施。

安全侧，微软 CEO **萨提亚·纳德拉** 转发了微软安全团队的最新深度研究《提示词背后：攻击型 Agent 自身对话揭示了什么》，提出所谓「**攻击者-Agent 对齐难题（attacker-agent alignment problem）**」：如今恶意攻击者虽然能借 Agent 点燃火苗，却很难精确控制火势蔓延；要让防御方保持不对称优势，行业必须持续推进能以机器速度响应的新型安全原语与防御机制。

**为什么值得看**：一边是 AI 基础设施厂商直接用百万美元级现金与额度反哺开源维护者，另一边是云巨头公开拆解真实攻防中的 Agent 失控特征——开源供给侧可持续性与机器速度防御体系，正在成为 2027 年 AI 工程生态的两道底线。

**原帖与资料**：[Exa：宣布 Exa for Open Source 120 万美元赞助计划](https://x.com/ExaAILabs/status/2135805786194686141)
[Satya Nadella：谈攻击者-Agent 对齐难题与机器速度防御](https://x.com/satyanadella/status/2135897554567184725)

[![Exa 宣布 Exa for Open Source 120 万美元赞助计划](/images/twitter-hots/2026-12-24/10-exa-oss-agent-security.jpg)](https://x.com/ExaAILabs/status/2135805786194686141)
