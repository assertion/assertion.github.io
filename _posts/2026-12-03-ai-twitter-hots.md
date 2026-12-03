---
layout: post
title: "AI Twitter 热点 · 2026-12-03"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Grok Build, Cursor, OpenAI, GPT-6 Astra, Sol 6.2, SpaceX, Claude, AWS AI Factories, Amazon Bedrock, Dots, ChatGPT, Agent Management Science, Rex, Gestalt, Devin, AgentRun, T3 Code, Antigravity
lang: zh
translation_key: ai-twitter-hots-2026-12-03
issue: 80
item_count: 10
headline: "OpenAI 模型重回 Grok Build，Claude 可在企业机房运行，Dots 进入 Plus 与欧盟"
highlights:
  - label: "Grok Build"
    text: "OpenAI 与 SpaceX 达成新协议，OpenAI 模型继续留在 Grok Build（原 Cursor）里，并将向更多开发者和企业开放 Astra。Grok Build 官方称，整个 GPT 6 家族（包括 Astra 和 Sol 6.2）现已可用，并会继续支持第三方模型。"
  - label: "AWS AI Factories"
    text: "AWS 宣布，企业可以通过 AI Factories，在自己的数据中心里经 Amazon Bedrock 运行 Anthropic 的 Claude 和 OpenAI 的模型。AWS 负责建设和运维专用基础设施，推理留在客户的安全边界内，可用区域因地理位置而异。"
  - label: "Dots"
    text: "OpenAI 宣布 Dots 已包含在全球 Plus、Pro、Business 和 Enterprise 方案中，并覆盖欧盟、英国、冰岛、挪威、瑞士和列支敦士登。萨姆·奥特曼还说，ChatGPT 应用同步做了一次他更喜欢的改版。"
products: [Grok Build, Cursor, OpenAI, GPT-6 Astra, GPT-6 Sol, SpaceX, Claude, Anthropic, AWS AI Factories, Amazon Bedrock, Dots, ChatGPT, Agent Management Science, Rex, Gestalt, Devin, AWS Transform, AgentRun, T3 Code, Antigravity]
stats:
  - value: "35% → 78%"
    caption: "作者给出的数字：调整 agent 组织方式后，GPT-6.1 Sol 集群在最难的 ArXivMath 题目上的解题率"
  - value: "10 万+"
    caption: "Mitchell Hashimoto 所说的 Rex 每日活跃测试者数量"
  - value: "100 万美元"
    caption: "AgentRun Cloud 上线时，合作方提供的积分总额"
stat:
  value: "35% → 78%"
  caption: "作者给出的数字：调整 agent 组织方式后，GPT-6.1 Sol 集群在最难的 ArXivMath 题目上的解题率"
---

周四的时间线被一件事占满：OpenAI 的模型重新回到了 Grok Build。OpenAI 在一份 8 月声明的更新里写道，他们已与 SpaceX 达成新协议，模型继续留在这家原名 Cursor 的编程工具里，并会向更多开发者和企业开放 Astra；协议同时加强了对模型及其输出用途的保护。Grok Build 官方同步宣布，整个 GPT 6 家族现已可用，包括 Astra 和 Sol 6.2，并承诺继续支持第三方模型。同一天，AWS 把 Claude 和 OpenAI 的模型送进了企业自己的机房，Dots 也对 Plus 用户和欧盟开放。

## 今日推荐

- **Grok Build**：OpenAI 与 SpaceX 达成新协议，GPT 6 家族（含 Astra、Sol 6.2）重回这款原名 Cursor 的编程工具。
- **AWS AI Factories**：Claude 和 OpenAI 模型可通过 Amazon Bedrock 在企业自有数据中心运行，AWS 负责建设和运维。
- **Dots**：Plus 及更高档位全球可用，并覆盖欧盟等地；ChatGPT 应用同时改版。

## 1. OpenAI 模型重回 Grok Build（原 Cursor）

OpenAI 官方发帖说，他们与 SpaceX 的团队达成了新协议，把 OpenAI 的模型（包括 Astra）带到 @Build（原 Cursor）。帖子还写到，双方在技术上取得了重要进展，因此模型可以继续留在开发者天天使用的工具里。

