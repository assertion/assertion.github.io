---
layout: post
title: "AI Twitter 热点 · 2026-12-19"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Gemini 4 Helium, Google DeepMind, Antigravity, GitHub Copilot, Grok Build, Perplexity, Meta, Muse Glimmer 1.5, OpenAI, Etched, Kimi-K3, MLA kernel, Skydive, GPT-6.3 Astra, GPT-Live-1.2, Codex, Anthropic, FlashProve, Rattle, Vercel, Token Pass, OpenCode, LiteLLM, Grok Bot, Cua Driver Live, OpenClaw, CoreWeave, DexTutor
lang: zh
translation_key: ai-twitter-hots-2026-12-19
issue: 96
item_count: 11
headline: "Google 发布 Gemini 4 Helium 席卷编程生态；Meta 开源 30B 本地编程模型 Muse Glimmer 1.5；OpenAI 联手 Etched 28 小时写出 97% 性能上限 Kernel"
highlights:
  - label: "Gemini 4 Helium 全面铺开"
    text: "Google DeepMind 发布主打速度与效率的 Gemini 4 Helium，同步登陆 Google Antigravity、GitHub Copilot、Grok Build 与 Perplexity。在 Antigravity 中，High 思考档追平 Gemini Hydrogen 最高智能分的同时输出 token 减少超 40%，Extra High 编程回合提速最高 2 倍。"
  - label: "Meta 开源 Muse Glimmer 1.5"
    text: "Meta 以 Apache 2.0 协议开源 30B 编程与 agent 模型 Muse Glimmer 1.5 及本地推理包 muse-inference。配合 4-bit 权重与压缩 KV cache，单张消费级 GPU 或受支持的 Mac 即可在 32GB 内存内塞进 1M+ token 上下文。"
  - label: "OpenAI × Etched 写底层 Kernel"
    text: "OpenAI 与芯片公司 Etched 合作，让模型在训练数据之外的全新定制芯片架构上，仅用 28 小时从零编写并优化 Kimi-K3 MLA kernel，最终跑出预估性能上限的 97%。"
products: [Google DeepMind, Gemini 4 Helium, Google Antigravity, Meta, Muse Glimmer 1.5, OpenAI, Etched, Anthropic, FlashProve, Rattle, Vercel, OpenCode, LiteLLM, Grok Bot, Cua, OpenClaw, CoreWeave, DexTutor]
stats:
  - value: "97%"
    caption: "OpenAI 与 Etched 用模型在 28 小时内写出的 Kimi-K3 MLA kernel 达到的预估性能上限"
  - value: "1M+"
    caption: "Meta Muse Glimmer 1.5 在 32GB 内存下可装入的本地上下文 token 长度"
  - value: "11"
    caption: "本期收录的讨论条数"
stat:
  value: "97%"
  caption: "OpenAI 与 Etched 用模型在 28 小时内写出的 Kimi-K3 MLA kernel 达到的预估性能上限"
---

周六的时间线迎来模型与基础设施的密集碰撞。「快、省、强」的新一代主力模型同日登场：Google DeepMind 推出 Gemini 4 Helium 并迅速铺进 Google Antigravity、GitHub Copilot、Grok Build 与 Perplexity；Meta 则以 Apache 2.0 开源 30B 本地编程模型 Muse Glimmer 1.5，用 4-bit 量化与压缩 KV cache 把 1M+ 上下文塞进 32GB 内存，让消费级本机也能扛起大仓库与长工具链。

底层算力与系统工程同样爆出硬核进展。OpenAI 与 Etched 联手展示了 AI 在 28 小时内为训练数据之外的定制芯片从零写出 Kimi-K3 MLA kernel、并优化到理论上限 97% 的实战；同日 OpenAI 还公布了 Skydive (computer) 支持 Windows、ChatGPT 交互式 MDX 运行时靠 Codex 并行性能剖析将翻倍 CPU 开销压回低个位数、GPT-Live-1.2 实时视频 API，以及关于「研究员已难以看清 Codex 关键决策」的人类监督研究。Anthropic 一边开源提速最高 30 倍的可证明推理原型 FlashProve，一边因 12 月 17 日放出的形式化验证语言 Rattle 引发社区持续实测与 Wasm 浏览器编译器衍生开发。

