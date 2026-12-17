---
layout: post
title: "AI Twitter 热点 · 2026-12-17"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Shopify, PR velocity, incidents, Replit, Cline, acquisition, Cognition, Zellic, V12, Devin Security, Codex, Approve for me, auto-review, Antigravity, TTFT, Grok Build, Windows VM, Linear, bug fix cycle time, Arena API, Qoder, Ultimate
lang: zh
translation_key: ai-twitter-hots-2026-12-17
issue: 94
item_count: 10
headline: "Shopify 晒出 PR 速度上升、严重事故率下降的图表；Replit 收购 Cline；Cognition 收购 Zellic 和 V12"
highlights:
  - label: "Shopify 图表"
    text: "Shopify 的 Jean-Michel Lemieux 晒出一张图：橙色是 Shopify 每周合并的 PR 数，蓝色是每 10k PR 对应的严重事故数。图中 PR 数量大幅上升，严重事故率则降到很低。Theo 引用这张图说「Agents write better code than humans」；josevalim 提醒，把每个 PR 拆成两个，这个比率就会减半。"
  - label: "Replit 收购 Cline"
    text: "Replit 宣布收购开源编程 agent Cline，称这是 Replit 迄今最大的一笔收购。Cline 继续以 Apache 2.0 协议开源，整个团队加入 Replit。Cline 的公告说，从 12 月 16 日起关闭新账号注册。"
  - label: "Cognition 收购 Zellic 和 V12"
    text: "Cognition 宣布收购安全研究公司 Zellic 和它的自主安全系统 V12，称这些能力将用于 Devin Security，包括 Devin Red Teaming。这是 Cognition 两个月内的第二笔安全领域收购。"
products: [Shopify, Replit, Cline, Cognition, Devin, Codex, Antigravity, Grok Build, Linear, Arena, Qoder]
stats:
  - value: "8.5%"
    caption: "Antigravity 上每次模型调用的平均首 token 时间（TTFT）降幅"
  - value: "8h"
    caption: "Linear 所说过去一年 bug 修复周期缩短到的时长"
  - value: "10"
    caption: "本期收录的讨论条数"
stat:
  value: "8.5%"
  caption: "Antigravity 上每次模型调用的平均首 token 时间（TTFT）降幅"
---

周四的时间线，讨论最多的是 Shopify 的一张图。Shopify 的 Jean-Michel Lemieux 晒出了 Shopify 每周合并 PR 数和每 10k PR 严重事故数的变化：PR 数量大幅上升，严重事故率降到很低。Theo 引用这张图说「Agents write better code than humans」，也有人提醒这个比率可能被 PR 拆分影响。

收购是另一条主线。Replit 宣布收购开源编程 agent Cline，称这是 Replit 迄今最大的一笔收购，Cline 继续以 Apache 2.0 开源。Cognition 宣布收购安全研究公司 Zellic 和它的自主安全系统 V12，用于 Devin Security。

产品更新方面，Codex 桌面端把「Approve for me」设为默认审批设置；Antigravity 团队说，通过把请求压缩到接近原来的一半，每次模型调用的平均首 token 时间降低了 8.5%；Grok Build 的 Cloud Agents 开始支持 Windows 虚拟机；Antigravity 还介绍了研究人员用 Gemini 模型在 Antigravity 中运行并行 agent swarm 做科研的案例。Linear 的 karrisaarinen 说，过去一年 Linear 的 bug 修复周期从 5 天缩短到 8 小时。Arena 发布了 Arena API，让开发者在常用的 harness 中使用各家前沿模型。Qoder 宣布 Ultimate 档位限时优惠。

## 今日推荐

## 1. Shopify：PR 速度上升，严重事故率下降

Shopify 的 Jean-Michel Lemieux 发帖：Orange is PR velocity at @ShopifyEng. Blue is incidents per 10k PRs. I've spent 35 years in software dreaming of this graph. 附图标题是「Bad + worst incidents per 10,000 merged PRs, 4-week rolling」，橙色虚线是每周合并的 PR 数（单位：千），蓝色实线是每 10k 合并 PR 对应的严重事故数。图中橙色线从一年前每周两万左右升到最高超过 7 万，蓝色线从最高 3 以上降到 11 月的 0.05 左右。

