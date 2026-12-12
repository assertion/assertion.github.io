---
layout: post
title: "AI Twitter 热点 · 2026-12-12"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, GPT-6.3 Astra, Codex, OpenAI, Warp, software factory, Devin, Devin Bots, Claude Code, Theo, Linear, Gemini 4 Neon, Rails, pi, Radius, CrommaCode, Simbox, Grok Build, AMD
lang: zh
translation_key: ai-twitter-hots-2026-12-12
issue: 89
item_count: 10
headline: "GPT-6.3 Astra 发布并进入 Codex，poteto 用二维码展示 software factory as code，Devin Bots 可以在你自己的机器上设 outpost"
highlights:
  - label: "GPT-6.3 Astra"
    text: "OpenAI 发布 GPT-6.3 Astra，称它是自家最好的编码模型，并在 Codex 和 API 上线。Plus、Pro、Business 的用量是 GPT-6.2 Astra 的 3 倍，Codex 新增 Persistent mode。Theo 说这是他用过最好的模型，名字本该叫 GPT-7。"
  - label: "software factory as code"
    text: "poteto 发帖 introducing software factories as code，配图是一张二维码。Warp 的 Zach Lloyd 回复 your factory is ready，并给出按这张参考架构逐阶段实现的 poteto-factory 示例。"
  - label: "Devin Bots"
    text: "Cognition 说，Devin Bots 原本在云端运行，现在可以控制你拥有的任何机器：笔记本、GPU、Modal 容器，甚至 Roomba。只要让 Devin Bot 设一个 outpost。"
products: [GPT-6.3 Astra, Codex, OpenAI, Warp, Devin, Devin Bots, Claude Code, Linear, Gemini 4 Neon, pi, CrommaCode, Simbox, Grok Build]
stats:
  - value: "3 倍"
    caption: "GPT-6.3 Astra 在 Plus、Pro、Business 上相对 GPT-6.2 Astra 的用量"
  - value: "69.6%"
    caption: "Gemini 4 Neon 在 Agents on Rails 的 46 个真实 Rails 任务上的准确率"
  - value: "10"
    caption: "本期收录的讨论条数"
stat:
  value: "3 倍"
  caption: "GPT-6.3 Astra 在 Plus、Pro、Business 上相对 GPT-6.2 Astra 的用量"
---

周六的时间线，讨论最集中的是 OpenAI 发布 GPT-6.3 Astra。官方称它是自家最好的编码模型，在 Codex 和 API 上线，Plus、Pro、Business 的用量提到 GPT-6.2 Astra 的 3 倍，Codex 还加了 Persistent mode，可以在一个请求上花更长时间。Theo 说这是他用过最好的模型，名字本该叫 GPT-7。Devin、GitHub Copilot 和 Linear Code 也宣布接入这个模型。

产品侧，poteto 用一张二维码发了 introducing software factories as code，Warp 随后给出按这张图实现的示例。Cognition 让 Devin Bots 可以在你自己的机器上设 outpost。Lydia Hallie 说明 Claude Code 更新了 sandbox 文档：sandbox 是安全网，不是安全边界，sandbox 本身没有变。

观点和评测侧，Theo 说他不喜欢开发者用的每个程序都被做成 IDE，这条引用的是 Linear 在 Orbit 上发布的新 Linear。Rails 的 Agents on Rails 把 Gemini 4 Neon 排在第一。pi 里出现了一次 Radius 广告，mitsuhiko 解释 Radius 是 Earendil 打算赚钱的地方，但完全可选。chunxiangai 展示了 CrommaCode 正在开发的工程架构可视化。DHH 转发 Simbox，说 Apple 的锁定正在被快速撬开。Grok Build 的一条案例说，AMD 把 GPU 诊断工具的开发从大约一个月缩短到大约一周。

## 今日推荐

## 1. GPT-6.3 Astra：发布，进入 Codex，并带来 Persistent mode

