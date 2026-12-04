---
layout: post
title: "AI Twitter 热点 · 2026-12-04"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, MiniMax M4, MiniMax Code, OpenCode, Cognition, Devin, Rex, Grok Build, Cursor, T3 Code, Gemini 4 Neon, Claude, Apple Watch, Anthropic, Terraform, MedGemma 2, Gemma 4, Google DeepMind, Antigravity
lang: zh
translation_key: ai-twitter-hots-2026-12-04
issue: 81
item_count: 10
headline: "MiniMax 发布 M4，Cognition 估值 780 亿美元，Rex 现已公开发布"
highlights:
  - label: "MiniMax M4"
    text: "MiniMax 发布原生多模态 MoE 模型 M4：总参数 2.74 万亿，每个 token 激活 660 亿，上下文 100 万 token。官方称其降低了对 HBM 的依赖，API 标价为每百万输入 token 0.80 美元、每百万输出 token 3.10 美元，权重将在安全评估完成后开源，并已进入 MiniMax Code、OpenCode Go 和 OpenRouter 等入口。"
  - label: "Cognition"
    text: "Devin 的开发商 Cognition 宣布融资超过 30 亿美元，估值为 780 亿美元。公司称，自 9 月上一轮以来，每日合并的 Devin PR 增加了 95%，收入年化运行率从近 9 亿美元增至超过 14 亿美元。"
  - label: "Rex"
    text: "Mitchell Hashimoto 宣布 Rex 现已公开发布，定位是让世界上任意一台机器用起来都像 localhost。客户端目前是 macOS 和 iOS，Windows 和 Linux 客户端仍在测试；服务器面向 Linux、FreeBSD 和 Windows。Rex 出自 Ghostty 团队，建立在 libghostty 上，并为 agent 和脚本提供 rex run、wait、capture、send、events 等命令。"
products: [MiniMax M4, MiniMax Code, OpenCode, OpenRouter, Cognition, Devin, Rex, Grok Build, Cursor, T3 Code, Gemini 4 Neon, Claude, Apple Watch, Anthropic, Terraform, MedGemma 2, Gemma 4, Google DeepMind, Antigravity]
stats:
  - value: "2.74T / 66B"
    caption: "MiniMax 官方给出的 M4 总参数量，以及每个 token 的激活参数量"
  - value: "780 亿美元"
    caption: "Cognition 本轮融资估值；公司称本轮融资超过 30 亿美元"
  - value: "86%"
    caption: "Theo 自己的实验数字：目标是让 T3 Code 移动端打开线程快 50%，Gemini 4 Neon 跑了 12 小时后给出的提升；不是官方基准"
stat:
  value: "780 亿美元"
  caption: "Cognition 本轮融资估值；公司称本轮融资超过 30 亿美元"
---

过去一天的时间线被三次产品发布占满。上海的 MiniMax 发布了 M4：一个总参数 2.74 万亿、每个 token 激活 660 亿、上下文 100 万 token 的原生多模态 MoE 模型。官方把它写成「在计算约束下把智能推到前沿」，并强调新架构降低了对 HBM 的依赖，可以在更多种类的芯片上运行。几乎同一时段，Devin 的开发商 Cognition 宣布融资超过 30 亿美元，估值来到 780 亿美元。Mitchell Hashimoto 则宣布 Rex 现已公开发布：让世界上任意一台机器用起来都像 localhost。

## 今日推荐

- **MiniMax M4**：2.74 万亿总参数、660 亿激活、100 万上下文的原生多模态模型，官方称降低了 HBM 依赖，权重将在后续开源，并已进入 MiniMax Code、OpenCode Go 等入口。
- **Cognition**：融资超过 30 亿美元，估值 780 亿美元；公司称每日合并的 Devin PR 较 9 月增加 95%，收入年化运行率超过 14 亿美元。
- **Rex**：现已公开发布，目标是让任意机器用起来像 localhost；客户端目前是 macOS 和 iOS，Windows 和 Linux 客户端仍在测试。

