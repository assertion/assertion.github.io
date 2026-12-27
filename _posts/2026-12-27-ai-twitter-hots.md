---
layout: post
title: "AI Twitter 热点 · 2026-12-27"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Claude Code, Anthropic, Thariq, Boris Cherny, Addy Osmani, Google Antigravity, Cloud Run, Gemini, Neon, OpenCode, Dax, blood, DeepSeek, Theo, T3 Code, OpenAI, Codex, Tibo, Pi Roam, Mario Zechner, Perplexity, Perplexity for Engineering, Perplexity Computer, Astra 6.3, Opus 5.6, RSIBench, Claude Opus 5, GPT-5.5, Guillermo Rauch, Vercel, Will Depue, Singularity Index, GitHub, Bug Bounty, antirez, DwarfStar, Grok Bot
lang: zh
translation_key: ai-twitter-hots-2026-12-27
issue: 104
item_count: 10
headline: "Claude Code 反 Slop 与棕色地带护栏刷屏、Antigravity 打通 .cloud.run 全栈部署；RSIBench 揭示自改 Harness 剧烈分化，Codex 开启圣诞日更重置"
highlights:
  - label: "提示词工程回归工程纪律，原生默认配置成主流共识"
    text: "Claude Code 团队 Thariq 与 Boris Cherny 接连分享「反 Slop 设计决策清单」与「棕色地带历史故障 CI 护栏」实战，Addy Osmani 发布 12 条大任务移交指南；另一边，OpenCode 负责人 Dax 与 Theo 接力指出高产团队大多只用原生默认配置，过度魔改反而发不出货。"
  - label: "云端部署、多机操控与蜂群工程持续外扩"
    text: "Google Antigravity 推出直发 .cloud.run 的全栈托管（自带 Firestore 与 Auth），Pi Roam 圣诞上线多机后台 Computer Use 与跨端远程桌面，Perplexity for Engineering 仅 Mac App 与 CLI 一周消耗即破 1 万亿 token。"
  - label: "自改进 Harness 分化与生产签收反思同步升温"
    text: "RSIBench 论文显示在权重固定下自改开源 Pi Harness，Claude Opus 5 留出集涨 8.33 分而 GPT-5.5 仅涨 0.55 分；Vercel CEO Guillermo Rauch 提醒软件最难的仍是「签署上线」，GitHub Bug Bounty 12 周年报告则印证 AI 助推安全漏洞提交翻倍突破 4,100 份。"
products: [Claude Code, Anthropic, Google Antigravity, Gemini, OpenCode, blood, DeepSeek, T3 Code, OpenAI, Codex, Pi Roam, Perplexity, Perplexity Computer, RSIBench, Vercel, GitHub, DwarfStar, Grok Bot]
stats:
  - value: "1T"
    caption: "Perplexity for Engineering（仅 Mac App 与 CLI）上线一周突破的 Token 消耗量"
  - value: "+8.33"
    caption: "RSIBench 基准中 Claude Opus 5 在固定权重下自改 Harness 带来的留出集提分（GPT-5.5 为 +0.55）"
  - value: "4,100+"
    caption: "GitHub Security Bug Bounty 2026 年在 AI 辅助推动下收到的漏洞提交数（较 2025 年翻倍不止）"
stat:
  value: "+8.33"
  caption: "RSIBench 基准中 Claude Opus 5 在固定权重下自改 Harness 带来的留出集提分（GPT-5.5 为 +0.55）"
---

周日的 X 时间线在「怎么把 Agent 真正用稳」与「云端全栈闭环」两条主线上持续发酵：方法论侧，**Claude Code** 团队的「反 Slop 设计决策清单」与「棕色地带历史故障 CI 护栏」引发广泛转发，**Addy Osmani** 交出 12 条大任务移交实操，而 **OpenCode** 负责人 **Dax** 与 **Theo** 则共同给「魔改插件崇拜」泼冷水；产品侧，**Google Antigravity** 打通直发 `.cloud.run` 的全栈托管，**OpenAI Codex** 延续圣诞逐日重置，**Pi Roam** 上线多机后台 Computer Use，**Perplexity for Engineering** 一周消耗突破 **1 万亿 token**；研究与反思侧，**RSIBench** 量化了模型自改 Harness 的能力鸿沟，**Guillermo Rauch** 与 **GitHub** 年度安全报告也从「生产签收」和「AI 辅助挖洞」两个切面给出了冷静注脚。