OpenAI 发帖介绍 GPT-6.3 Astra：它可以端到端做出以前的模型做不到的东西，包括这条发布视频。官方说它在编码、视觉设计和专业工作上树立了新的前沿，也是更好的协作者。当天开始推出，Plus、Pro、Business 在同一套餐上的用量是 GPT-6.2 Astra 的 3 倍。

线程里的补充：GPT-6.3 Astra 第一次能直接感知运动和声音，可以把语气变化或画面外的声音和屏幕上发生的事联系起来；把视频帧放在一起处理，用的 token 更少。它也更擅长制作和编辑视频、动画。官方称这是他们最好的编码模型，并继续扩大 Astra 在成本效率上的领先：在 Terminal-Bench 4.1 上，GPT-6.3 Astra 的分数高于 Gemini 4 Neon、Opus 5.5 和 Fable 5.2，每个任务的估计成本是 Opus 的三分之一。前端能力也有提升，布局、间距和字体更好。Persistent mode 让模型可以在一个请求上花更多时间，甚至超过一天，去探索更大胆的做法，并通过反复实验改进结果。它从当天开始向 ChatGPT Work 和 Codex 的 Plus、Pro、Business、Enterprise、Edu 用户推出；API 里的 gpt-6.3-astra 是他们迄今最快的前沿模型，标准价格与 GPT-6.2 Astra 相同。

Tibo Sottiaux 说，这是第一个让一切都对上的模型：聪明、高效、好用，并带有原生视频和音频理解。他还说，更新桌面应用或 CLI 就能用上，Persistent mode 下模型会走得更远，可能在最难的任务上工作数天。Sam Altman 说：「请原谅我们上一个模型。We are so back。」

Theo 说，GPT-6.3 Astra 是他用过最好的模型，唯一做错的是名字，本该叫 GPT-7；OpenAI 从第三跃回第一，这已经是他几乎所有事情的默认模型。他后来用一组自己真正想做的 issue 和功能，让四个相关模型分别去做，说 6.3 Astra 在各项指标上都领先，完成工作的时间也大约只有一半。jxnl 说 Persistent mode 是他最喜欢的部分：可以在两场会议之间给 Codex 一个小时，或者整夜给它八个小时。它不是 Auto，也不是 Max 之上的又一个推理档位，而是一种更贴近时间的 test-time compute 控制方式。

接入方面，Cognition 说 GPT-6.3 Astra 已在 Devin 可用：在 FrontierCode 2.0 上得分 44.1%，与 GPT-6.2 Astra 持平，成本大约是后者的四分之三。GitHub 说它已在 GitHub Copilot 全面可用。Linear 说它已在 Linear Code 上线。

**为什么值得看**：这是当天讨论量最大的模型发布，而且直接落在 Codex 上。讨论里被反复提到的不只是分数，还有 3 倍用量、Persistent mode，以及它进入 Devin、Copilot 和 Linear Code。