更完整的口径写在 OpenAI 今年 8 月那篇声明的更新里。12 月 2 日的更新说：新协议让 OpenAI 模型继续在 Grok Build（原 Cursor）中可用，并将向更多开发者和企业开放 Astra；协议对模型及其输出的用途设置了更强的保护，同时叠加上 OpenAI 自己在安全机制上的改进和持续投入。

要理解这件事为什么会被当成「回来了」，需要看同一页上更早的两段更新。8 月 28 日，OpenAI 通知 SpaceX，打算终止向 Cursor 提供模型的合同，拟议停供日期是 11 月 12 日。官方给出的理由是：根据他们与马斯克相关公司打交道的经验，无法确信 SpaceX 会在服务条款范围内使用这些技术。11 月 12 日，他们又宣布暂时延长 Cursor 的模型访问，并说会视进展再更新。这次 12 月 2 日的新协议，等于把停供的计划收了回去。

Grok Build 官方同步发帖：OpenAI 模型现在可以在产品里使用，包括整个 GPT 6 家族（Astra、Sol 6.2）。他们还写到，会继续支持多种第三方模型，让用户自己选。Grok Build 的 CEO Michael Truell 转发了这条官方宣布。Grok Bot 团队的 lauren 的反应很直接：「we are so back」。

**为什么值得看**：这不是一次普通的模型上架。Cursor 被 SpaceX 收购后，OpenAI 一度要切断供应，后来又延期，现在用新协议把模型送了回来，并且明确提到对输出用途的更强保护。对还在用这款工具的人来说，可以重新把 OpenAI 的模型（包括 Astra）当作可选方案之一。至于财务条款，公开材料里没有披露。

