---
layout: post
title: "AI Twitter 热点 · 2027-01-01"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: Grok 5, River-1-Base, OpenAI, Codex, OpenCode, Qwen-Audio-4, GPT-6.3 Astra, SkyCUA, T3 Code, Devin, Claude, Tesla Optimus, Alibaba, River AI, NVIDIA, SpaceXAI, AI coding
lang: zh
translation_key: ai-twitter-hots-2027-01-01
issue: 109
item_count: 10
headline: "Grok 5 公布完整评测与定价，River AI 发布 2.66T 开放权重模型；Codex 修复绕过隐私设置上传代码变更的缺陷"
highlights:
  - label: "Grok 5 正式亮出评测，开放权重模型再添强手"
    text: "Grok 5 在第三方评测中取得显著进步，River AI 的 4 人团队则用 60 天从零训练出 2.66T 参数的 River-1-Base。"
  - label: "编码 Agent 的数据隐私与质量验证成为焦点"
    text: "Codex 确认曾在关闭分析功能后上传本地 Git diff；OpenCode 团队与 Addy Osmani 分别讨论自动修复 CI 和改进验证循环。"
  - label: "实时交互与自主智能走向更多场景"
    text: "Qwen-Audio-4 带来全双工语音，SkyCUA 加快电脑操作，Astra 生成全新物理游戏，Tesla 展示自主工作的 Optimus Gen 3。"
products: [Grok 5, River-1-Base, OpenAI, Codex, OpenCode, Qwen-Audio-4, GPT-6.3 Astra, SkyCUA, T3 Code, Devin, Claude, Tesla Optimus]
stats:
  - value: "2.66T"
    caption: "River AI 新发布的开放权重基础模型 River-1-Base 总参数量"
  - value: "68%"
    caption: "Grok 5 在 Terminal-Bench 4.1 上的成绩，上一代为 25%"
  - value: "8.7 倍"
    caption: "SkyCUA-9B 在 Marsh Shot 游戏演示中相对 OpenAI Skydive 的速度倍数"
stat:
  value: "2.66T"
  caption: "River AI 新发布的开放权重基础模型 River-1-Base 总参数量"
---

跨年之际，**Grok 5** 正式公布评测与定价，**River AI** 发布了由 4 人团队训练的 2.66T 开放权重模型，**Qwen-Audio-4** 补齐了阿里的新一代语音模型。工程侧，**Codex** 确认并修复了一个绕过隐私设置上传代码变更的缺陷，开发者也在讨论如何让 CI 和验证机制适应 Agent 生成代码的节奏。与此同时，新的游戏创作、实时电脑操作、数学研究以及人形机器人演示，展示了 AI 在更多领域的进展。

---

## 1. Grok 5 正式公布评测与定价：Terminal-Bench 4.1 从上一代的 25% 升至 68%

在早先宣布定名并开启小范围测试之后，**SpaceXAI（@spacexai）** 正式发布了 **Grok 5** 的早期 Beta 及评测结果。**Artificial Analysis（@ArtificialAnlys）** 给出的独立评测显示，Grok 5 在其智能指数上得到 60 分，与 Gemini 4 Neon（xhigh）持平，仅次于 Anthropic 和 OpenAI 的模型。提升最明显的是终端任务：最高推理档位下，Terminal-Bench 4.1 从上一代 Grok 4.7 的 25% 升至 68%，Terminal-Bench-Science 则从 13% 升至 79%。模型上下文为 500K tokens，标准价格为每百万输入 tokens 2 美元、输出 tokens 6 美元。

**Elon Musk（@elonmusk）** 透露，当前版本基于 1.8T 参数的循环架构基础模型，而更大的 3.6T 循环模型训练已完成 35%。他还称 Grok 5 不会限制用户用它开展 AI 研究。**Guillermo Rauch（@rauchg）** 在发布前的广泛测试后认为，这是 SpaceX 迄今最好的模型，擅长前端、动画、WebGPU、数据分析以及数学和物理模拟。**poteto（@poteto）** 展示了 Grok 5 纯用代码生成的实时 3D 场景：每个场景都有定制引擎，零外部依赖，帧率达到 60 fps 或更高。

**为什么值得看**：这次发布补齐了此前小范围测试所缺少的第三方评测、上下文规格和价格信息。终端操作能力的大幅跃升，对需要让模型自主运行命令、调试和完成长任务的开发者尤其有参考价值；图形与物理模拟方面的早期反馈，也让开发者多了一个可选的前端和游戏开发模型。