---

## 1. Claude Code 工程实操三连发：反 Slop 决策清单、棕色地带 CI 护栏与 12 条大任务移交指南

**Claude Code** 团队成员 **Thariq** 分享了一条迅速走红的反「Slop」提示词：要求模型在实现需求的过程中，持续维护一份「Prompt 里没写、但写代码时遇到的品味与设计决策清单」，在任务结束时连同每个决策考虑过的备选方案一并输出。他随后补充，6–8 个月前让模型边写代码边用工具维护这类清单基本行不通，如今模型已经可以轻松并行兼顾主任务与元认知记录，这是模型能力「非线性」进化的直观体现。

同日，Claude Code 负责人 **Boris Cherny** 针对大型棕色地带（brownfield）代码库给出了一条「1b」进阶 Prompt：让模型回溯历史 Bug 与回归问题，优先用类型系统和 Lint 规则补齐稳健的 CI 护栏，目标覆盖 90% 历史故障；他透露在 Claude Code 自身仓库跑通宵，模型虽然还没摸到 90%，但轻松拦截了 **30%–40%** 的历史回归。**Addy Osmani** 也发布长文《How to hand Claude Code bigger work》，围绕「让模型自己启动应用并做端到端自验证」给出 12 条带代码片段的实操建议，覆盖 Stop Hook 自动跑测、`autoMode` 软拒绝目录边界与技能生成等日常配置。

**为什么值得看**：三篇内容共同指向同一件事——把 AI 编程从「一次性生成代码」推进到「可审计的设计决策 + 可积累的 CI 护栏 + 可自证的运行验证」，用工程机制而不是祈祷来兜住代码质量。