## 1. MiniMax 发布 M4：2.74 万亿参数，权重稍后开源

MiniMax 官方发帖介绍 M4，称这是他们在计算约束下训练出的最强模型：总参数 2.74 万亿，每个 token 激活 660 亿，上下文窗口 100 万 token。帖子把重点放在「不再只依赖单一芯片体系」上，称新架构降低了对 HBM 的依赖，从而能在更多硬件上释放算力。官方还写到，M4 面向软件工程、专业知识工作、AI 自我改进、芯片设计、金融、计算机使用，以及从 3D 建模、游戏开发到视频制作的创意流程。

价格写在同一条长帖里：官方称可到 100 TPS，输入 0.8 美元 / 百万 token，输出 3.1 美元 / 百万 token。更完整的价目在官方博客和技术仓库里，博客写明 API 为每百万输入 token 0.80 美元、每百万输出 token 3.10 美元、每百万缓存输入 token 0.05 美元。模型现已通过 API、M Plan 和 MiniMax Code 提供。关于开源，官方明确说「Open weights to follow」；博客补充，在完成内部和第三方安全评估后，他们将继续开源权重，并希望在接下来几周内完成。GitHub 上的 MiniMax-M4 仓库也在当天出现，说明是「We will release the weights soon」，目前还不能把 M4 写成已经开源。

官方博客还给出了架构细节。M4 的 68 层注意力都采用新的稀疏注意力机制 MSA2（MiniMax Sparse Attention 2），并配合 MFlashKV，把大部分 KV cache 卸载到 SSD，只把热点块和索引留在 HBM。MiniMax 称，与上一版相比，每个 token 的 KV cache 需求降到四分之一，prefill 和 decoding 吞吐分别提升到 4.48 倍和 8 倍。博客还写，在 100 TPS 的输出速度下，部署在华为 950DT 上的 M4，吞吐是部署在 NVIDIA GB300 上的 Kimi K3.1 的 3 倍（Kimi 的对比数据引自 SemiAnalysis），尽管 950DT 的 HBM 容量和算力分别只有 GB300 的 50% 和 13%。这些数字来自 MiniMax 自己的技术博客。

发布后几小时，MiniMax 官方陆续确认 M4 已进入更多入口：包括 OpenCode Go、带视频输入的 OpenRouter，以及 Vercel AI Gateway。关于 OpenRouter，官方说视觉编码器一次最多对八帧做跨帧注意力；关于 Gateway，官方举例，在 100 万 token 时，M4 的稀疏注意力每次查询会从 65,536 个 KV 块中选出 128 个，大约是上下文的 0.2%。社区里也出现了不少对比测试，有人把它和 Gemini 4 Neon、Opus 5.5 等放在一起看前端或场景生成效果。这些是第三方的早期体验，不能代替官方评测，官方配图里的 agentic 基准也把 M4 主要放在中文和开源模型的前沿，而不是宣称全面超过所有闭源旗舰。

**为什么值得看**：在国产和开源模型里，M4 是一次明确的规模上台阶，而且官方把「跨芯片、少占 HBM、先提供 API 再开源权重」写得很清楚。如果你关心编程和 agent 工作负载，值得先看官方博客和仓库里的技术说明，再把社区对比当作参考，而不是把「已经开源」或「已经超过 Neon / Opus」当成既成事实。