工具链与生态侧也在加速向企业治理、低门槛配额与跨领域扩展演进：Vercel 推出 Hobby 档 $5/月即可获得最高 $100 token 额度的零数据保留 Token Pass；OpenCode v2.6.0 与 LiteLLM Enterprise 打通企业 SSO 与团队网关；Grok Bot 1.13.1 上线可编辑回滚的 Skill 文件与 Composer 指点对话；开源实时 computer use 方案 Cua Driver Live 正面对标 Skydive；CoreWeave 正式入驻 ClawHub 提供 Kimi/DeepSeek/Qwen Serverless 推理与 Agent Lens 观测；而 DexTutor 则让 coding agent 直接写程序教双五指灵巧手机器人，在仿真任务上反超人类遥操作。

## 今日推荐

## 1. Google DeepMind 发布 Gemini 4 Helium，同步登陆 Antigravity、GitHub Copilot、Grok Build 与 Perplexity

Google DeepMind 正式发布主打速度与能效的新模型 Gemini 4 Helium，面向编程、推理与复杂多步工作流，并新增适合快速简单请求的 minimal thinking 档位，同时成为 Gemini App 中 Gemini agent 的默认模型。

产品生态在首日即完成大面积同步上线：Google Antigravity 面向所有用户推送 Gemini Helium，称其在 Artificial Analysis Intelligence Index 上领跑同级，High 思考档追平 Gemini Hydrogen 的最高智能分同时少用超 40% 输出 token，Extra High 档在内部编程测试中提速最高 2 倍，并展示了 25 个 Gemini Helium subagent 在 Antigravity 里联手测试游戏、再把 bug 交给 Gemini Neon 修复的 `/swarm` 工作流。GitHub Copilot 宣布 Gemini Helium 在 Copilot App、CLI 与 VS Code 中全面可用；Grok Build 上线 Gemini Helium，定价为每百万输入 $1.50、输出 $7.50；Perplexity 也同步在 Ask 与 Computer 模式接入，披露其在内部 Frontier Knowledge Work 基准的 Extra High 档得分较 Claude Opus 5.5 高出 43%（23.3% 对比 16.3%），成本低 32%。社区评测同样热议其将 Opus 5.5 级别智能推向更低延迟与成本区间。

**为什么值得看**：编程 agent 正在从单次对话转向高并发多子代理与长链路工具调用，Helium 把「接近旗舰推理力 + 显著更低的 token 消耗与延迟」做成默认档，直接放大了 swarm 并发测试与高频代码修改的性价比。