**原帖与资料**：[OpenAI：与 SpaceX 达成新协议，模型进入 Grok Build](https://x.com/OpenAI/status/2128275305320399293) · [Grok Build：GPT 6 家族现已可用](https://x.com/build/status/2128274521883054094) · [lauren：we are so back](https://x.com/poteto/status/2128278962803798400) · [OpenAI 声明更新：Our decision on Cursor following its acquisition by SpaceX](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/)

[![Grok Build 官方视频封面：宣布 OpenAI 模型（包括 GPT 6 家族）现已可用](/images/twitter-hots/2026-12-03/01-grok-build.jpg)](https://x.com/build/status/2128274521883054094)

---

## 2. Claude 与 OpenAI 模型可在企业自己的机房运行

Claude 官方账号宣布：在获批的地理区域内，Claude 现在可以通过 AWS AI Factories 在企业本地运行。组织可以在自己的数据中心使用 Claude，提示词和输出都留在自己的机房里，基础设施由 AWS 建设和运维。一条后续帖补充：新的 Claude 模型会在它们登陆 AWS 区域时同步提供，具体可用性因地理位置而异。

Anthropic 的说明写得更细：客户提供机房空间、电力和制冷，AWS 按与 AWS 区域相同的安全与运维标准来建设和运营这套专用部署。Claude 通过 Amazon Bedrock 在 AI Factory 内提供服务，推理完全跑在客户数据中心的 AI 基础设施上。文章把适用对象写成受监管、有数据主权要求的工作负载，并提到可使用 Claude Opus、Sonnet、Haiku，Fable 模型的访问因地区而异；Enterprise Frontier Safeguards（公开测试）也会提供。入门方式是联系 Anthropic 客户团队。文末注明：Amazon 是 Anthropic 的投资者。

同一主题上，OpenAI 也发了公告：客户现在可以通过 Amazon Bedrock，在自己的数据中心运行 OpenAI 的模型；AWS 建设和运营专用基础设施，推理留在客户的安全边界内，并且可以使用与 AWS 区域里相同的 Bedrock API。Greg Brockman 转发时写到：与 AWS 合作，现已支持模型的本地部署。

AWS 12 月 2 日的 What's New 把两边写在了一起：AWS AI Factories 现在通过 Amazon Bedrock 提供 Anthropic 的 Claude 以及 OpenAI 的模型，推理在客户自己的数据中心完成，面向有严格安全、监管和数据主权要求的负载。AWS Nitro System 为 Trainium 和 NVIDIA GPU 提供「零运维人员访问」，限制的设计目标是防止任何人（包括 AWS 运维人员和模型提供方）接触客户的敏感数据。模型可用性因地理位置而异。

**为什么值得看**：以前要用前沿模型，往往只能在云上推理，或者自己在机房里跑更小的模型。AWS 现在提供第三条路：机房还是你的，机器由 AWS 来建、来管，API 仍是 Bedrock。对金融、法律、芯片和政府这类不能把提示词送出边界的团队，这是一次可以认真评估的落地方式。但它不是「下载权重自己部署」，可用区域、机型配置和价格都要跟 AWS 或 Anthropic、OpenAI 单独确认。

**原帖与资料**：[Claude：通过 AWS AI Factories 在本地运行](https://x.com/claudeai/status/2128280613883162826) · [Claude：新模型将随 AWS 区域上线](https://x.com/claudeai/status/2128280617129275698) · [OpenAI：模型可在客户数据中心运行](https://x.com/OpenAI/status/2128193948124619259) · [Anthropic 说明：Run Claude on premises via AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) · [AWS What's New：AI Factories 把前沿模型带进客户数据中心](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/)

[![Claude 官方配图：通过 AWS AI Factories 在企业数据中心运行 Claude](/images/twitter-hots/2026-12-03/02-ai-factories.jpg)](https://x.com/claudeai/status/2128280613883162826)

---

## 3. Dots 进入 Plus 并覆盖欧盟，ChatGPT 应用改版

OpenAI 官方发帖说，Dots 现在已包含在全球的 Plus、Pro、Business 和 Enterprise 方案中；欧盟、英国、冰岛、挪威、瑞士和列支敦士登也包括在内，正在向 ChatGPT 推送。官方博客把档位写得更清楚：Dots 面向全球的 ChatGPT Plus，并向欧洲经济区、英国和瑞士扩大可用范围；它已在 Plus、Pro、Business Standard 和 Business Premium 上全球可用，并在 ChatGPT Enterprise 上默认开启。

博客把 Dots 定位为「会主动做事的个人助手」：它可以持续承担责任，按你的方式把事情做完，并在你开口之前找机会帮忙。举例包括盯账单、按价保政策申请退差价、按预算找房源，以及在工作里发现发布前的缺陷、跟进销售管道。萨姆·奥特曼转发时写到：Dots 今天进入 Plus，也进入欧盟；同时 ChatGPT 应用做了一次他更喜欢的改版。

**为什么值得看**：Dots 不再只是更高档位或部分地区的能力，Plus 用户和欧盟用户可以在 ChatGPT 里直接用。它更接近一个会持续盯事情的助手，而不是一次问一次答的对话框。至于它实际能连接哪些应用、会不会自作主张，还是要看账号里已经打开的权限和你自己的设置。

**原帖与资料**：[OpenAI：Dots 进入 Plus、Pro、Business 和 Enterprise，并覆盖欧盟等地](https://x.com/OpenAI/status/2128136924430991456) · [Sam Altman：Dots 进入 Plus 和欧盟，ChatGPT 应用改版](https://x.com/sama/status/2128248766792618217) · [官方博客：Bringing dots to more people in ChatGPT](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/)

[![OpenAI 官方视频封面：Dots 进入更多 ChatGPT 方案](/images/twitter-hots/2026-12-03/03-dots.jpg)](https://x.com/OpenAI/status/2128136924430991456)

---

## 4. Agent Management Science：把管理学用到 agent 集群上

Northeastern 大学的 Weiyan Shi 发帖说，他们发现人类的管理学也能放大 AI agent 的表现。一个例子是：只调整 agent 的组织方式，就把 GPT-6.1 Sol 集群在前沿数学题上的解题率提高了一倍以上，从 35% 到 78%。他们把这套研究称为 Agent Management Science，并发了一组线程。

配套博客由 Northeastern 与 Stanford 的团队合作撰写，标注日期为 2026 年 12 月 1 日，今天在 X 上被广泛转发。文章把 AMS 定义成：研究如何组织、监督一个或多个 AI agent，以达成特定目标。他们用管理学里的思路设计了一套数学证明系统，并称其在最难的 ArXivMath 题目上，把 GPT-6.1 Sol 的成功率提高了一倍以上。作者还写到，群体思维、权变理论和迷信学习等管理学概念，同样会出现在 agent 身上。数字来自作者自己的实验，不是我们的复现。

elvis 在时间线上推荐了这组线程，认为 agent 团队和集群的一个新缩放轴是「怎么管理」，而不仅是换更强的模型。

**为什么值得看**：很多人已经在用多 agent 分工写代码、做题或做研究，但系统怎么搭，常常还是靠试错。这项工作把「组织方式」单独拿出来当一个可测量的变量，并且给出了一组相当显眼的数字。如果你也在跑 agent 集群，值得去看他们具体改了哪些结构，而不是只记住 35% 和 78% 这两个数。

**原帖与资料**：[Weiyan Shi：介绍 Agent Management Science](https://x.com/shi_weiyan/status/2128217977581355515) · [Weiyan Shi：管理将成为 agent 的新缩放轴](https://x.com/shi_weiyan/status/2128217990088843540) · [elvis：关注 agent 管理这个缩放轴](https://x.com/omarsar0/status/2128235639829045605) · [博客：The New Science of Managing Agents](https://agent-sciences.org/blog/ams)

[![Weiyan Shi 配图：Agent Management Science 与组织方式对解题率的影响](/images/twitter-hots/2026-12-03/04-ams.jpg)](https://x.com/shi_weiyan/status/2128217990088843540)

---

## 5. Rex：超过 10 万日活测试者，以及和 tmux 不同的架构

Mitchell Hashimoto 发了一条长帖，谈 Rex 和传统终端复用器的架构差异。他写到，自己早先发过介绍视频时还没有任何测试者，而现在每天已有超过 10 万活跃测试者，用来证明这套模型「能工作，而且更好」。

他把 Rex 说成「不只是终端，而是所有工作的复用器」，但这次只把终端拿出来讲。tmux、zellij、screen 的共同设计是：终端、传输和复用器分开，并且按屏幕差分来工作，只把视口渲染给用户。他认为这条路是架构上的死胡同。Rex 则把终端、传输和复用器合并（也可以选用 SSH 做传输），把完整的 pty 流转给客户端，并要求客户端跑完整的终端模拟器。

他举了几个因此而来的差别：客户端可以做原生滚动、文本选择，以及不同客户端停在不同位置的不同步滚动；Rex 能看到你在各个终端里做什么，从而在网络不好时优先保障当前焦点终端的流量；因为没有终端嵌套，也不必再上复杂的 leader key。他特别写明：这些都是自托管，数据不会离开你的设备。配图是两张架构图，他承认图是用 AI 画的，但内容是他自己的。

**为什么值得看**：终端复用器通常被看成已经定型的工具。Hashimoto 给出的不是新主题或新快捷键，而是一套不同的底层取舍，并且用超过 10 万日活测试者来为自己的方向背书。数字是作者自己说的。对已经在用 tmux，或正在给编码 agent 准备终端环境的人，这是一篇可以把架构图画下来对照的说明，而不是一份发版说明。

**原帖与资料**：[Mitchell Hashimoto：Rex 与传统复用器的架构差异](https://x.com/mitchellh/status/2128264539456278960)

[![Mitchell Hashimoto 配图：Rex 与传统终端复用器的架构对比](/images/twitter-hots/2026-12-03/05-rex.jpg)](https://x.com/mitchellh/status/2128264539456278960)

---

## 6. Gestalt：先想设计，再指挥编程模型去实现

Ben South（@bnj）发帖介绍 Gestalt：一个围绕创造力、而不是围绕写代码来构建的设计模型。它的工作方式是先把设计想清楚、四处探索，再指挥多组编程模型去实现它的设想。他写到，结果本身就说明问题。帖子发布后的 12 小时里，Gestalt 会在评论区现场为想法做设计。Garry Tan 转发时称它是「新的 SOTA 设计模型」。

这不是一次大公司发版，公开材料里也没有一份我们可以核对的评测表。「SOTA」是转发者的说法，不是一份独立榜单。它真正值得看的地方在于分工：设计模型负责判断和探索，编程模型负责落地。

**为什么值得看**：很多产品仍把「会写代码的模型」直接用在做界面上，设计和实现混在一次对话里。Gestalt 把设计当成先于编码的一步，再用编程模型去执行。这对已经在用编码 agent 出页面、出应用的人，是一个可以对照的工作方式。至于它是不是真的比现有模型更好，还得看实际作品，而不是口号。

**原帖与资料**：[Ben South：介绍 Gestalt](https://x.com/bnj/status/2128237377483350340) · [Garry Tan：新的 SOTA 设计模型](https://x.com/garrytan/status/2128241906740310464)

[![Ben South 介绍 Gestalt：先完成设计，再指挥编程模型落地](/images/twitter-hots/2026-12-03/06-gestalt.jpg)](https://x.com/bnj/status/2128237377483350340)

---

## 7. Devin 用上 GPU，并进入 AWS Transform

Cognition 宣布，Devin 的云端虚拟机现在有了 GPU。官方博客写于 12 月 2 日：团队可以在 Devin Cloud 里直接使用 NVIDIA T4，用于图形、游戏开发、机器学习或科学计算，并说会有更多 GPU 支持随后推出。每台 GPU 虚拟机独占一张真正的 T4，而不是模拟卡或共享卡，做法是 PCI passthrough。在此之前，除了 Mac 之外，Devin 的云端虚拟机没有硬件加速图形，图形密集型应用往往要靠 Devin Outposts 自带硬件才能实测。

为了展示这套能力，他们同时推出面向独立游戏开发者的积分计划：申请后可获得超过 9,000 美元的 Devin 积分，如果游戏增长很快，上限可以提高到 6.5 万美元。官方帖还点名了 Unity、Unreal Engine 和 Godot。

同一天，Cognition 还宣布 Devin 进入 AWS Transform。AWS Transform 负责把遗留代码现代化，Devin 接着做让它在 AWS 上真正跑起来的工作，由工程师审查改动并决定什么可以发布。官方博客说，你可以在 AWS Transform 控制台的任务聊天里直接开一个 Devin 会话；Devin 会读转换报告和更新后的代码，提出下一步，改代码、跑测试并提交 pull request，审查和合并仍由人来做。使用前提包括：AWS 账号已开通 AWS Transform custom agents、已有 Devin 订阅并接好仓库，以及在 AWS Marketplace 订阅 Devin for AWS Transform。

**为什么值得看**：编码 agent 若只能编译、不能「看见」画面，做游戏和图形应用时就会在最后一公里停住。Devin 给云端会话接上独占的 T4，是为了把「写、跑、看、再改」这个循环补完。AWS Transform 那一条则把同一只 agent 放进企业遗留系统现代化的流水线里，但发布权仍在工程师手里。积分额度是官方活动数字，申请条件和是否还开放，要以官网为准。

**原帖与资料**：[Cognition：Devin 用上了 GPU](https://x.com/cognition/status/2128179682491486613) · [Cognition：Devin 进入 AWS Transform](https://x.com/cognition/status/2128278587392262504) · [官方博客：Devin Gets a GPU](https://devin.ai/blog/devin-gets-a-gpu) · [官方博客：Devin in AWS Transform](https://devin.ai/blog/devin-in-aws-transform)

[![Cognition 官方视频封面：Devin 的云端虚拟机现已支持 GPU](/images/twitter-hots/2026-12-03/07-devin.jpg)](https://x.com/cognition/status/2128179682491486613)

---

## 8. AgentRun Cloud 上线，并提供合作方积分

AJ Asver（@_aj）宣布，AgentRun Cloud 今天上线。他把它写成「开放的」agent 平台，并由 OpenAI、Daytona、fal、Firecrawl、Render、Groundbox、Agent37、Monid、Orgo、Particle 等合作方提供总额 100 万美元的积分。

产品自己强调的是三层选择：运行时可选 Codex、Claude、Pi、Cursor、OpenCode 和 Goose 等，后续还会加；模型不绑定单一提供商，换更强或更便宜的模型时不必重建 agent；计算资源有多种沙箱、GPU 或手机可选，换栈只改配置。平台负责编排、扩缩、优化、自我改进、评估和可持久执行。可以自托管，也可以用 AgentRun Cloud，官方称云端开箱即有多种模型、计算和工具提供方，不必自己去接 API 密钥。Garry Tan 也转发了这条，理由是实验室和云厂商想把人锁进自己的模型和生态，而如果要在智力和成本之间做选择，应该用开放的平台。

**为什么值得看**：编码 agent 的锁定，往往发生在运行时、模型和沙箱这三层。AgentRun 把这三层都做成可替换的配置，并在上线时用合作方积分降低尝试成本。积分总额是官方宣布的数字，具体每人能领多少、哪些已经发完、有效期多久，要以他们的领取页为准，不宜把 100 万美元理解成每个人都能拿到的额度。

**原帖与资料**：[AJ Asver：AgentRun Cloud 上线](https://x.com/_aj/status/2128189133357007234) · [AgentRun](https://agentrun.ai)

[![AJ Asver 视频封面：宣布 AgentRun Cloud 上线](/images/twitter-hots/2026-12-03/08-agentrun.jpg)](https://x.com/_aj/status/2128189133357007234)

---

## 9. Theo：T3 Code 将补回 Antigravity 的用量信息

Theo 发帖说，当天结束前，他们会把 Antigravity 的用量限额重新做回 T3 Code。他引用的是一条关于「agy usage」的帖子：和 `agy -p "/usage"` 相同的额度查询，只是少打几个字，也支持 `--json`。

这不是一条新功能发布说明，而是对近期 T3 Code 里 Antigravity 用量查询或限额展示出了问题的回应。昨天的摘要已经写过 Google 更新 Antigravity 条款、以及账号封禁是否会牵连整个 Google 账号的讨论，那些不是今天才发生的事。Theo 在帖子发出时给出的时间点是「当天结束前」，我们没有把它后续是否已经上线再单独核实成一条新的完成声明。

**为什么值得看**：对通过 T3 Code 使用 Antigravity 的人，用量还剩多少是每天都要看的信息。条款和封禁讨论还在余波里，先把额度查询补回来，至少能减少「不知道自己还能不能用」的不确定性。具体以 T3 Code 当天晚些时候的实际界面为准。

**原帖与资料**：[Theo：当天结束前把 Antigravity 用量限额做回 T3 Code](https://x.com/theo/status/2128227347086373020) · [Shengzhe：agy usage 额度查询](https://x.com/shengzheyao/status/2128026842334384137)

[![Theo：T3 Code 将在当天结束前补回 Antigravity 的用量信息](/images/twitter-hots/2026-12-03/09-t3-usage.jpg)](https://x.com/theo/status/2128227347086373020)

---

## 10. 宝玉：不再用传统方式「看」代码做审查

宝玉（@dotey）写了一条很长的实践说明：他已经不再让 AI 去审查代码，因为只是「看」代码没有太大意义。在使用 coding agent 之前，他审查代码还比较认真，会先看要解决什么问题、设想自己会怎么做，再对照对方的实现。但后来发现，很多看起来没问题的代码合进测试环境后还是会出问题，因为有些问题只有跑起来才知道。

他把尤其是 GitHub Copilot 这类不带运行环境的代码审查，说成只能提出一些鸡毛蒜皮的小问题，除了浪费 token 和来回拉扯的时间，收益不大。他期望的好审查有两类：一是能明显指出设计问题，二是能验证出代码问题，尤其是单元测试和集成测试难以覆盖的情况。

他现在的做法是拆成两步。相对复杂的功能，先让 agent 写设计文档，自己看，必要时再让另一个模型帮着审一下方向；简单功能可以跳过这一步。功能做完后，不再找 agent 审查代码，而是新开一个会话，把原先的功能说明和设计文档发给它，让它做验收，并在本机用 Computer Use 或 Browser Use 实际跑一遍，同时提供截图、录屏或报告作为证据。如果发现问题，可以可选择让它直接修。涉及安全和成本的改动，他仍然会做更细致的代码审查。总结成一句话：传统的 Code Review 被拆成了设计审查和结果验证。

**为什么值得看**：当 agent 开始大规模写代码，要不要继续沿用「人看 diff、或再让模型看一遍 diff」就会变成具体的流程问题。宝玉给出的答案很明确：先审设计，再验结果，而且验收必须在能真正跑起来的环境里完成。这是一份可对照的个人实践，不是一份可以原样搬进所有仓库的规范，尤其是在安全和成本相关的改动上，连他自己也留了例外。

**原帖与资料**：[宝玉：不再用 AI「看」代码做审查](https://x.com/dotey/status/2128204210994925990)

[![宝玉谈自己不再用传统方式让 AI 审查代码，而是改成设计审查和结果验收](/images/twitter-hots/2026-12-03/10-dotey-review.jpg)](https://x.com/dotey/status/2128204210994925990)