**原帖与资料**：[MiniMax 官方：介绍 M4](https://x.com/MiniMax_AI/status/2128508504067436763)
[MiniMax 官方：M4 已进入 OpenCode Go](https://x.com/MiniMax_AI/status/2128580311869214983)
[MiniMax 官方：M4 在 OpenRouter 上支持视频输入](https://x.com/MiniMax_AI/status/2128587377556013236)
[MiniMax 官方：M4 已在 Vercel AI Gateway 上线](https://x.com/MiniMax_AI/status/2128599744457167252)
[官方技术博客：MiniMax M4](https://www.minimax.io/blog/m4)
[GitHub：MiniMax-M4（权重尚未发布）](https://github.com/MiniMax-AI/MiniMax-M4)
[API 定价说明](https://platform.minimax.io/docs/pricing/overview)
[MiniMax Code](https://code.minimax.io/about)

[![MiniMax 官方配图：M4 在 agentic 基准上的表现，以及在华为 950DT 上的推理吞吐](/images/twitter-hots/2026-12-04/01-minimax-m4.jpg)](https://x.com/MiniMax_AI/status/2128508504067436763)

---

## 2. Cognition 估值 780 亿美元，融资超过 30 亿美元

Cognition 官方发帖宣布，公司已融资超过 30 亿美元，估值为 780 亿美元，本轮由 Founders Fund、General Catalyst、Lightspeed、Khosla Ventures 和 Avenir 领投。帖子里还写了两组公司自己的经营数字：自 9 月上一轮以来，每日合并的 Devin PR 增加了 95%，收入年化运行率从 9 亿美元增至超过 14 亿美元。

更完整的表述写在公司同日发布的博客《Cognition at $78B: Building and Securing the World's Software》里。博客把 9 月的收入年化运行率写成「nearly $900M」，并补充说，他们还推出了 Devin Bots 和 Devin Security 2.0，同时让所有 Devin 会话的成本效率最高提升 40%。新资金将聚焦两件事：让 agent 更像一组同事，而不是只接受单个任务的助手；以及加强软件安全。公司称，目前约 20% 的 Devin 会话涉及安全工作，Devin Security 的扫描量在过去两个月增长了 5 倍。

博客还列出了 NVIDIA、Elevance Health、Fireworks、GE Aerospace、Mercedes-Benz、Goldman Sachs、Citi、NASA 和美国海军等客户名称，并给出若干由公司自己陈述的使用结果，例如 Gap 上线 Devin 不到三个月、Citi 已在 14,000 名工程师中部署 Devin。这些都是 Cognition 的单方陈述。路透社随后也报道了这轮融资，数字与官方口径一致，并指出 780 亿美元比 9 月的 480 亿美元估值高出 60% 以上。

**为什么值得看**：这是 Devin 这一类自主编程 agent 公司在三个月内的又一次大幅提估值。数字全部来自公司和同步的新闻报道，值得当成公司自己的经营披露来读，而不是独立审计后的财报。如果你在跟编程 agent 的商业化，这篇博客把「同事式 agent」和「软件安全」写成了下一阶段的两条主线。

**原帖与资料**：[Cognition 官方：融资超过 30 亿美元，估值 780 亿美元](https://x.com/cognition/status/2128555235354292489)
[Cognition 官方博客](https://cognition.com/blog/cognition-at-78b)
[路透社相关报道](https://reut.rs/4A5IrCx)

[![Cognition 官方配图：融资公告全文，估值为 780 亿美元](/images/twitter-hots/2026-12-04/02-cognition-78b.jpg)](https://x.com/cognition/status/2128555235354292489)

---

## 3. Rex 现已公开发布：让任意机器用起来像 localhost

Mitchell Hashimoto 宣布：「Meet Rex, now publicly available. Make any machine in the world feel like localhost. Clients on macOS/iOS (Windows/Linux still in testing), servers for Linux, FreeBSD, and Windows。」客户端可用性以这条帖为准：目前是 macOS 和 iOS，Windows 和 Linux 客户端仍在测试；服务器则面向 Linux、FreeBSD 和 Windows。

这不是第 80 期那条的续写。上一期写的是他谈 Rex 与传统终端复用器的架构差异，并称当时已有超过 10 万日活测试者。今天的消息是产品正式向公众开放。

产品站点补充了定位：把任意一台机器用起来都像 localhost；会话跑在本机或远程的 Rex Server 上，断开后仍可继续，换设备也能接上。它还为 agent 和脚本提供了 `rex run`、`rex wait`、`rex capture`、`rex send`、`rex events` 等命令，用来在任意主机上启动任务、等待结束、读回屏幕、向窗格发送输入，并订阅服务端事件。Hashimoto 所在的团队也是 Ghostty 的开发者，Rex 直接建立在 libghostty 上。站点上另有「Native apps for Mac, iPhone and iPad, and Windows」的表述，与他帖里「Windows/Linux still in testing」并不完全一致，本文以他的发帖为准。

**为什么值得看**：Rex 从测试者阶段走到了公开发布，目标很明确：让远程机器用起来像本机，并让编码 agent 可以用一组命令驱动终端，而不只是再做一个主题更漂亮的复用器。如果你现在就要装客户端，以 Hashimoto 当天的可用性说明为准，而不是只看站点首页的平台列表。

**原帖与资料**：[Mitchell Hashimoto：Rex 现已公开发布](https://x.com/mitchellh/status/2128542537535365125)
[Rex 产品站点](https://www.superlogical.com/rex)

[![Mitchell Hashimoto 宣布 Rex 公开发布时的视频封面](/images/twitter-hots/2026-12-04/03-rex.jpg)](https://x.com/mitchellh/status/2128542537535365125)

---

## 4. Grok Build 订阅里的第三方模型要另付预付积分

Theo 发帖说：Non-grok models are no longer included in Cursor（也就是 Grok Build）subscriptions；要用 OpenAI、Claude 和 Gemini，得另付 credit。他配了一张产品截图，界面提示所选模型不在每周包含用量里，需要购买积分或改用 Grok 模型。这不是只凭个人说法。官方定价页和超额用量说明可以核对，而且细别比这句话更完整，不能简化成「这些模型完全不能用了」。

Grok Build 现已属于 The X Subscription，一份订阅同时覆盖 Grok、Grok Build 和 X。付费档都带有一周用量池（weekly pool），文档写明覆盖的是 Grok Build 自家模型：Grok 4.7、Grok 4.6、Grok 4.5 和 Composer 2.5。第三方模型（文档举例包括 Claude、Gemini）不在这笔包含用量里。Premium 及以上可以使用这些第三方模型，按 API 标价从预付积分（prepaid credit）扣除。Plus 不含第三方模型，也不含 Auto、Cloud Agents 等功能。

如果还在用旧版 Grok Build 套餐（legacy），情况不同：这类套餐仍有「Grok Build Models」和「Other Models」两套月度用量，现有订户可以继续使用，直到改套餐或取消。官方写明不必强制切到 The X Subscription。

**为什么值得看**：这是对第 80 期「OpenAI 模型重回 Grok Build」的重要补充。模型重新可用，并不等于已经包含在订阅配额里。对新订阅用户来说，第三方模型要从预付积分里另付；还在旧套餐上的人，仍可能有单独的 Other Models 用量。具体以官方定价页和超额用量说明为准。

**原帖与资料**：[Theo：Grok Build 订阅不再包含非 Grok 模型](https://x.com/theo/status/2128310795385840058)
[官方文档：Pricing and plans](https://grok.com/help/account-and-billing/pricing)
[官方文档：Usage-based charges](https://docs.grok.com/build/agents-window/help/account-and-billing/overages)

[![Theo 配图：Grok Build 提示所选模型不在每周包含用量里，需购买积分](/images/twitter-hots/2026-12-04/04-grok-build-credits.jpg)](https://x.com/theo/status/2128310795385840058)

---

## 5. Theo 用 T3 Code 做性能优化：Neon 一次实验做到 86%

Theo 说，他想让 T3 Code 的移动端打开线程快 50%。他把同一件事交给不同模型来做：Opus 只做到 8%；Fable 先到大约 20%，再被要求更大胆、尝试更冒险的改动后到了 30%，并表示难以再提升；Gemini 4 Neon 跑了 12 小时，回来是 86%。他的原话是：「Holy shit. Neon is so good。」这是作者自己的一次实验，不是官方基准。

同一天，他还宣布了 T3 Code 此后的优先级：这款产品是为用前沿模型做代码工作而建的，之后不会再优先做主要惠及弱于 Sonnet 5.5 的模型的工作。

**为什么值得看**：这不是一份横评榜，而是同一位产品作者、同一项目、同一个「打开线程快 50%」目标下的一次对比。数字都来自 Theo 自己的叙述，读的时候应当把它当成一次实验记录，而不是实验室基准。他对 T3 Code 后续优先级的说明，也把「为哪些模型优化产品」讲得很清楚。

**原帖与资料**：[Theo：用不同模型给 T3 Code 做打开线程优化](https://x.com/theo/status/2128344768203927826)
[Theo：T3 Code 此后不再优先做主要惠及弱于 Sonnet 5.5 的模型的工作](https://x.com/theo/status/2128330380684218480)

[![Theo 配图：T3 Code 移动端打开线程优化的实验数据](/images/twitter-hots/2026-12-04/05-theo-neon.jpg)](https://x.com/theo/status/2128344768203927826)

---

## 6. lauren 给出一份提示词：把面向 agent 的说明尽量改成可执行检查

Grok Bot 团队的 lauren（@poteto）发了一份收藏很高的提示词，开头是「here's a prompt you can try」。它要做的事是：审计仓库里面向 agent 的非结构化文本（AGENTS.md、skills、cursor rules，以及架构或规格类 markdown），尽量改成可执行的代码、类型、lint 和测试，再用实证方法证明哪些文字真正值得占用上下文。

完整步骤写在原帖里，大致分为四步。Inventory：列出每一份文档、规则和 skill 文件及其大小，并把其中的主张分成三类——只是在复述代码或类型的（删除）、可以改成机械强制执行的（做成 linter、编译检查、类型化 API 或测试后再删掉散文）、以及不可再压缩的判断（只有写得足够短才考虑保留）。Prune and enforce：先把可强制执行的规则迁到 CI、lint 和测试里，删掉失效说明，根指令只留下自动化检查覆盖不了的部分。然后在保留任何剩余说明或 skill 之前，做一次盲测消融（blinded ablation）：从本仓库里选 1 到 2 个有客观评分标准和压力测试的真实任务；先预注册一条剪枝规则再跑（例如：除非更大的文本集中位数至少高出 2 分，否则丢掉它）；在干净提交上对三种条件各跑 3 次相互隔离的重复实验，提交之间只改被测文本——A 是目前完整的说明和 skill，B 是只保留领域说明，C 是只留最少的根指令（0 个 skill 或额外文档）；检查记录里实际打开了哪些文件，并用独立的评判模型和自动探测测试，只对盲测后的 diff 和构建产物打分。最后出具记分卡，报告哪些文档或 skill 从未被打开、额外文本在哪里帮了忙或帮了倒忙，并删除所有未通过预注册剪枝规则的内容；把反复出现的失败模式写成测试或 lint，而不是再加一段说明。

这是一份可以拿去试的提示词，不是她已经在某个仓库里跑完并得到结论的实验报告。

**为什么值得看**：给 coding agent 写的 AGENTS.md、rules 和 skill 越来越长，但很少有人用对照实验证明这些文字是否真的值回上下文。这份提示词把「能写成代码的就不要写成散文」和「先登记剪枝规则再做盲测」放在一起，适合当作一次可复现的审计流程来用，而不是当成已经完成的研究结果。

**原帖与资料**：[lauren：一份审计 agent 说明文本的提示词](https://x.com/poteto/status/2128595523787431957)

[![根据 lauren 原帖制作的推文卡片：一份可尝试的 agent 说明审计提示词](/images/twitter-hots/2026-12-04/06-lauren-prompt.jpg)](https://x.com/poteto/status/2128595523787431957)

---

## 7. Claude 登陆 Apple Watch：可从手腕用语音开始或继续对话

Claude 官方宣布：Claude 现已登陆 Apple Watch。你可以用语音从手腕开始一段对话，或继续最近的一次对话。所有方案都可以用，需要先更新 iPhone 上的 Claude 应用。

这是官方产品发布，时间线上的互动很高。需要写清楚的是：它是消费级客户端，不是编程工具更新。

**为什么值得看**：如果你已经在用 Claude 的手机应用，这是一次可以直接戴在手腕上继续对话的客户端扩展。它不改变 API、模型或编程工作流，因此不宜当成开发工具新闻来读。

**原帖与资料**：[Claude 官方：登陆 Apple Watch](https://x.com/claudeai/status/2128507514912407674)

[![Claude 官方视频封面：Apple Watch 上的 Claude 语音对话](/images/twitter-hots/2026-12-04/07-claude-watch.jpg)](https://x.com/claudeai/status/2128507514912407674)

---

## 8. Anthropic 的 Terraform provider 进入公开测试

ClaudeDevs 官方发帖说，Anthropic 的 Terraform provider 现已进入公开测试。你可以在代码里定义 Claude Managed Agents、工作区和成员，把它们和其余基础设施一起做版本管理，并用 `terraform plan` 审查每一次变更。试用时，把 provider 源设为 `anthropics/anthropic`。

Claude 平台的更新说明把同一天的发布写得更完整：这个 provider 可以管理组织级资源，例如工作区、服务账号、Workload Identity Federation 的 issuer 和规则；也可以管理 Claude Managed Agents 的 agent、environment、vault 和 skill。在 Google Cloud 上由 Anthropic 管理的 Claude 模型，以及 AWS 上的 Claude Platform，许多这类资源都可以管；在 Amazon Bedrock 上的 Claude Managed Agents，则可以管理 agent、memory store 和 memory。官方文档提醒，这仍是 beta，资源类型和参数在测试期间可能变化，并强调 `anthropics/anthropic` 是唯一官方源地址。

**为什么值得看**：把 Claude 的 agent 和工作区当成基础设施来管，意味着「改一个 agent 的系统提示或工具配置」也可以走和上线数据库、网络策略一样的 plan / apply 流程。对已经在用 Claude Managed Agents 的团队，这是一条可核查的发布，而不是概念演示。

**原帖与资料**：[ClaudeDevs：Anthropic Terraform provider 进入公开测试](https://x.com/ClaudeDevs/status/2128621163396088106)
[Claude 平台文档：Terraform provider](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform)
[Terraform Registry：anthropics/anthropic](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs)

[![ClaudeDevs 官方视频封面：介绍 Anthropic Terraform provider](/images/twitter-hots/2026-12-04/08-terraform.jpg)](https://x.com/ClaudeDevs/status/2128621163396088106)

---

## 9. Google 发布 MedGemma 2：面向医疗开发者的开源模型

Google CEO 桑达尔·皮查伊和 Google DeepMind 同步宣布 MedGemma 2。DeepMind 的帖子说，这是他们面向医疗 AI 开发者最先进的多模态开源模型，建立在 Gemma 4 之上，帮助团队做带临床监督的应用：让医务人员从已授权的患者记录中取用信息，并引用可以核对的护理指南。皮查伊的帖子还写到，它不再只做问答，而是帮助开发者做出能协助临床工作的应用；随后补充，MedGemma 2 已可在 Hugging Face、LiteRT-LM、Ollama 和 Google Cloud 的 Gemini 平台上使用。

Google 同日的官方博客把规格写得更具体。MedGemma 2 提供两个规模：26B 的 MoE 版本，推理时只激活 40 亿参数，面向服务器和本地部署；以及面向手机、平板和笔记本电脑、可离线运行的 E4B 版本。博客强调，它是给开发者的基础模型，不是临床级诊断工具，应用需要经过验证并处于临床人员监督之下。能力上，官方提到它可以查询 FHIR 格式的电子病历、在安全环境中生成用于计算临床评分的代码，以及检索并引用机构指南或文献段落，方便人工核对。

**为什么值得看**：这是 Google 当天最完整的模型发布之一，而且开源、可本地或端侧运行，明确对准医疗工作流而不是通用聊天。对做健康应用或本地部署的开发者，官方博客和皮查伊的可用性说明比二次转述更值得先看。它不是编程代理工具，但和「把模型放到开发者自己的环境里」这条主线是连续的。官方也写得很清楚：它不是临床级诊断工具。

**原帖与资料**：[Sundar Pichai：介绍 MedGemma 2](https://x.com/sundarpichai/status/2128536733155479702)
[Sundar Pichai：已可在 Hugging Face、LiteRT-LM、Ollama 和 Gemini 平台使用](https://x.com/sundarpichai/status/2128536736003481743)
[Google DeepMind：MedGemma 2](https://x.com/GoogleDeepMind/status/2128536778009108496)
[Google 官方博客：Introducing MedGemma 2](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)
[Google Research 技术说明](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)

[![Google DeepMind 官方配图：介绍建立在 Gemma 4 上的 MedGemma 2](/images/twitter-hots/2026-12-04/09-medgemma-2.jpg)](https://x.com/GoogleDeepMind/status/2128536778009108496)

---

## 10. Antigravity 的科学文献插件新增可核对的数据整理和引用检查

Google Antigravity 官方发帖说，Google DeepMind 团队为 Antigravity 的 Scientific Literature 插件做了新工具，能把杂乱的 PDF、图表和 Excel 补充材料整理成可以核对的表格：每个单元格都链回原始出处，引用也会对照已有全文，确认它们是否支撑相应论断。帖子还写，数据集整理的评估覆盖了 1,036 篇论文，而且没有使用 LLM 自动打分器；在 Sainsbury Laboratory，它帮助把一个植物免疫数据库在不到一周内扩充了 85%，而原先的数据库是用一年手工建成的。

更完整的说明在 Google DeepMind 的博客里。需要标明的是：这篇博客的日期是 2026 年 12 月 1 日，官方 X 账号是在此之后发出上述介绍的。博客把两项新能力分别称为 Dataset Curator 和 Citation Checker，并介绍了用于检索开放获取 PDF、XML、图表和补充材料的 Paper Finder skill。关于 Sainsbury Laboratory 的数字，博客引用该实验室教授 Sophien Kamoun 的说明：2021 年发布的 RefPlantNLR 收录了 481 个经实验验证的植物免疫受体，手工整理花了一年；用 Dataset Curator，他在不到一周内新增了 410 个受体，扩充幅度为 85%，总数来到 891。1,036 篇论文对应的是 12 个由人工整理的基准，用来评估在没有 LLM 自动打分器的情况下，系统复现专家整理数据集的表现。

同一时间线上，用户 @tualatrix 根据官方 FAQ 指出，Antigravity 的可用地区包括香港等。[Google Antigravity FAQ](https://antigravity.google/docs/faq/) 的 Asia 名单目前包含 Hong Kong、Macau、Taiwan 等。这不是谷歌当天单独发出的开通声明，只是名单上现在有这些地区，并有用户据此讨论。

**为什么值得看**：这不是通用的「帮你读论文」，而是把出处和核对写成了产品约束。官方博客写于 12 月 1 日，X 上的介绍来得更晚，阅读时应当把时间线分开。如果你在用 Antigravity 做文献或数据整理，可以直接在 marketplace 里找 Scientific Literature 插件，并以官方博客里的两项能力和评估说明为准。

**原帖与资料**：[Google Antigravity：科学文献插件的新工具](https://x.com/antigravity/status/2128651542769115552)
[Google DeepMind 博客（日期为 2026-12-01）](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)
[图拉鼎：根据官方 FAQ 称可用地区包括香港](https://x.com/tualatrix/status/2128358938873909726)
[Google Antigravity FAQ：地理可用性](https://antigravity.google/docs/faq/)

[![Google DeepMind 博文配图：用 Google Antigravity 做科学数据整理与引用核对](/images/twitter-hots/2026-12-04/10-antigravity-lit.jpg)](https://x.com/antigravity/status/2128651542769115552)