这条帖子随后被多次转发和引用。tobi 转发了它，rough__sea 引用时只写了一个词：「slop」。Theo 引用它说：Agents write better code than humans.

也有人对指标提出疑问。josevalim 说，Shopify 用事故指标而不是「被回滚的 PR 数」，这很好；但每 10k PR 的事故数仍可能误导人，比如把每个 PR 拆成两个，比率就减半了，而实际什么都没变。他希望在归一化比率之外，也看到事故的绝对数量，因为图中似乎有些时段比率下降、绝对事故数却上升。Theo 回复 josevalim 说，他相信 Shopify 工程团队不会故意误导，而且普遍的情况是 agent 让平均每个 PR 变得更大，而不是更小。另有回复认为，在 PR 数量上升的同时事故率下降，同样说明 Shopify 围绕 agent 建立的审查、测试和发布流程起了作用。

**为什么值得看**：这张图把「AI 让团队写得更多」和「写得更多是否带来更多事故」放在同一张图里，给出了一个大型工程团队的实际数据。讨论也提醒读者，按 PR 归一化的比率会受 PR 拆分方式影响，看这类图时值得同时关注事故的绝对数量。

**原帖与资料**：[jmwind：Shopify 的 PR 速度与每 10k PR 事故数](https://x.com/jmwind/status/2133007274528379291)
[tobi 转发 jmwind 的图](https://x.com/tobi/status/2133026138892935574)
[rough__sea：引用并评论「slop」](https://x.com/rough__sea/status/2133035292596826470)
[josevalim：每 10k PR 事故数可能误导](https://x.com/josevalim/status/2133075314771218900)
[Theo：Agents write better code than humans](https://x.com/theo/status/2133366951640784949)
[Theo 回复 josevalim](https://x.com/theo/status/2133372734604464229)

[![Shopify 图表：橙色虚线为每周合并 PR 数（千），蓝色实线为每 10k 合并 PR 的严重和最严重事故数（4 周滚动），PR 数上升，事故率下降](/images/twitter-hots/2026-12-17/01-shopify-pr-velocity-incidents.jpg)](https://x.com/jmwind/status/2133007274528379291)

---

## 2. Replit 收购开源编程 agent Cline

Replit 总裁兼 AI 负责人 pirroh 发帖：Replit has acquired @cline, our largest acquisition to date. 帖子说，sdrzn 和 Cline 团队做的开源编程 agent 下载量超过 1500 万，日活用户超过 10 万；把 Replit 的 Cloud Agents 与 Cline 的本地部署和本地模型支持结合起来，企业可以自己决定 agent 在哪里运行、由哪些模型驱动。帖子还说，Cline 继续以 Apache 2.0 协议开源，整个团队当天加入 Replit。

Replit 官方账号发帖说，财富 500 强中有 86% 的公司的团队在 Replit 上构建，每天有超过 10 万开发者使用 Cline；两者结合后，企业可以在云端或本地部署 agent，并使用闭源或开放权重模型。Cline 官方账号发帖：Cline is joining Replit! Replit CEO amasad 引用收购帖说，他一直很欣赏 Cline 团队做的东西，Cline 是最早向世界展示编程 agent 能做什么的团队之一，而且全程开源；Replit 一直在把软件开发带给企业里的每个人，有了 Cline，专业开发者也能进入同一个工作空间。

Cline 的公告页说明了现有用户会受到的影响：从 2026 年 12 月 16 日起关闭新账号注册；Cline provider 和 ClinePass 用户的订阅下个月不再自动续费，现有额度和订阅在接下来 30 天内（到 2027 年 1 月 15 日）仍可使用，ClinePass 用户会获得一个月免费的 Replit Pro。The Information 报道，Replit 收购 Cline 的价格接近 Cline 上一轮 1.1 亿美元的估值。

**为什么值得看**：Cline 是开源编程 agent 里用户量很大的一个，这次收购让它的团队并入 Replit，同时保留开源协议。对企业来说，帖子强调的是部署位置和模型选择的控制权；对 Cline 的托管服务用户来说，公告里的注册关闭和额度使用期限是需要留意的变化。

**原帖与资料**：[pirroh：Replit 收购 Cline](https://x.com/pirroh/status/2133232238393503949)
[Replit：迄今最大的一笔收购](https://x.com/Replit/status/2133233042080883161)
[Cline：Cline is joining Replit](https://x.com/cline/status/2133233184523551197)
[amasad：欢迎 Cline 团队加入 Replit](https://x.com/amasad/status/2133238550019653859)
[The Information：收购价格接近 1.1 亿美元估值](https://x.com/theinformation/status/2133230833615937997)

[![Replit 收购 Cline 的配图：Replit 和 Cline 团队成员在办公室合影，下方有 Replit | CLINE 标志](/images/twitter-hots/2026-12-17/02-replit-acquires-cline.jpg)](https://x.com/Replit/status/2133233042080883161)

---

## 3. Cognition 收购安全研究公司 Zellic 和自主安全系统 V12

Cognition 发帖：Cognition is acquiring Zellic and V12. We're bringing together the world's best competitive hackers to secure every company's software. 附带的视频回顾了 Zellic 团队从 CTF 比赛起家的经历。

Cognition 的博客说，未来 6 到 12 个月，每家公司面临的最紧迫威胁是网络安全，他们在为「成群的恶意 agent 不断攻击每一个端点和系统」的世界做准备。博客介绍，Zellic 是由顶尖竞赛黑客组成的安全研究公司，过去五年主要在加密货币领域工作；V12 源自 Zellic 参与的 DARPA AI Cyber Challenge 研究，现在是较强的自主漏洞研究 agent 之一。博客列举了 Zellic 和 V12 的一些成果，例如在 Telegram 推出消息内应用不到 24 小时就发现远程代码执行漏洞，以及一个 AI agent 自主发现的严重漏洞拿到了 250 万美元的赏金。博客说，这些能力将用于 Devin Security，包括 Devin Red Teaming。

Cognition 联合创始人 walden_yan 引用发布帖说，Zellic 团队基本上就是安全领域的 Cognition 团队，这次合作非常合理。据 The Block 等报道，Cognition 没有披露交易条款；多家媒体称这是 Cognition 两个月内的第二笔安全领域收购。

**为什么值得看**：做 Devin 的 Cognition 连续收购安全公司，把重心扩展到用 agent 做防御。博客把原因说得很直接：随着 agent 能自主发现和利用漏洞，防守方也需要同样的能力。

**原帖与资料**：[Cognition：收购 Zellic 和 V12](https://x.com/cognition/status/2133261022601544130)
[Cognition：博客链接](https://x.com/cognition/status/2133261024610701383)
[walden_yan：Zellic 团队就像安全领域的 Cognition 团队](https://x.com/walden_yan/status/2133261884975620393)
[jeffwang：宣布 Cognition 收购 Zellic 和 V12](https://x.com/jeffwang/status/2133265857598091355)

[![Cognition 收购视频画面：几位戴奖牌的选手合影，字幕为「They started a CTF team.」](/images/twitter-hots/2026-12-17/03-cognition-zellic-v12.jpg)](https://x.com/cognition/status/2133261022601544130)

---

## 4. Codex：「Approve for me」成为桌面端默认审批设置

OpenAI Developers 发帖：Starting today, "Approve for me" is the default approval setting in the Codex desktop app. 帖子说，如果用户本人或 ChatGPT Business、Enterprise 管理员已经选择过审批设置，设置不会改变；使用 ChatGPT 登录时，auto-review 不计入用量限制。

Codex 团队的 embirico 引用这条帖子说：small but big codex news: auto-review is now the default approval setting. you don't have to think about it! 他也提到这部分不收费。他附上的 OpenAI 文章介绍，auto-review 用一个单独的 agent 来批准或拒绝越过沙箱边界的操作，介于需要频繁人工批准的默认模式和取消监督的 Full Access 模式之间。

**为什么值得看**：审批设置决定了 Codex 在执行命令前多久打断用户一次。「Approve for me」成为默认后，没有手动改过设置的用户会由另一个 agent 来审查越界操作，这改变了 Codex 桌面端的默认使用体验。

**原帖与资料**：[OpenAI Developers：「Approve for me」成为默认审批设置](https://x.com/OpenAIDevs/status/2133268232807358505)
[embirico：auto-review 成为默认审批设置](https://x.com/embirico/status/2133269926370849019)

[![根据 OpenAI Developers 帖子整理的卡片：「Approve for me」成为 Codex 桌面端默认审批设置，已选择过审批设置的用户不受影响，auto-review 不计入用量限制](/images/twitter-hots/2026-12-17/04-codex-approve-for-me-default.jpg)](https://x.com/OpenAIDevs/status/2133268232807358505)

---

## 5. Antigravity：平均首 token 时间降低 8.5%

_mohansolo 发帖：We've cut down mean time to first token (TTFT) for every model call on Antigravity by 8.5% by compressing requests by close to 2x. Should be an even bigger win depending on internet connection. 他补充说，团队会持续改进应用的性能。

这是 Antigravity 近期又一次性能相关的更新。前一天，Antigravity 刚宣布支持 Google Workspace 账号，并修复了后台磁盘写入过多的问题。

**为什么值得看**：首 token 时间决定了用户发出请求后多久能看到模型开始回复。这次改进的做法是压缩请求，对网络条件较差的用户可能更明显。

**原帖与资料**：[_mohansolo：Antigravity 平均首 token 时间降低 8.5%](https://x.com/_mohansolo/status/2133040332355125715)

[![根据 _mohansolo 帖子整理的卡片：通过把请求压缩到接近原来的一半，Antigravity 上每次模型调用的平均首 token 时间降低 8.5%](/images/twitter-hots/2026-12-17/05-antigravity-ttft.jpg)](https://x.com/_mohansolo/status/2133040332355125715)

---

## 6. Grok Build：Cloud Agents 支持 Windows 虚拟机

Grok Build 官方账号发帖：Grok Build now supports Windows VMs: run Cloud Agents to compile, test, and verify .NET Framework and desktop apps. 帖子说，同时还发布了一些企业功能，让 Cloud Agents 能在更多环境中工作，并在整个组织内安全地扩展。

后续帖子列出了面向安全和管理员团队的新控制项：HTTP secrets，让凭据对 agent 保持隐藏；自定义 RBAC 角色，设置细粒度权限；声明式环境，用代码定义环境配置。另一条帖子提到 Project API、团队基础配置和增量构建等管理功能。演示视频里，Cloud Agent 在一个 .NET Framework 的 ClaimDesk 应用中加入审查和审批流程，并在 Windows 桌面上运行和检查这个应用。ericzakariasson 和 milichab 转发或引用了这次更新。

**为什么值得看**：很多企业的 .NET Framework 和桌面应用只能在 Windows 上编译和运行。Cloud Agents 支持 Windows 虚拟机后，这类项目也可以交给云端 agent 编译、测试和验证。

**原帖与资料**：[Grok Build：Cloud Agents 支持 Windows 虚拟机](https://x.com/build/status/2133265886790451230)
[Grok Build：面向安全和管理员团队的新控制项](https://x.com/build/status/2133265888111702139)
[Grok Build：规模化管理 Cloud Agents 的新方式](https://x.com/build/status/2133265889986486682)
[ericzakariasson：Windows 现在已在 cloud agents 中支持](https://x.com/ericzakariasson/status/2133266359207502019)
[milichab：Windows 产品、集成和测试变得更容易](https://x.com/milichab/status/2133277994752016688)

[![Grok Build 演示视频画面：Windows 桌面上运行的 .NET Framework 应用 ClaimDesk，显示理赔列表和风险评分](/images/twitter-hots/2026-12-17/06-grok-build-windows-vms.jpg)](https://x.com/build/status/2133265886790451230)

---

## 7. Antigravity：研究人员用 Gemini 运行并行 agent swarm 做科研

Antigravity 发帖：Researchers are using Gemini models in Antigravity to run parallel agent swarms across physics, biology, and scientific computing. 帖子列出几个例子：多智能体 swarm 为未修改的 AlphaFold 3 构建定制的进化比对，在有挑战性的蛋白质目标上提高了准确度分数；agent 加快了被引用最多的 10 个开源模拟引擎中的 9 个（63 个合并的 PR，最多快 54%）；研究人员与 Antigravity 中的 Gemini 合作设计并在湿实验中测试了 800 多种酶，还帮助形式化验证了一个被动 3D 量子存储的证明。

**为什么值得看**：这些案例展示了编程 agent 在科研中的用法：不是写业务代码，而是优化模拟软件、改进蛋白质结构预测的输入，或辅助形式化证明。帖子给出了合并 PR 数和加速比例等具体数字。

**原帖与资料**：[Antigravity：研究人员用 Gemini 运行并行 agent swarm](https://x.com/antigravity/status/2133353958206845109)

[![根据 Antigravity 帖子整理的卡片：研究人员用 Antigravity 中的 Gemini 模型运行并行 agent swarm，包括 AlphaFold 3 比对和加速开源模拟引擎](/images/twitter-hots/2026-12-17/07-antigravity-research-swarms.jpg)](https://x.com/antigravity/status/2133353958206845109)

---

## 8. Linear：bug 修复周期从 5 天缩短到 8 小时

Linear CEO karrisaarinen 发帖：The past year, @linear bug fix cycle time has gone from 5 days to 8 hours. 97% improvement. 他描述了流程：客户报告 bug，进入 Linear Triage，再由 Autofix Automation 交给 Linear Code 调查并写出修复，Linear Review agent 审查并处理 PR，最后由人验证并合并。他说，现在从客户问题到修复只需要几个小时。

附图是一张按季度统计的完成时间柱状图，从 2025 年第一季度的 12 天，到 2026 年第四季度的 8 小时。

**为什么值得看**：这条帖子把一个团队内部的 bug 修复流程拆成了分类、自动修复、agent 审查和人工合并几个环节，并给出了一年前后的对比数字。对想把 agent 接入缺陷处理流程的团队，这是一个可以对照的例子。

**原帖与资料**：[karrisaarinen：Linear bug 修复周期从 5 天到 8 小时](https://x.com/karrisaarinen/status/2133235521438761323)

[![Linear 完成时间柱状图：从 2025 年第一季度的 12 天逐季下降到 2026 年第四季度的 8 小时](/images/twitter-hots/2026-12-17/08-linear-bug-fix-cycle-time.jpg)](https://x.com/karrisaarinen/status/2133235521438761323)

---

## 9. Arena 发布 Arena API：在常用 harness 中使用各家前沿模型

Arena 发帖：Introducing the Arena API: one place to use any frontier model in your favorite harness, including Claude Opus 5.5, GPT-6.3 Astra, Gemini 4 Neon, Muse Ember, DeepSeek, and more with no markup. 帖子说，Arena 从一开始就是一个多模型平台，用来在真实任务上运行和评估各个前沿模型；这套基础设施现在服务数百万用户，处理数万亿 token，支撑他们的产品和内部每天使用的 coding agent。通过 Arena API，开发者可以用最新的前沿模型驱动自己的 agent，在模型之间切换，并在一个地方追踪各模型的用量和花费。

**为什么值得看**：使用多个 coding agent 的团队常常要分别管理各家模型的账号和账单。Arena API 提供了一个统一入口，让开发者在自己常用的 harness 里切换不同厂商的模型。

**原帖与资料**：[Arena：发布 Arena API](https://x.com/arena/status/2133271793297404005)

[![Arena API 宣传图：Arena 标志旁写着 API，下方是「Any model in any harness」](/images/twitter-hots/2026-12-17/09-arena-api.jpg)](https://x.com/arena/status/2133271793297404005)

---

## 10. Qoder：Ultimate 档位限时优惠

Qoder 官方账号发帖：Ultimate tier: Limited-time free and 60% off. 帖子说，从 12 月 16 日到 12 月 21 日 23:59（UTC+8），Qoder Global 提供以下优惠：付费个人订阅用户（Pro、Pro+ 和 Ultra，不含 Lite）限时免费使用 Ultimate 档位；所有个人用户在活动期间继续享受优惠（帖子标注为 60% discount、0.8×）。

**为什么值得看**：这是 Qoder 面向个人用户的限时活动，付费个人订阅用户可以在活动期间免费试用 Ultimate 档位。活动到 12 月 21 日结束。

**原帖与资料**：[Qoder：Ultimate 档位限时优惠](https://x.com/qoder_ai_ide/status/2133145967067300331)

[![Qoder 活动海报：Go Ultimate，Limited-Time Free & 60% Off，Ultimate 档位标注 FREE](/images/twitter-hots/2026-12-17/10-qoder-ultimate-promo.jpg)](https://x.com/qoder_ai_ide/status/2133145967067300331)