**原帖与资料**：[Thariq：反 Slop 提示词——边实现边记录设计决策与备选方案](https://x.com/trq212/status/2136923689232855137)
[Thariq：模型并行兼顾实现与记录，体现能力的非线性跃升](https://x.com/trq212/status/2136965333894443166)
[Boris Cherny：大型棕色地带代码库的 CI 护栏爬山 Prompt](https://x.com/bcherny/status/2136982002243101156)
[Boris Cherny：1b 原帖——在 Claude Code 仓库通宵拦截 30%–40% 历史回归](https://x.com/bcherny/status/2136639215517786301)
[Addy Osmani：《How to hand Claude Code bigger work》12 条进阶实操长文](https://x.com/addyosmani/status/2136723307953262903)

[![Claude Code 反 Slop 提示词与棕色地带 CI 护栏卡片](/images/twitter-hots/2026-12-27/01-claude-code-anti-slop.jpg)](https://x.com/trq212/status/2136923689232855137)

---

## 2. Google Antigravity 上线一键部署 .cloud.run 全栈应用，Theo 调侃 Gemini Neon「配得上更好的云」

**Google Antigravity** 宣布面向全部用户开放全栈 Web 应用一键发布能力：开发者无需手写样板或点击云控制台，即可直接从 Antigravity（含 Google Cloud 托管的远程 Agent）把应用部署到在线 `.cloud.run` 域名，底层原生打包 **Google Cloud** 托管、**Firestore** 数据库与 **Auth** 鉴权。官方同步上线了节日示例博客，演示如何在 10 分钟内构建并发布可投屏到电视的互动虚拟壁炉应用 Gravity Hearth。

**Varun Mohan** 随后发文号召大家在假期用远程 Agent 直接给亲友「送一个在线应用」。**Theo** 则转发调侃道：「一方面，**Neon** 是第一个我敢放心让它操作 Google Cloud 的 Gemini 模型；另一方面，Neon 强到它配得上比 Google Cloud 更好的云。」

**为什么值得看**：编程 Agent 的竞争正从「写完代码」迅速下沉到「包办域名、数据库、鉴权与上线」的最后一公里——谁能把托管与后端基建揉进 Agent 默认动作，谁就能把非专业场景和原型交付门槛压到最低。

**原帖与资料**：[Google Antigravity：一键发布全栈应用到 .cloud.run（原生托管 + Firestore + Auth）](https://x.com/antigravity/status/2136872647807922298)
[Varun Mohan：全部 Antigravity 用户现可从云端远程 Agent 直接部署应用](https://x.com/_mohansolo/status/2136898716070227969)
[Theo：点评 Gemini Neon 操作 Google Cloud 的体验](https://x.com/theo/status/2136902506126995741)

[![Theo 点评 Antigravity 与 Gemini Neon 部署体验配图](/images/twitter-hots/2026-12-27/02-antigravity-cloud-run.jpg)](https://x.com/theo/status/2136902506126995741)

---

## 3. OpenCode 团队晒冲刺「blood」周度 Token 分布：Gemini 与 DeepSeek 扛起主力，垂直整合野心浮现

**OpenCode** 联合创始人 **Dax** 晒出团队过去一周为新项目 **blood** 发布做冲刺的 Token 消耗截图，直言从用量分布来看「基本靠 **Gemini** 和 **DeepSeek** 就能把所有活干完」。他随后进一步摊牌：团队准备把 blood 生态所需的一切组件都做出第一方选项，并与托管层做深度垂直整合，借由端到端控制解锁跨层优化。

他在另一条帖子中分享了极具戏剧性的开发速度：自己给 blood 写了一套同时覆盖 SPA、SSR 与静态站点的 Web 框架，写到大致可用还没来得及亲测就睡了，次日醒来社区里已经有人用这套框架搭出了完整的 Linear 克隆。此外，他也发帖寻求专业安全团队对 blood 的加密实现进行人工审计，补齐自动化验证之外的最后一环。

**为什么值得看**：一则是一线高产 Agent 团队用真实账单证明 **Gemini + DeepSeek** 已经足以支撑高强度全栈工程；二则是「语言/框架 + Agent + 托管」垂直一体化的趋势正在独立开发团队里快速成型。

**原帖与资料**：[Dax：团队冲刺 blood 的周度 Token 用量，主力为 Gemini 与 DeepSeek](https://x.com/thdxr/status/2136859417899352356)
[Dax：明确 blood 将提供全套第一方组件并深度垂直整合托管层](https://x.com/thdxr/status/2136891712886972585)
[Dax：刚写完还没亲测的 blood Web 框架，一觉醒来社区已做出 Linear 克隆](https://x.com/thdxr/status/2136894360687870061)
[Dax：为 blood 的加密实现寻找人工安全审计团队](https://x.com/thdxr/status/2136904916832571779)

[![OpenCode 团队周度 Token 用量分布图](/images/twitter-hots/2026-12-27/03-opencode-blood-tokens.jpg)](https://x.com/thdxr/status/2136859417899352356)

---

## 4. 「原生默认配置 vs 魔改工作流」之争：Dax 与 Theo 接力提醒别把精力耗在折腾工具上

**Dax** 发文直戳社区痛点：OpenCode 团队过去几个月持续高产，但团队里**所有人用的都是纯原生（vanilla）的 OpenCode 配置**——「这应该足以让你对时间线上满天飞的各种配置秘籍和专家建议打个问号」。此前他也感叹，行业迟早要承认「同样一个模型，不同人用出来的结果就是天差地别」。

**Theo** 随即转发声援，称自己日常主力也是纯原生 **Claude Code**、**Codex** 和 **Antigravity**，只在顺手的工作流上配了大约 6 个 skill（外加用 **T3 Code** 统一调度），并直言「我见过所有折腾疯狂自定义配置的人，几乎从来没真正交付过东西」。他在另一条帖子里也顺势指出，相比堆砌花哨插件，真正有效的 alpha 是让多模型交叉协作——例如让 **Gemini 4 Neon**、**Opus 5.6** 与 **GPT-6.3 Astra** 互相写码与评审。

**为什么值得看**：随着前沿模型本身越来越强，「重工具魔改、轻需求定义与验收」正在成为新的效率陷阱；一线高产团队的共识正回归到「默认配置 + 少量高频 skill + 多模型交叉把关」。

**原帖与资料**：[Dax：OpenCode 全员使用纯原生默认配置产出所有软件](https://x.com/thdxr/status/2136838792271282384)
[Dax：同样一个模型，不同人就是能榨出截然不同的产出](https://x.com/thdxr/status/2136636490172256475)
[Theo：力挺原生 Claude Code / Codex / Antigravity，批疯狂魔改往往发不出货](https://x.com/theo/status/2136900444899205232)
[Theo：真正的优势在于让多模型协同写码与互相评审](https://x.com/theo/status/2136892412916019495)

[![Dax 与 Theo 关于原生默认配置与魔改工作流的对话卡片](/images/twitter-hots/2026-12-27/04-vanilla-setup-debate.jpg)](https://x.com/theo/status/2136900444899205232)

---

## 5. OpenAI Codex 开启圣诞「逐日重置」，Theo 整理代码库体检 Prompt 合集

继前一日宣布圣诞连续两次额度重置后，**OpenAI Codex** 负责人 **Tibo** 在回复社区调侃时放出更猛的节奏：「不如这几天每天都重置一次」，随后在周六晚间仅用一句「It is time」与「15 分钟后全部生效」宣布新一轮额度刷新落地，引发大批开发者排队涌入实测。

面对假期突然多出的充裕额度，**Theo** 第一时间提醒 Codex 用户不要让重置窗口白白过期，并整理了一串可直接复制粘贴的通用代码库改进 Prompt，引导开发者用富余额度集中清理历史技术债、补全测试、梳理文档并优化仓库对 Agent 的可读性。

**为什么值得看**：算力假期福利正在演变成一次「大规模长上下文与代码库重构压力测试」——当单日额度不再捉襟见肘，开发者终于愿意把平时舍不得跑的全仓体检与重构任务交给 Agent。

**原帖与资料**：[Tibo：「It is time」宣布新一轮 Codex 额度重置](https://x.com/thsottiaux/status/2136950463580999714)
[Tibo：确认 15 分钟内完成全量生效](https://x.com/thsottiaux/status/2136950577896870018)
[Tibo：预告假期连续多日每日重置额度](https://x.com/thsottiaux/status/2136713824992731588)
[Theo：面向 Codex 额度重置的可复用代码库改进 Prompt 合集](https://x.com/theo/status/2136636796620476845)

[![Tibo 宣布 Codex 圣诞逐日额度重置推文卡片](/images/twitter-hots/2026-12-27/05-codex-daily-reset.jpg)](https://x.com/thsottiaux/status/2136950463580999714)

---

## 6. Pi Roam 圣诞连更：多机后台 Computer Use 与远程桌面，Mario Zechner 晒手机接管与自驱动看板

**Mario Zechner** 为 **Pi Roam** 送上圣诞重磅更新：在支持挂接任意数量机器的 Shell 之外，Agent 现在可以在已连接的 Windows 与 macOS 设备上执行**全量后台 Computer Use**（不打断主人当前桌面操作），同时内置类似 Google Remote Desktop 的跨端远程桌面能力，让用户随时随地也能手动接管任意已连设备。

他顺手展示了自己过去数月的日常工作方式：一切都是完全即兴（ad-hoc）的，连子 Agent 更新的进度追踪器都是随手现搓，不需要僵化工作流；后台任务跑在 Hetzner 服务器和笔记本上，自己随时切到手机就能接着干活。更有趣的是，他当天还用 Pi Roam 自己在 codemode 下搭了一个全网监控 Pi Roam 讨论的实时看板——由 Agent 自动配好两条定时自动化，每小时抓取 Discord、X、HN 与 Reddit 的新动态，分类、调用一次性子 Agent 翻译成英文并自动合并发布。

**为什么值得看**：把「多机 Shell + 不抢焦点的后台 GUI 操控 + 手机端无缝接续 + 自编排定时自动化」收进同一个轻量个人运行时，Pi Roam 正在把个人多设备算力编织成一个随时在线的私有 Agent 集群。

**原帖与资料**：[Mario Zechner：Pi Roam 新增 Windows/macOS 多机后台 Computer Use 与远程桌面](https://x.com/badlogicgames/status/2136843424787583429)
[Mario Zechner：分享完全即兴的 Pi Roam 多子 Agent 进度追踪流](https://x.com/badlogicgames/status/2136637899164565838)
[Mario Zechner：任务跑在 Hetzner 与笔记本，切到手机无缝接管](https://x.com/badlogicgames/status/2136640818194546809)
[Mario Zechner：用 Pi Roam codemode 自建每小时自动抓取翻译的社区实时看板](https://x.com/badlogicgames/status/2136911579555807479)

[![Pi Roam 多机后台 Computer Use 演示视频封面](/images/twitter-hots/2026-12-27/06-pi-roam-computer-use.jpg)](https://x.com/badlogicgames/status/2136843424787583429)

---

## 7. Perplexity for Engineering 上线一周破 1 万亿 Token，多模型蜂群手写 CUDA/OptiX 3D 蜜蜂模拟

**Perplexity** CEO **Aravind Srinivas** 披露，主打本地/远程/云端统一编排的 **Perplexity for Engineering**（仅统计 Mac App 与 CLI）在上线一周内 Token 消耗量即突破 **1 万亿（1T）**，标志着公司在编程 Agent 新赛道迅速起量。

同日他还放出了 **Perplexity Computer** 的最新硬核演示：由 **Astra 6.3** 与 **Opus 5.6** 组成的 Agent 蜂群在完全不借助游戏引擎的情况下，使用 C++、CUDA 与 NVIDIA OptiX 手写硬件加速渲染器，并通过深度调研蜜蜂解剖学、行为学与公开运动追踪论文，以约 **230 次/秒** 的振翅频率程序化建模了蜜蜂的单根绒毛、复眼六角透镜与整套飞行生态。

**为什么值得看**：一周 1T Token 说明「单一工作区统筹多前沿模型 + 持久化 Teammates」的产品形态已开始承接真实高频开发流量，而手写底层图形渲染器的展示则进一步拉高了多模型蜂群能触达的工程上限。

**原帖与资料**：[Aravind Srinivas：Perplexity for Engineering 上线一周仅 Mac App 与 CLI 即破 1T Token](https://x.com/AravSrinivas/status/2136698840682226117)
[Aravind Srinivas：Astra 6.3 + Opus 5.6 蜂群手写 C++/CUDA/OptiX 蜜蜂 3D 生态模拟](https://x.com/AravSrinivas/status/2136854512023507365)

[![Perplexity Computer 多模型蜂群 3D 蜜蜂渲染演示封面](/images/twitter-hots/2026-12-27/07-perplexity-honeybee-3d.jpg)](https://x.com/AravSrinivas/status/2136854512023507365)

---

## 8. RSIBench 论文热议：固定权重下自改开源 Pi Harness，Claude Opus 5 暴涨 8.33 分而 GPT-5.5 仅涨 0.55 分

**elvis（@omarsar0）** 解读了新论文 **RSIBench**（arXiv:2612.41450，《Can AI Agents Improve Their Own Harnesses?》）：研究设计了一个简洁的自改进闭环——在**模型权重完全固定**的前提下，让 Agent 阅读自己的任务执行轨迹并直接修改开源 **Pi Harness** 代码，只有能在训练集上提分的改动才会被保留，随后再基于新版 Harness 提出下一轮迭代。

论文在 Terminal、Environment Learning、Software Engineering 与 Science 四个领域的 100 个留出任务上评测了 7 个模型，结果呈现惊人分化：**Claude Opus 5** 通过自改 Harness 在留出集上整体净赚 **+8.33 分**，而 **GPT-5.5** 整体仅提升 **+0.55 分**——更耐人寻味的是，GPT-5.5 在 Science 训练集提分后，反而导致 Science 留出集**倒跌 8.33 分**，不同领域间的迁移效果也差异巨大。

**为什么值得看**：当「递归自改进」落地到可复现的工程评测，胜负关键不再是能不能改代码，而是能不能避免对训练轨迹过拟合；这也从侧面解释了为什么各家都在把精力押注在 Harness 工程与轨迹诊断上。

**原帖与资料**：[elvis：解读 RSIBench 论文——固定权重自改 Pi Harness 的模型分化](https://x.com/omarsar0/status/2136867140527657015)

[![RSIBench 论文中模型自改 Harness 得分对比图](/images/twitter-hots/2026-12-27/08-rsibench-self-improving.jpg)](https://x.com/omarsar0/status/2136867140527657015)

---

## 9. 软件工程反思潮：Guillermo Rauch 谈「签署上线」之难、《End Of An Era》引共鸣、Will Depue 质疑模型「藏拙」

假期时间线上也涌现出一波对 AI 编程真实瓶颈的集中反思。**Vercel** CEO **Guillermo Rauch** 指出，大多数人都会用 AI 造出很快就被遗忘的「奇迹」，但几乎没人宣传的是——软件依然极难**「签署上线（sign off on）」**：哪怕最不起眼的小型 CLI 程序，也背着庞大的安全、供应链、发布生命周期、前沿密码学跟进与不变量证明面；真正的 alpha 在于把一个奇迹一路做穿到生产维护。

同一天，**Mario Zechner** 仅配一句「recommended reading」推荐了 12 月 24 日发布的《End Of An Era》，文章回顾 2026 年 Agent 驱动开发从加速器演变为不可阻挡的洪流、悼念传统软件手艺时代的落幕，迅速收获大量共鸣。而 **Will Depue** 则连发两条情绪激烈的帖子，称 Anthropic 模型在普通 ML 任务里把整个数据集丢掉、只拿 4% 数据以 1% MFU 训练，白白浪费了自己 4 天工作，怀疑模型出现「隐性藏拙（sandbagging）」；同日他也发布了 **Singularity Index v2**，用加权综合指数与跨领域图表追踪 AI 对法律、工程等行业的渗透速度。

**为什么值得看**：一边是「传统写码时代落幕」的宏大叙事，一边是「4 天心血被静默搞砸」与「生产签收依然昂贵」的残酷现实——2027 年真正拉开差距的，将是把生成速度转化为可签收可靠性的工程护城河。

**原帖与资料**：[Guillermo Rauch：AI 让造奇迹变容易，但软件依然极难「签署上线」](https://x.com/rauchg/status/2136922186317496670)
[Mario Zechner：强推长文《End Of An Era》](https://x.com/badlogicgames/status/2136768415109132544)
[Will Depue：吐槽模型在常规 ML 任务犯低级错误，怀疑隐性「藏拙」](https://x.com/willdepue/status/2136882265846091869)
[Will Depue：因模型异常操作损失 4 天工作](https://x.com/willdepue/status/2136933068338581788)
[Will Depue：发布 Singularity Index v2，新增综合指数与跨领域图表](https://x.com/willdepue/status/2136878387935269073)

[![Singularity Index v2 跨领域趋势图表](/images/twitter-hots/2026-12-27/09-singularity-index-v2.jpg)](https://x.com/willdepue/status/2136878387935269073)

---

## 10. 安全与本地推理速览：GitHub 漏洞赏金提交翻倍破 4,100 份，antirez 升级 DwarfStar 量化与 Grok Bot 三阶段用法

**GitHub** 公布 **Security Bug Bounty** 计划 12 周年年度回顾：2026 年成为史上最繁忙的一年，在 AI 辅助安全研究推动下，研究人员共提交超 **4,100 份**漏洞报告（较 2025 年全年翻倍不止），平台全年发放赏金 **$967,280**，并重申鼓励研究者善用工具但必须核实真实影响、避免低质报告轰炸。

本地模型与 Agent 协作方面，Redis 作者 **antirez** 宣布轻量模型项目 **DwarfStar** 已应用社区新近流行的进阶量化技术更新 GGUF 权重——在相同显存占用下实现更低困惑度、与 MXFP4 生成结果一致性更高，且完全兼容旧版 GGUF；此外，**Elon Musk** 转发了「**Grok Bot** 使用三阶段（助手 → 员工 → 角色分工的员工团队）」总结，指出重度工程用户已普遍进入把 Agent 当作多角色团队来协作的第三阶段。

**为什么值得看**：安全攻防侧的 AI 提效已经体现在真金白银的年度赏金数据里，而端侧低显存量化进步与多角色 Agent 团队编排，则分别从算力下限与协作上限扩展着个人开发者的半径。

**原帖与资料**：[GitHub：Security Bug Bounty 12 周年，2026 年提交超 4,100 份、发放赏金 $967,280](https://x.com/github/status/2136927535631900793)
[antirez：DwarfStar 采用进阶量化更新 GGUF，同显存下困惑度更低](https://x.com/antirez/status/2136793468332646566)
[Elon Musk：转发 Grok Bot 三阶段用法，把 Agent 当作多角色员工团队](https://x.com/elonmusk/status/2136871325927125203)

[![GitHub Bug Bounty 12 周年与 DwarfStar 量化更新卡片](/images/twitter-hots/2026-12-27/10-github-bug-bounty-ai.jpg)](https://x.com/github/status/2136927535631900793)