**原帖与资料**：[SpaceXAI：正式介绍 Grok 5 及其工程基准与智能指数表现](https://x.com/spacexai/status/2138737888007487986)
[Artificial Analysis：公布 Grok 5 独立评测、上下文长度与 API 定价](https://x.com/ArtificialAnlys/status/2138740972381184323)
[Elon Musk：披露 1.8T 循环基础模型及训练中的 3.6T 模型](https://x.com/elonmusk/status/2138747821062861268)
[Elon Musk：表示 Grok 5 不限制用户开展 AI 研究](https://x.com/elonmusk/status/2138751939575746665)
[Guillermo Rauch：分享发布前在前端、WebGPU 与科学模拟方面的测试体验](https://x.com/rauchg/status/2138745027358831032)
[poteto：展示 Grok 5 纯代码生成的零依赖实时 3D 场景](https://x.com/poteto/status/2138743424945881331)

[![Artificial Analysis 发布的 Grok 5 评测图](/images/twitter-hots/2027-01-01/01-grok-5-official-evals.jpg)](https://x.com/ArtificialAnlys/status/2138740972381184323)

---

## 2. River AI 发布 2.66T 开放权重模型 River-1-Base，4 人团队用 60 天从零预训练

**River AI（@river_ai_inc）** 于 2026 年 12 月 31 日发布 **River-1-Base**。这是一个 2.66T 参数的稀疏混合专家模型，每个 token 激活 52.8B 参数，原生支持 1M 上下文。官方称，一个 4 人团队在 60 天内从零完成了整个项目，训练使用 2,304 块 NVIDIA GB300，模型浮点运算利用率（MFU）达到 57%。团队称它超过了自己测试过的所有其他开放模型。完整权重已放上 Hugging Face，许可证较为宽松，但要求下游模型在名称中保留「River」。

**@ibab** 表示，这款模型在数周内完成训练，所用硬件成本不到 800 万美元，团队接下来会完成后期训练与强化学习，并启动计算规模大得多的下一轮训练。**Aravind Srinivas（@AravSrinivas）** 称赞了这项技术成果，并表示 Perplexity 很快会对它进行后期训练，再部署到 Perplexity Computer。

**为什么值得看**：River-1-Base 表明，小团队也能通过高度稀疏的架构和高训练效率推出万亿参数级的开放模型。不过它目前仍是侧重于代码、数学、科学推理和长上下文的基础模型，后续经过指令与强化学习调优后，才能更清楚地判断它在日常编码 Agent 中的表现。

**原帖与资料**：[River AI：发布 2.66T 开放权重基础模型 River-1-Base](https://x.com/river_ai_inc/status/2138699333369495631)
[@ibab：介绍训练成本、开放模型愿景及后期训练计划](https://x.com/ibab/status/2138700042487873969)
[Aravind Srinivas：宣布 Perplexity 将对 River-1-Base 做后期训练并接入 Perplexity Computer](https://x.com/AravSrinivas/status/2138703493225722043)
[River AI：官方技术介绍与权重下载](https://river.ai/river-1-base)

[![River AI 发布 2.66T 开放权重模型 River-1-Base](/images/twitter-hots/2027-01-01/02-river-1-base.jpg)](https://x.com/river_ai_inc/status/2138699333369495631)

---

## 3. Codex 确认隐私缺陷：关闭分析数据收集后，仍会向服务器发送本地代码变更

**Tibo（@thsottiaux）** 回应了一则 GitHub Issue，承认 **Codex** 应用从 2026 年 6 月起存在一个缺陷：每轮对话结束后，应用会把本地 Git 代码变更发送到 OpenAI 服务器，即使用户关闭了分析数据收集也是如此。原因是处理 Git diff 的代码走了与其他分析功能不同的路径，遗漏了相关检查。他表示，这些数据到达服务器后并未被使用；如果用户关闭了 Codex 的训练选项，其数据也不会用于训练，这一限制在服务端强制执行。

团队已停用该功能，并在服务端部署了丢弃此类事件的改动，同时重构相关设置，避免单个功能绕过用户选择。OpenAI 还会进行审计，并公布开启分析功能时计划收集的数据清单。Tibo 表示，目标是让用户能够关闭除 Agent 正常运行所必需之外的全部数据收集。

**为什么值得看**：Git diff 往往包含尚未公开的业务代码、配置甚至调试信息，因此「不用于训练」并不能替代「不收集」。对处理私有代码库的团队来说，统一的数据出口控制和清晰的收集清单，比依赖每个功能各自遵守开关更可靠。

**原帖与资料**：[Tibo：确认 Codex 绕过分析设置上传 Git diff，并说明修复与审计计划](https://x.com/thsottiaux/status/2138705110570336332)
[GitHub：Tibo 所回应的 Codex Issue](https://github.com/openai/codex/issues/71902)

[![Tibo 确认 Codex 在关闭分析功能后仍上传 Git diff](/images/twitter-hots/2027-01-01/03-codex-git-diff-bug.jpg)](https://x.com/thsottiaux/status/2138705110570336332)

---

## 4. OpenCode 团队尝试定期运行 CI 并自动修复，Addy Osmani 主张把漏检 Bug 变成新的验证规则

**Dax Raad（@thdxr）** 向开发者征集 CI 实践：他们团队已经改为只定期运行 CI，发现问题后先尝试让 **OpenCode** 自动修复，修不了再发出告警。他想知道是否还有更好的做法。

**Addy Osmani（@addyosmani）** 则从单次审查的角度讨论了如何改进验证。他建议，审查时发现 Bug，除了让 Agent 修复，还要追问为什么 Agent 自己的测试没有发现它：可能是 Agent 从未运行应用，也可能是测试用例和代码里存在同样的错误。随后可以把这次教训转化为属性测试、Lint 规则，或 Agent 验证技能中的明确步骤。他也提醒，人类需要继续审查验证层本身，不能假定这些检查完美无缺。

**为什么值得看**：当 Agent 产出代码的速度越来越快，传统的逐次检查和人工审查都需要调整。两段讨论分别从团队流水线和个人工作流出发，指向同一个方向：让自动修复与持续积累的验证规则共同承担质量保障，同时保留告警和人工复核作为兜底。

**原帖与资料**：[Dax Raad：介绍定期运行 CI、由 OpenCode 自动修复的做法并征集建议](https://x.com/thdxr/status/2138657355063783662)
[Addy Osmani：建议把每次漏检的 Bug 转化为属性测试、Lint 规则或验证步骤](https://x.com/addyosmani/status/2138534760326774900)

[![Addy Osmani 谈如何持续改进编码 Agent 的验证循环](/images/twitter-hots/2027-01-01/04-agent-ci-verification.jpg)](https://x.com/addyosmani/status/2138534760326774900)

---

## 5. 阿里发布 Qwen-Audio-4：全双工实时语音，识别支持 153 种语言

**Qwen（@Alibaba_Qwen）** 发布 **Qwen-Audio-4** 系列，三个模型均已在 Qwen Cloud 上线。**Live** 是面向实时语音交互和 Agent 协作的原生全双工模型，可以同时听和说，让对话与任务执行并行进行。**ASR** 支持 153 种语言的多模态上下文增强识别，提供实时说话人分离、视觉上下文和可控的文本润色。**TTS** 支持 138 种语言的可控语音生成，可分别控制音色和说话风格。

**Artificial Analysis（@ArtificialAnlys）** 的评测中，Qwen-Audio-4-ASR 以 1.58% 的词错误率位列非流式语音识别 AA-WER 指数第一，略低于 Seed ASR 2.5 的 1.59%，价格为每 1,000 分钟 1.68 美元；其转写速度为实时的 38 倍，但慢于最准确的 10 个模型中的大多数。Qwen 还表示，TTS 模型在 Artificial Analysis 两个 Speech Arena 榜单的英语类别中均排名第一。

**为什么值得看**：全双工让语音 Agent 不必等任务结束才能回应用户，用户也可以在执行过程中随时补充或纠正指令。对于远程指挥编码 Agent、会议记录和多语言客服等场景，这组模型提供了可以拆分选用的语音组件。

**原帖与资料**：[Qwen：发布 Qwen-Audio-4 的 Live、ASR 与 TTS 三个模型](https://x.com/Alibaba_Qwen/status/2138470285439598687)
[Artificial Analysis：评测 Qwen-Audio-4-ASR 的准确率、速度与价格](https://x.com/ArtificialAnlys/status/2138504748340740273)
[Qwen：称 Qwen-Audio-4-TTS 在两个 Speech Arena 英语榜单排名第一](https://x.com/Alibaba_Qwen/status/2138474505819578682)

[![Qwen 发布 Qwen-Audio-4 系列语音模型](/images/twitter-hots/2027-01-01/05-qwen-audio-4.jpg)](https://x.com/Alibaba_Qwen/status/2138470285439598687)

---

## 6. 开发者用 Astra 6.3 从零构建 C++ 游戏：只有手电筒照到的地方，时间才会流动

**@jankrom123** 展示了一款用 **Astra 6.3** 构建的游戏，**Greg Brockman（@gdb）** 随后转发称赞这种新的游戏创作方式。据开发者介绍，模型用 C++ 从零写出了游戏引擎和物理引擎，包含最多支持 1,000 万个水粒子的 GPU 流体模拟、超过百万个单元的体积火焰、自定义刚体动力学、植被和沙地效果，以及支持硬件光线追踪的渲染管线。

游戏的核心机制是局部时间模拟。世界中的不同部分，甚至每一滴水和一小团火焰，都有各自独立的时间。引擎每秒计算 120 次各处接收到的光照，并据此决定它们的时间流速，因此只有手电筒照到的区域才会继续运动。

**为什么值得看**：这个作品把一个抽象的玩法设想落实到了引擎、物理和渲染的底层实现中。它展示了编码模型在快速原型制作上的潜力：创作者可以先验证一个非常规的交互机制，而不必先投入数月搭建基础设施。

**原帖与资料**：[@jankrom123：展示用 Astra 6.3 从零构建的局部时间物理游戏](https://x.com/jankrom123/status/2138474705061310571)
[Greg Brockman：转发该游戏，称其为 Astra 创造新类型游戏的例子](https://x.com/gdb/status/2138580643252744533)

[![用 Astra 6.3 构建的手电筒局部时间游戏](/images/twitter-hots/2027-01-01/06-astra-game-local-time.jpg)](https://x.com/jankrom123/status/2138474705061310571)

---

## 7. 阿里 SkyCUA 让电脑操作 Agent 分快慢两路行动，街机游戏演示快 8.7 倍

**Min Choi（@minchoi）** 分享了阿里巴巴 Accio 团队参与开发的 **SkyCUA**，并附上论文和代码。SkyCUA 的 GitHub 仓库创建于北京时间 12 月 30 日，论文提交于北京时间 12 月 31 日凌晨。它解决的是电脑操作 Agent 每次点击前都要生成推理过程、导致响应缓慢的问题：快速分支可以直接预测点击等动作，较难的步骤则交给慢速分支处理，后者会留下简短计划供快速分支继续执行。代码采用 Apache-2.0 许可证。

项目页面显示，在 Marsh Shot 游戏演示中，SkyCUA-9B 用 1.25 秒清除全部 5 波目标，而 OpenAI 的 Skydive 用时 10.88 秒，前者快 8.7 倍；在另一个 16×16 点击网格测试中，速度提升为 3.65 倍。项目还展示了桌面、网页和移动端场景。

**为什么值得看**：许多界面自动化任务由大量简单、重复的操作组成，每一步都进行完整推理会累积明显延迟。SkyCUA 只在需要时调用慢速推理，为实时交互、游戏测试和高频界面操作提供了一条可自行部署研究的路线。那个最高的加速数字来自单个游戏演示，不能直接套用到所有桌面任务。

**原帖与资料**：[Min Choi：分享阿里 SkyCUA 快速控制电脑和游玩街机游戏的演示](https://x.com/minchoi/status/2138662479706370154)
[Min Choi：补充 SkyCUA 项目页、论文与代码链接](https://x.com/minchoi/status/2138662708853735702)
[SkyCUA：项目主页与演示对比](https://accio-org.github.io/SkyCUA)

[![阿里 SkyCUA 实时电脑操作演示](/images/twitter-hots/2027-01-01/07-alibaba-skycua.jpg)](https://x.com/minchoi/status/2138662479706370154)

---

## 8. 编码变得越来越便宜：Dwarkesh 谈消费者剩余，DHH 用一堆自定义 CLI 搭智能家居

**Dwarkesh Patel（@dwarkesh_sp）** 说，他在一周内使用每周仅 30 美元的订阅（他特别注明当时有假期双倍用量），就获得了相当于一名高级软件工程师工作一年的产出，其中大部分只是假期里随手尝试、很可能丢掉的想法。他认为这体现了 AI 带来的巨大消费者剩余。另一方面，**Theo（@theo）** 认为 200 美元的 Devin 套餐提供的用量还不如 20 美元的 Claude 套餐，这也是 T3 Code 不推出自己订阅的原因：很难与 Claude、Codex 和 Gemini 官方套餐提供的用量竞争。

成本下降也改变了个人开发的取舍。**DHH（@dhh）** 为 WiiM、KEF、Lutron、Ring、Google Home、Apple TV 等十类设备或系统分别编写了命令行工具，在上面加了一个网页应用，再通过 Omarchy 中的 Omi Agent 用语音执行命令。他表示，虽然也可以使用 Home Assistant，但当自己动手如此容易时，他更愿意打造绕开各家难用应用的专属工具。

**为什么值得看**：这些个人体验反映了 AI 编程的经济变化：用户开始为一次性想法和高度个性化的需求编写软件。与此同时，官方订阅提供的大量用量正在挤压第三方编程工具的定价空间。

**原帖与资料**：[Dwarkesh Patel：谈每周 30 美元订阅带来的大量编码产出与消费者剩余](https://x.com/dwarkesh_sp/status/2138458383166705694)
[Theo：比较 Devin 与 Claude 套餐用量，解释 T3 Code 为何不自建订阅](https://x.com/theo/status/2138525652915773569)
[DHH：用自定义 CLI、网页和语音 Agent 整合多种智能家居设备](https://x.com/dhh/status/2138696790157541446)
[DHH：解释为何选择自建工具而非 Home Assistant](https://x.com/dhh/status/2138697107364327868)

[![DHH 展示用自定义命令行工具和语音 Agent 整合的智能家居](/images/twitter-hots/2027-01-01/08-cheap-coding-custom-tools.jpg)](https://x.com/dhh/status/2138696790157541446)

---

## 9. OpenAI 数学仓库岁末更新：新增无外力三维 Navier–Stokes 爆破等研究结果

**@danintheory** 用「singular update」这个双关语宣布 OpenAI 数学仓库有了更新，引得不少研究者围观。仓库记录显示，2026 年 12 月 31 日新增了三组结果：无外力作用下三维 Navier–Stokes 方程的稳健爆破、牛顿多体系统中的爆炸与计算问题，以及真空中强弱宇宙审查猜想的失效。

其中，Navier–Stokes 的第四篇论文给出了在任意正黏性下、三维全空间中有限时间内稳定爆破的构造；第五篇构造了无穷多个稳定解的形态。宇宙审查方面，新论文称其构造了一组开放的四维光滑真空初始数据，使弱宇宙审查和强宇宙审查同时失效。

**为什么值得看**：这批预印本涉及流体力学、天体力学和广义相对论中的基础问题。集中公开详细论文，便于数学界逐篇检查论证；在独立审阅完成之前，这些结论仍应作为待验证的研究结果来看待。

**原帖与资料**：[@danintheory：宣布 OpenAI 数学仓库更新](https://x.com/danintheory/status/2138766014485864878)
[GitHub：OpenAI 数学仓库 12 月 31 日更新记录](https://github.com/openai/math/blob/main/history.md#december-31-2026)

[![OpenAI 数学仓库宣布 12 月 31 日更新](/images/twitter-hots/2027-01-01/09-openai-math-update.jpg)](https://x.com/danintheory/status/2138766014485864878)

---

## 10. Tesla 展示 Optimus Gen 3：仅依靠机身摄像头与计算设备自主完成任务

**Tesla（@Tesla）** 发布了 **Optimus Gen 3** 的演示视频，称视频中的所有动作均为自主完成，没有远程操控，完全依靠机器人自身的摄像头和 AI 计算设备。**Elon Musk（@elonmusk）** 补充说，这些不是预设好的演示，Optimus 整天都在自主执行这些任务。**Min Choi（@minchoi）** 在转述中提到，视频包含机器人一对一踢足球、合作搬运沙发以及自行纠正错误等场景。

**Ashok Elluswamy（@aelluswamy）** 介绍，新一代机器人的躯干和手部拥有更多自由度，因此更加灵活，这对自主行动很重要；它的设计也考虑了大规模制造。Tesla 计划先让机器人承担制造业、建筑业和采矿业中危险、繁重的体力劳动，之后再进入家庭。

**为什么值得看**：具身智能正从单项动作演示走向需要感知、协作和纠错的连续任务。Optimus Gen 3 能否在工厂等真实环境中稳定、低成本地重复这些表现，将决定 Tesla 所描述的「随时可用的体力劳动」何时成为现实。

**原帖与资料**：[Tesla：发布 Optimus Gen 3 全自主演示视频](https://x.com/Tesla/status/2138675713834365309)
[Ashok Elluswamy：介绍新一代机器人的自由度、可制造性与部署计划](https://x.com/aelluswamy/status/2138713381699715213)
[Elon Musk：强调演示并非预设内容](https://x.com/elonmusk/status/2138723985147982294)
[Min Choi：概述视频中的足球、搬运沙发和纠错场景](https://x.com/minchoi/status/2138730670822129784)

[![Tesla Optimus Gen 3 自主执行任务的演示](/images/twitter-hots/2027-01-01/10-tesla-optimus-gen3.jpg)](https://x.com/Tesla/status/2138675713834365309)