**原帖与资料**：[OpenAI：介绍 GPT-6.3 Astra](https://x.com/OpenAI/status/2131466959531442389)
[OpenAI Devs：编码、专业工作和设计的新旗舰模型](https://x.com/OpenAIDevs/status/2131467777986945381)
[OpenAI：最好的编码模型，以及 Terminal-Bench 4.1](https://x.com/OpenAI/status/2131478545449046096)
[OpenAI：Persistent mode](https://x.com/OpenAI/status/2131479151567843480)
[OpenAI：在 ChatGPT Work 和 Codex 推出](https://x.com/OpenAI/status/2131479599213351401)
[Sam Altman：GPT-6.3 Astra is here](https://x.com/sama/status/2131470192236515461)
[Tibo Sottiaux：3 倍用量和 Persistent mode](https://x.com/thsottiaux/status/2131473806346813510)
[Theo：用过最好的模型](https://x.com/theo/status/2131468497335316838)
[Theo：四个模型做真实 issue 的比较](https://x.com/theo/status/2131549224936591781)
[jxnl：Persistent mode](https://x.com/jxnlco/status/2131467472536781021)
[Cognition：GPT-6.3 Astra 进入 Devin](https://x.com/cognition/status/2131492670165950751)
[GitHub：GPT-6.3 Astra 在 Copilot 全面可用](https://x.com/github/status/2131552150849536035)
[Linear：GPT-6.3 Astra 在 Linear Code 上线](https://x.com/linear/status/2131495109216842142)

[![GPT-6.3 Astra 发布画面：雨夜赛道上的橙色赛车，文字写着 Introducing GPT-6.3 Astra](/images/twitter-hots/2026-12-12/01-gpt-6-3-astra.jpg)](https://x.com/OpenAI/status/2131466959531442389)

---

## 2. software factory as code：poteto 的二维码，和 Warp 的示例

poteto 发帖：introducing software factories as code。帖子没有正文说明，配图是一张二维码。随后他回复 here's a better one，又给了一张二维码。

Warp 的 Zach Lloyd 引用这条帖子回复：your factory is ready。链接指向 warpdotdev/warp-factory-examples 里的 examples/poteto-factory。示例 README 写明，这是按 poteto 那条参考架构逐阶段实现的端到端企业 software factory：一个战略请求经过 intake、十二个强调规格严谨性的阶段，以及一次治理同步，最后交付一份可审查的提案和恰好一个 poteto.txt。流程里有把 factory.yaml 编码成 factory.qr.png、并证明解码结果逐字节一致的步骤。任何角色都不会自行合并或采用提案，由人决定是否采纳。

Zach Lloyd 还介绍了他们正在做的 Factory Blueprints：一份轻量 YAML，包含 Stages、Transitions 和 Gates。阶段说明 agent 在工厂的每一站做什么，转移用自然语言规则说明何时进入下一阶段，gate 说明何时等待人类队友批准。他说，规则是语义化的，所以流程清楚、可检查，同时仍让 agent 在需要时自行判断。

这接在前一天 Warp 发布 Open Factory Spec 的讨论之后，但 poteto 的二维码和 Warp 的示例是当天的新帖。

**为什么值得看**：software factory 正在被写成可以放进仓库的定义。poteto 用二维码来呈现这件事，Warp 则把它落成一个可运行的示例，并继续讨论怎样给 agent 的工作流留出判断空间。

**原帖与资料**：[poteto：introducing software factories as code](https://x.com/poteto/status/2131281895103385616)
[poteto：here's a better one](https://x.com/poteto/status/2131283341597106297)
[Zach Lloyd：your factory is ready](https://x.com/zachlloydtweets/status/2131469204981166206)
[Zach Lloyd：Factory Blueprints](https://x.com/zachlloydtweets/status/2131433906608197986)
[poteto-factory 示例](https://github.com/warpdotdev/warp-factory-examples/tree/main/examples/poteto-factory)

[![poteto 帖子里的二维码：introducing software factories as code 的配图](/images/twitter-hots/2026-12-12/02-software-factories-qr.jpg)](https://x.com/poteto/status/2131281895103385616)

---

## 3. Devin Bots：可以在你自己的机器上设 outpost

Cognition 发帖：Devin Bots 在云端运行。现在，它们可以控制你拥有的任何机器。你的笔记本、一块 GPU、一个 Modal 容器，甚至你的 Roomba。只要让 Devin Bot 设一个 outpost。

线程里给出文档链接。Devin 文档把 Outposts 写成自托管基础设施：Devin 的 agent 循环（推理和规划）仍在 Devin 云端运行，命令执行、文件编辑和仓库访问发生在你自己的机器上。一个 outpost 是一组等待在你的机器上执行的 Devin 会话队列。机器安装 Devin CLI 后运行 worker，只需要向外的 HTTPS，不需要入站端口、公网 IP 或 VPN。

jeffwang 引用相关讨论说，他们用 Devin Bots 做长时间运行的工作，每个领域一个 Bot。dabit3 说，常驻 agent 可以让每个机器人、汽车和卫星都有自己的工程师，Devin Bots 是这种工程师的早期形态。

**为什么值得看**：云端 agent 的执行位置被放到用户自己的机器上。讨论把它和笔记本、GPU、容器连在一起，文档则说明推理仍在云端，真正落在本机的是命令和文件操作。

**原帖与资料**：[Cognition：Devin Bots 可以控制你拥有的机器](https://x.com/cognition/status/2131434978521055640)
[Cognition：outposts 文档](https://x.com/cognition/status/2131434981197312152)
[Devin Outposts 文档](https://docs.devin.ai/cloud/outposts/overview)
[jeffwang：每个领域一个 Devin Bot](https://x.com/jeffwang/status/2131215151299006546)
[dabit3：常驻 agent 与 Devin Bots](https://x.com/dabit3/status/2131515184418332730)

[![Devin Bots 演示画面：机器列表里有 Roomba、Modal container、Robot arm、MacBook 和 GPU box，旁边是坐在扫地机器人上的玩偶](/images/twitter-hots/2026-12-12/03-devin-bots-outposts.jpg)](https://x.com/cognition/status/2131434978521055640)

---

## 4. Claude Code：sandbox 是安全网，不是安全边界

Lydia Hallie 发帖：他们更新了 Claude Code 的 sandbox 文档，更清楚地说明它是安全网，不是安全边界。它限制 shell 命令可以写到哪里、可以连接哪里，但不覆盖 hooks、MCP servers 或文件工具这类东西。sandbox 本身没有改变。如果需要更强的隔离，就在容器或虚拟机里运行。

配图把 Claude Code 的 shell 命令放进 /sandbox：写入项目、连接允许的站点可以通过；写入主目录、连接被拒绝的站点会被拦住。下方单独标出不受 sandbox 约束的例子：Read、Edit、Write，MCP servers，Hooks，被允许跳过 sandbox 的命令，网页抓取和搜索，以及 computer use。图底部写着 The sandbox isn't a security boundary。

**为什么值得看**：很多人会把 sandbox 理解成隔离保证。这次是文档口径的澄清，产品行为没有变：它管的是 shell 命令的写入和联网，管不到 hooks、MCP 和文件工具。

**原帖与资料**：[Lydia Hallie：Claude Code sandbox 文档更新](https://x.com/lydiahallie/status/2131464844360716666)

[![Claude Code sandbox 示意图：shell 命令经过 sandbox 后访问文件和网络，Read、Edit、Write、MCP servers、Hooks 等标为不受 sandbox 约束，底部写着 The sandbox isn't a security boundary](/images/twitter-hots/2026-12-12/04-claude-code-sandbox.jpg)](https://x.com/lydiahallie/status/2131464844360716666)

---

## 5. Theo：开发者用的每个程序，都在被做成 IDE

Theo 发帖：I dislike that every program devs use is being turned into an IDE。他引用的是 Linear 在 12 月 9 日 Orbit 上发布的新 Linear。

那条 Linear 帖子说，团队构建的地方变成了 Linear：从客户反馈到可工作的代码，再对照它要解决的问题来审查。其中 Workbench 被写成给所有 agent 用的云端 IDE，另外还有 Linear Code、Review Agent、Signals、Autopilot 和 Documents。Theo 没有展开为什么不喜欢，只给出这一句判断。

**为什么值得看**：Linear 把 issue、代码和 agent 放进同一个地方，并把它叫做云端 IDE。Theo 的反应是，开发者日常用的程序正在被改造成 IDE，而他不喜欢这个方向。

**原帖与资料**：[Theo：不喜欢每个程序都被做成 IDE](https://x.com/theo/status/2131348658809721131)
[Linear：在 Orbit 发布的新 Linear](https://x.com/linear/status/2130790323647631450)

[![根据 Theo 帖子整理的卡片：I dislike that every program devs use is being turned into an IDE](/images/twitter-hots/2026-12-12/05-theo-ide.jpg)](https://x.com/theo/status/2131348658809721131)

---

## 6. Gemini 4 Neon：在 Agents on Rails 排到第一

Rails 官方发帖：Gemini 4 Neon 登上 Agents on Rails 榜单，目前排第一，准确率 69.6%，每次运行 4.41 美元，每个任务大约 21 分钟。说明里写，Gemini 4 Neon 跑在 Google 自己的 Antigravity agent 里，Claude Fable 5.2 跑在 Claude Code 里。榜上大多数模型使用他们的最小 agent miniswen；以后他们也会在模型厂商自己推出的 agent 里测试这些模型。

配图标题是 Agents on Rails，写着测试在 2026 年 12 月完成，Gemini 4 Neon 取得他们在 46 个真实 Rails 编码任务上测到的最高准确率。对比图里，GPT-6.2 Astra 为 65.8%，Claude Opus 5.5 为 65.3%，Claude Fable 5.2 为 64.5%。

DHH 引用这条说：运行成本是 Opus 的一半，表现更好。这个 Rails 评测很符合他运行 Neon 的感受。

**为什么值得看**：这是用真实 Rails 任务比较编码 agent 的榜单，而且注明了不同模型跑在哪个 agent 里。DHH 把它和自己使用 Neon 的体验对上了。榜单比较的是 Gemini 4 Neon 与 GPT-6.2 Astra 等，不是当天发布的 GPT-6.3 Astra。

**原帖与资料**：[Rails：Gemini 4 Neon 在 Agents on Rails 排第一](https://x.com/rails/status/2131370352806609022)
[DHH：成本是 Opus 的一半，表现更好](https://x.com/dhh/status/2131413884795760648)

[![Agents on Rails 对比图：Gemini 4 Neon 以 69.6% 排第一，其后是 GPT-6.2 Astra、Claude Opus 5.5 和 Claude Fable 5.2](/images/twitter-hots/2026-12-12/06-agents-on-rails.jpg)](https://x.com/rails/status/2131370352806609022)

---

## 7. pi：Radius 广告之后，团队解释它为什么存在

mitsuhiko 发帖：他知道大家可能不喜欢 pi 里那一次 Radius 广告。他们觉得那一下很可爱、也好笑，但不会做得过分。badlogic 随后发帖，向因为 pi 上那一次 Radius「广告」画面而不满的人道歉，并附上道歉信链接。

mitsuhiko 接着解释为什么有 Radius：它是 Earendil 打算赚钱的那一个地方。不一定靠它今天已有的东西，而是靠对他们所做产品说得通的增值服务。它完全可选，并且会继续保持可选。

**为什么值得看**：开源编码 agent 旁边出现一次自家产品的广告，用户会在意它是不是开始改变使用体验。团队的回应是承认这次展示，并说明 Radius 是收入来源，但保持可选。

**原帖与资料**：[mitsuhiko：pi 里那一次 Radius 广告](https://x.com/mitsuhiko/status/2131325707158786452)
[mitsuhiko：为什么有 Radius](https://x.com/mitsuhiko/status/2131334654477165037)
[badlogic：关于 Radius 广告画面的道歉](https://x.com/badlogicgames/status/2131481944005443700)

[![根据 mitsuhiko 与 badlogic 的帖子整理的卡片：Radius 是 Earendil 打算赚钱的地方，完全可选；pi 里那一次 Radius 广告不会做得过分](/images/twitter-hots/2026-12-12/07-pi-radius.jpg)](https://x.com/mitsuhiko/status/2131334654477165037)

---

## 8. CrommaCode：把仓库画成一座城市

chunxiangai 发帖：CrommaCode 正在开发工程架构可视化功能。一个仓库的「好」和「差」，几乎可以从建筑学中看出来，毕竟，架构也算建筑的一种。他列出四张图：Zed、Telegram-iOS、T3 Code、Orca，并说味道一目了然，老一辈非 VibeCoding 真不一样。

第一张图标着 ZED · ARCHITECTURAL PLAN，把目录画成街区、建筑、高架和管道，并按文件类型着色。画面上有 commits 时间轴，可以导出。

**为什么值得看**：它不看代码文本，而是把仓库结构画成城市平面。作者用 Zed、Telegram-iOS 和较新的 T3 Code、Orca 对照，想说明架构是否清楚，可以从这种图上直接看出来。这是开发中的功能展示。

**原帖与资料**：[chunxiangai：CrommaCode 的工程架构可视化](https://x.com/chunxiangai/status/2131364310412935595)

[![CrommaCode 的 Zed 架构平面图：目录被画成街区和建筑，按文件类型着色，下方是 commits 时间轴](/images/twitter-hots/2026-12-12/08-crommacode-architecture.jpg)](https://x.com/chunxiangai/status/2131364310412935595)

---

## 9. Simbox：在 Linux 上跑 Apple 的模拟器，DHH 谈锁定

DHH 引用 anshpay 的帖子说：Apple's lock-in is being picked at a ferocious rate。

anshpay 的原帖说，他刚刚开源了在 Linux 和 Windows（含 WSL）上以接近原生速度运行的整套 Apple 生态。Simbox 提供未经修改的 ARM64 iOS、iPadOS、watchOS 和 tvOS 27.2 模拟器，不需要 macOS 虚拟机；还有可实时显示 3D 铰链的 iPhone Duo，以及完整的 macOS 26 和 27 KVM。他写的不依赖 Mac 的 SwiftUI 开发循环是：增量重建 1.16 秒，ARM64 XCTest 8.3 秒，9 个 Xcode 27.2 SDK 共 3.1 GiB。

GitHub 仓库 anshpay/simbox 创建于 2026 年 12 月 8 日。anshpay 的开源帖发于 12 月 10 日，DHH 的转发在这条时间线的过去 24 小时内。

**为什么值得看**：iOS 和 macOS 开发长期依赖 Mac。Simbox 把模拟器和 SwiftUI 开发循环放到 Linux 和 Windows 上，DHH 把它读成 Apple 锁定正在被撬开。仓库比这条讨论早几天建立。

**原帖与资料**：[DHH：Apple 的锁定正在被快速撬开](https://x.com/dhh/status/2131204094530330902)
[anshpay：开源 Simbox](https://x.com/anshpay/status/2131126582819582349)
[anshpay/simbox](https://github.com/anshpay/simbox)

[![Simbox 在 Linux 上运行的 iPhone Duo 模拟器：左侧显示 Arch Linux 环境，中间是 iOS 27.2 主屏幕，右侧有铰链控制](/images/twitter-hots/2026-12-12/09-simbox.jpg)](https://x.com/anshpay/status/2131126582819582349)

---

## 10. Grok Build：AMD 的 GPU 诊断工具开发时间

Elon Musk 转发并只写了 Grok Build。被引用的帖子说，AMD 借助 Grok Build，把 GPU 诊断工具的开发从一个月缩短到大约一周。大部分代码在 2 到 3 天内写出；它读取日志并搭建仪表盘来监控 GPU 性能，帮助工程师更快找到问题、减少浪费的 GPU 时间，让工程师把精力放在修复上。

帖子引用了 AMD 员工的话。产品营销经理 Sriranjani 说，他们用 Grok Build 里的 agent 把这些步骤自动化，这些 agent 还能运行其他诊断。首席技术人员 Andy 说，一个人现在能做的事情多了很多。

**为什么值得看**：这是一条企业里使用编码 agent 的案例，给出的是开发周期从大约一个月到大约一周，而不是模型榜单。数字来自被转发的案例帖，不是独立复测。

**原帖与资料**：[Elon Musk：Grok Build](https://x.com/elonmusk/status/2131416110457389448)
[cb_doge：AMD 用 Grok Build 缩短 GPU 诊断工具开发](https://x.com/cb_doge/status/2131414795681509856)

[![Grok Build 与 AMD 的标志并排](/images/twitter-hots/2026-12-12/10-grok-build-amd.jpg)](https://x.com/cb_doge/status/2131414795681509856)