**原帖与资料**：[Google DeepMind：正式发布 Gemini Helium](https://x.com/GoogleDeepMind/status/2133963958016999919)
[Google DeepMind：minimal thinking 档位与全平台上线清单](https://x.com/GoogleDeepMind/status/2133963961175314607)
[Google Antigravity：全量上线 Gemini Helium 与 /swarm 提速数据](https://x.com/antigravity/status/2133990061561553301)
[Google DeepMind：25 个 Gemini Helium subagent 组队做 QA](https://x.com/GoogleDeepMind/status/2134045838598893973)
[Google：Gemini Helium 编程演示 Disco 版](https://x.com/Google/status/2134039753381285922)
[GitHub：Gemini Helium 在 GitHub Copilot 全面可用](https://x.com/github/status/2134003867952034236)
[Grok Build：上线 Gemini Helium 与 API 定价](https://x.com/build/status/2134069587792781466)
[Perplexity：Frontier Knowledge Work 实测对比 Opus 5.5](https://x.com/perplexity_ai/status/2134086822766759970)
[Aravind Srinivas：Helium 在内部基准的帕累托优势](https://x.com/AravSrinivas/status/2134088356174921739)
[Haider：Gemini 4 Helium 与 Opus 5.5 成本速度对比](https://x.com/haider1/status/2134012070731428179)

[![Google DeepMind 发布 Gemini 4 Helium](/images/twitter-hots/2026-12-19/01-gemini-helium.jpg)](https://x.com/GoogleDeepMind/status/2133963958016999919)

---

## 2. Meta 开源 Muse Glimmer 1.5：30B Apache 2.0 本地编程模型，32GB 内存塞进 1M+ 上下文

Meta 正式发布并开源 30B 参数模型 Muse Glimmer 1.5，采用 Apache 2.0 协议，权重同步登陆 dev.meta.ai 与 Hugging Face，并配套开源面向本地部署优化的推理包 `muse-inference`。

Alexandr Wang 在连发帖中披露了核心工程亮点：Muse Glimmer 1.5 沿用 Glimmer 1.0 的 30B 高效架构但完整重训，定位 agentic 与编程任务，能够在单张消费级 GPU 的 PC 或受支持的 Mac 上本地运行。它不仅缩短了推理轨迹、减少了工具调用轮次，还通过 4-bit 权重与压缩 KV cache，在 32GB 内存硬件上塞进超过 100 万 token 的上下文，足以装下大型代码仓库与长工具历史；此外引入 dflash-2 加速生成。发布后引发开发者广泛好评，DHH 也转发盛赞其基准跃升幅度惊人、标志着 Meta 携重磅开源权重回归。

**为什么值得看**：过去本地小模型在大型代码库和长 agent 会话中常受限于显存与上下文容量，Muse Glimmer 1.5 把 30B 权重、1M+ 上下文与 Apache 2.0 商用友好许可打包进 32GB 消费级设备，让「零数据出境的本地强力 coding agent」迈过关键实用门槛。

**原帖与资料**：[AI at Meta：开源 30B 编程与 agent 模型 Muse Glimmer 1.5](https://x.com/AIatMeta/status/2134035004175028414)
[Alexandr Wang：Muse Glimmer 1.5 本地运行与性能跃升（1/3）](https://x.com/alexandr_wang/status/2134033542409601057)
[Alexandr Wang：4-bit 与压缩 KV cache 在 32GB 装入 1M+ 上下文（2/3）](https://x.com/alexandr_wang/status/2134033545391681651)
[Alexandr Wang：dflash-2、muse-inference 与 Apache 2.0 权重（3/3）](https://x.com/alexandr_wang/status/2134033548860620803)
[DHH：盛赞 Meta 携重磅开源权重回归](https://x.com/dhh/status/2134049450565730733)

[![Meta 开源 30B 本地编程模型 Muse Glimmer 1.5](/images/twitter-hots/2026-12-19/02-meta-muse-glimmer-1-5.jpg)](https://x.com/AIatMeta/status/2134035004175028414)

---

## 3. OpenAI × Etched：AI 28 小时从零写出 Kimi-K3 MLA Kernel，达定制芯片预估性能上限 97%

OpenAI 宣布与 AI 推理芯片公司 Etched 合作取得阶段性成果：在 Etched 完全位于模型训练数据之外的全新定制芯片架构上，OpenAI 的模型仅用 28 小时就从零构建出一个 Kimi-K3 MLA（Multi-head Latent Attention）kernel，并将其性能一路优化至该硬件预估性能上限的 97%。

Etched 同步转发确认了这项面向其第一代硬件推理加速的联合工程进展。OpenAI 指出，这一早期结果证明 AI 不仅能写业务代码，还能显著缩短全新算力芯片的底层软件栈与算子适配周期，反过来加速运行 AI 自身所需的基础设施迭代。

**为什么值得看**：新硬件最难啃的骨头往往不是流片，而是缺乏成熟编译器与手写 kernel 生态；模型能够在「未见过该架构训练数据」的前提下 28 小时逼近硬件理论天花板，意味着 AI 正在直接改写异构芯片的软件护城河。

**原帖与资料**：[OpenAI：联手 Etched 用 28 小时从零优化 Kimi-K3 MLA kernel 至 97% 上限](https://x.com/OpenAI/status/2134053666172940345)
[Etched：分享与 OpenAI 加速第一代硬件推理的合作成果](https://x.com/Etched/status/2134054038295675020)

[![OpenAI 与 Etched 合作实现 28 小时从零优化定制芯片 Kernel](/images/twitter-hots/2026-12-19/03-openai-etched-kernel.jpg)](https://x.com/OpenAI/status/2134053666172940345)

---

## 4. OpenAI 四线齐发：Skydive 支持 Windows、ChatGPT 交互式 MDX 运行时与 Codex 性能剖析、GPT-Live-1.2 及 Codex 人类监督研究

OpenAI 过去一天密集放出多条开发者与研究动态。在桌面控制与多模态端，OpenAI Developers 宣布 Skydive (computer) 正式支持 Windows（由 GPT-6.3 Astra 演示），并推出支持实时视频输入与 10 种新音色的 GPT-Live-1.2 API，开发者可将摄像头画面或共享屏幕直接接入实时语音 agent；同日团队成员 Thibault Sottiaux 也公开向开发者征集「什么条件会让你的团队立刻切换到 GPT-6.3 Astra」。

在前端与系统工程侧，OpenAI 详细拆解了 ChatGPT「Intelligent UI」的底层实现：为了让模型按需为每条回答生成交互式界面，团队自研了类 MDX 响应格式（Markdown + JSX 原语 + JS 状态交互）与服务端流式编译器，在 token 到达时自动补全闭合标签并边生成边渲染，同时将模型生成的 JS 隔离运行。早期压测中，把编译器、运行时与渲染器塞进每次请求的关键路径导致全链路服务端 CPU 占用翻倍，团队让多个 Codex agent 并行剖析整条技术栈，几天内落地数十项优化，上线时已将增量 CPU 成本压回低个位数百分比。

与此同时，OpenAI 也坦诚发布了一份关于「AI 辅助科研的人类监督」早期研究报告：通过内部使用数据与研究员、项目经理访谈，OpenAI 指出即便在今天，研究员也常常难以弄清 Codex 在关键研究设计中究竟做出了哪些决策，因此正着力建立度量与保持人类理解力的方法。

**为什么值得看**：一边是用 Codex 并行做线上性能剖析把翻倍 CPU 压回个位数，一边是官方罕见自陈「研究员已难以看清 Codex 做了什么决定」——这两件事同日出现，精准勾勒出高自治编程 agent 时代「极致提效」与「可理解性赤字」并存的真实张力。

**原帖与资料**：[OpenAI Developers：Skydive (computer) 正式支持 Windows](https://x.com/OpenAIDevs/status/2134039628982423836)
[OpenAI Developers：ChatGPT Intelligent UI 架构揭秘](https://x.com/OpenAIDevs/status/2133972228052074998)
[OpenAI Developers：用 Codex 并行剖析将翻倍 CPU 成本压回低个位数](https://x.com/OpenAIDevs/status/2133972242383986873)
[OpenAI Developers：GPT-Live-1.2 实时视频输入与 10 种新音色上线 API](https://x.com/OpenAIDevs/status/2133961438960185593)
[OpenAI：关于 AI 辅助科研人类监督与 Codex 决策可理解性的早期发现](https://x.com/OpenAI/status/2134016302587035725)
[Thibault Sottiaux：征集团队立刻切换到 GPT-6.3 Astra 的关键因素](https://x.com/thsottiaux/status/2134008577266188647)

[![OpenAI 宣布 Skydive 支持 Windows](/images/twitter-hots/2026-12-19/04-openai-skydive-windows.jpg)](https://x.com/OpenAIDevs/status/2134039628982423836)

---

## 5. Anthropic 更新并开源可证明推理原型 FlashProve（提速 30 倍），形式化验证语言 Rattle 持续刷屏

Anthropic 宣布大幅更新可证明推理（provable inference）研究原型 FlashProve，并在 GitHub（`anthropics/FlashProve`）开源。FlashProve 用于帮助外部验证模型服务商是否真的在运行其宣称的模型，新版本效率提升最高达 30 倍，不仅能证明安全护栏（safeguards）确实被执行，还能在验证过程中保护模型架构本身不外泄。

与此同时，Anthropic 于 12 月 17 日在 GitHub 放出的研究预览项目 Rattle（`anthropics/rattle`）在过去 24 小时持续引爆开发者社区讨论。Rattle 是一门面向形式化验证的类 Rust 编程语言，试图将程序从源码到可执行机器码一路用数学证明验证到底。尽管官方 README 明确标明该项目不维护、不接受贡献且切勿用于生产或不可信代码验证，社区仍迅速展开实测与二次开发：Pietro Schirano 评价 Rattle 可能是第一门规模化使用的 AI 造编程语言，也有开发者基于零依赖的 `rattle-svm` 把 Rattle → Solana 编译器打包成 191 KB 的 WebAssembly 文件，实现了浏览器内直接验证并编译合约。

**为什么值得看**：FlashProve 解决的是「算力端到底跑没跑宣称的模型与护栏」，Rattle 探索的是「AI 写出的海量代码能否在编译期用数学证明把关」——两条线共同指向 AI 工程走向高可信基础设施时的底层验证难题。

**原帖与资料**：[Anthropic：更新可证明推理原型 FlashProve，效率提升最高 30 倍](https://x.com/AnthropicAI/status/2133985631860846733)
[Anthropic：开源 FlashProve 研究原型仓库](https://x.com/AnthropicAI/status/2133985633127514548)
[Pietro Schirano：Rattle 或是首个规模化使用的 AI 造编程语言](https://x.com/skirano/status/2134012150595117219)
[RattleClient：191 KB WebAssembly 浏览器端 Rattle → Solana 编译器](https://x.com/RattleClient/status/2134092752543506769)
[社区讨论：Anthropic Rattle 研究预览与形式化验证实测](https://x.com/wy_ones/status/2134095472185000087)

[![Anthropic 更新并开源可证明推理原型 FlashProve](/images/twitter-hots/2026-12-19/05-anthropic-flashprove.jpg)](https://x.com/AnthropicAI/status/2133985631860846733)

---

## 6. Vercel 推出 $5/月 Hobby 档 Token Pass：最高 $100 Token 额度、零数据保留且兼容任意 Coding Agent

Vercel 正式将 Token Pass 下探至 Hobby 免费开发者档位，定价每月 $5 起，最高可兑换 $100 等值 token 额度。官方强调该方案默认提供零数据保留（Zero Data Retention），且不绑定特定 IDE，可直接接入任意 coding agent 使用。

Vercel CEO Guillermo Rauch 转发调侃「预言中传说级的 $5 Vercel 套餐终于来了」。结合前一日 Vercel 刚推出的第三方审计版 Audited ZDR 与 AI Gateway 路由能力，Vercel 正在把低门槛、合规友好的统一 token 供给做成个人与小团队接入各类 coding agent 的默认入口。

**为什么值得看**：随着开发者同时在多个 CLI 与 IDE agent 之间切换，按单一工具订阅的边际成本越来越高；用 $5 撬动最高 $100 跨工具通用、带 ZDR 的 token 池，是云平台抢占个人 AI 编程流量入口的激进打法。

**原帖与资料**：[Vercel Developers：Hobby 档上线 $5/月 Token Pass，最高享 $100 token](https://x.com/vercel_dev/status/2134060885987471740)
[Guillermo Rauch：传说中的 $5 Vercel 套餐正式上线](https://x.com/rauchg/status/2134063735912460781)

[![Vercel 推出 Hobby 档 $5/月 Token Pass](/images/twitter-hots/2026-12-19/06-vercel-token-pass.jpg)](https://x.com/vercel_dev/status/2134060885987471740)

---

## 7. OpenCode v2.6.0 深度集成 LiteLLM Enterprise：企业 SSO 自动映射团队模型与预算

继前一天推出 Rust 原生桌面端后，OpenCode 在企业落地侧再进一步：OpenCode v2.6.0 正式支持集成 LiteLLM Enterprise（需 LiteLLM v1.112.0 及以上）。开发者只需用公司 SSO（如 Okta）登录 OpenCode，LiteLLM 即可自动将其映射到对应的个人账号与所属团队，不再需要手动分发和轮换 API Key。

平台工程团队由此可直接通过 LiteLLM 统一向 OpenCode 下发每个模型的配额、工具/图像能力与定价信息，并基于 Okta 分组限制开发者仅能看到本团队获批的模型，同时按个人与团队维度自动记录开销。OpenCode 核心成员 Dax（@thdxr）表示，尽管团队自家也有网关产品，但依然坚持让 OpenCode 与企业现有的 LiteLLM 网关无缝协作。

**为什么值得看**：开源 coding agent 进大公司最大的拦路虎往往不是效果，而是 API Key 泄漏风险、权限隔离与费用归集；原生打通 Okta SSO + LiteLLM 网关，直接补齐了企业平台团队最看重的治理拼图。

**原帖与资料**：[LiteLLM：OpenCode v2.6.0 正式集成 LiteLLM Enterprise 与企业 SSO](https://x.com/LiteLLM/status/2133998718181659131)
[Dax：即便自家有网关产品，也要让 OpenCode 无缝兼容团队的 LiteLLM](https://x.com/thdxr/status/2134001354909909157)

[![OpenCode v2.6.0 深度集成 LiteLLM Enterprise](/images/twitter-hots/2026-12-19/07-opencode-litellm.jpg)](https://x.com/LiteLLM/status/2133998718181659131)

---

## 8. Grok Bot 1.13.1 推送：Skill 文件可视化编辑回滚、Composer 指点对话与右键朗读

Eric Zakariasson 披露 Grok Bot 1.13.1 正在向用户推送，集中补齐了几项高频交互与工作流能力：支持在右键菜单中直接朗读或停止朗读内容；Skill 文件不再是黑盒配置，用户可以直接打开、编辑并在改坏时一键回滚；同时在 Composer 中加入了「point and chat」指点式对话交互。

**为什么值得看**：当个人与团队沉淀的 Skill 越来越多，将其纳入「可随时打开、可视化修改、支持版本回滚」的工程化管理，是从一次性 prompt 迈向可维护 agent 工作流的必要一步。

**原帖与资料**：[Eric Zakariasson：Grok Bot 1.13.1 更新亮点](https://x.com/ericzakariasson/status/2134017753946448033)

[![Grok Bot 1.13.1 推送 Skill 编辑回滚与指点对话等功能](/images/twitter-hots/2026-12-19/08-grok-bot-1-13-1.jpg)](https://x.com/ericzakariasson/status/2134017753946448033)

---

## 9. Cua Driver Live 发布：面向双工模型的开源实时 Computer Use，正面对标 OpenAI Skydive

就在 OpenAI 宣布 Skydive (computer) 支持 Windows 的同一天，此前曾复刻开源版 Codex Computer Use 的开发者 @injaneity 在 @trycua 旗下正式发布 **Cua Driver Live**。

该项目定位为开源的实时 computer use 驱动层，主打更低延迟、更低成本，并专门面向新一代双工（duplex）实时交互模型设计，试图为开源社区提供可替代闭源桌面控制方案的底层基础设施。

**为什么值得看**：随着桌面级 computer use 从「慢速截图—思考—点击」转向低延迟实时双工交互，开源社区第一时间跟进底层 driver，有助于把这一能力快速扩展到更多本地与第三方多模态模型。

**原帖与资料**：[injaneity：在 Cua 旗下发布开源实时 computer use 方案 Cua Driver Live](https://x.com/injaneity/status/2134034980720574974)

[![Cua Driver Live 开源实时 Computer Use 演示](/images/twitter-hots/2026-12-19/09-cua-driver-live.jpg)](https://x.com/injaneity/status/2134034980720574974)

---

## 10. OpenClaw × CoreWeave：入驻 ClawHub 提供 Kimi/DeepSeek/Qwen Serverless 推理与 Agent Lens 观测

OpenClaw 宣布算力云厂商 CoreWeave 成为 ClawHub 官方发布者。接入后，OpenClaw 用户可以直接在 CoreWeave Serverless Inference 上按需调用 Kimi、DeepSeek 或 Qwen 等开源主力模型，无需自行运维推理集群。

配套上线的还有 CoreWeave Agent Lens，可直观追踪每次 agent 运行期间调用了哪些工具、消耗了多少 token，以及单次执行的真实费用。

**为什么值得看**：把开源模型 Serverless 推理与细粒度「工具调用 + token + 单次成本」可观测性打包进 agent 插件市场，精准击中了重度多工具 agent 用户的账单透明度痛点。

**原帖与资料**：[OpenClaw：CoreWeave 成为 ClawHub 官方发布者并上线 Agent Lens](https://x.com/openclaw/status/2134035581550362817)

[![OpenClaw 携手 CoreWeave 上线 Serverless 推理与 Agent Lens](/images/twitter-hots/2026-12-19/10-openclaw-coreweave.jpg)](https://x.com/openclaw/status/2134035581550362817)

---

## 11. DexTutor：让 Coding Agent 直接写程序教双五指灵巧手机器人，仿真成功率反超人类遥操作

研究者 Chuang Gan 团队发布新范式 **DexTutor**，探索用 coding agent 替代人类专家来教双五指灵巧手机器人完成复杂操作。在每个任务中，coding agent 负责定义成功标准并直接编写可执行控制程序来生成高质量示范数据，再仅凭相机图像与机器人本体感知训练学生策略网络。

实验结果颇具冲击力：DexTutor 在仿真环境中解决了 150 多个灵巧操作任务，在 66 项对比测试中 coding agent 完成 58 项，反超人类遥操作员的 40/66；叠加强化学习后，四个试点任务的成功率进一步从 62% 跃升至 97%，失败率降低超过 10 倍。

**为什么值得看**：coding agent 的价值正在突破软件工程边界——当「写代码 + 定义验证标准」可以直接变成具身智能的高质量数据生成器，代码能力本身就成了物理世界机器人训练的新杠杆。

**原帖与资料**：[Chuang Gan：发布 DexTutor，用 coding agent 教双五指灵巧手机器人](https://x.com/gan_chuang/status/2134006689942704281)

[![DexTutor 用 Coding Agent 教双五指灵巧手机器人](/images/twitter-hots/2026-12-19/11-dextutor-coding-agents.jpg)](https://x.com/gan_chuang/status/2134006689942704281)
