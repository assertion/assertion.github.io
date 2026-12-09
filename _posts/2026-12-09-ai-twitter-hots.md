---
layout: post
title: "AI Twitter 热点 · 2026-12-09"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, Antigravity, Codex, Claude Code, Bun, Workload Authorization Grant, GitHub Copilot Fusion, T3 Code, Gemini 4 Neon, software factory, gstack, Shipkey, prune-tests
lang: zh
translation_key: ai-twitter-hots-2026-12-09
issue: 86
item_count: 10
headline: "Antigravity 在 T3 Code 里的用量超过 Codex，Claude Code 用 Bun 编译成原生代码，Copilot Fusion 拿下榜首"
highlights:
  - label: "Antigravity 升温"
    text: "Theo 说 Antigravity 桌面端现在比 ChatGPT/Codex app 好用。T3 Code 的数据里，Antigravity 连续第二天在消息占比上超过 Codex（16.5% 对 15.8%），Claude Code 仍以 62.5% 居首。同日 Google 宣布 Nano Banana 3 进入 Antigravity。"
  - label: "Claude Code 原生编译"
    text: "Bun 作者 Jarred Sumner 说 Claude Code 已用 Bun 提前编译成原生代码：内存少 40%、CPU 少 40%、启动快 20%、二进制小 22%。配图给出各平台 p50 的降幅。"
  - label: "Copilot Fusion"
    text: "GitHub 称 Copilot Fusion Max 在 Terminal-Bench-Science 0.1 排第一，解决率 78.1%，比第二名 GPT-6 Astra max 高 10 个百分点，成本低 74%。Copilot Fusion 是运行时的模型路由与编排器，按任务选择单模型、级联或并行评审。"
products: [Antigravity, Codex, Claude Code, Claude Managed Agents, Bun, GitHub Copilot, Copilot Fusion, T3 Code, Gemini 4 Neon, gstack, Capy, Shipkey, prune-tests, OpenAI]
stats:
  - value: "16.5%"
    caption: "T3 Code 中发往 Antigravity 的消息占比，Codex 为 15.8%（argofowl 给出的产品内数据）"
  - value: "40%"
    caption: "Jarred Sumner 称 Claude Code 用 Bun 编译成原生代码后，内存与 CPU 的降幅"
  - value: "78.1%"
    caption: "GitHub 公布的 Copilot Fusion Max 在 Terminal-Bench-Science 0.1 的解决率（厂商陈述）"
stat:
  value: "78.1%"
  caption: "GitHub 公布的 Copilot Fusion Max 在 Terminal-Bench-Science 0.1 的解决率（厂商陈述）"
---

周三的时间线，主角是几家编码 agent 之间的此消彼长。Theo 公开说 Antigravity 桌面端比 ChatGPT/Codex app 好用，T3 Code 里 Antigravity 的消息占比也连续两天超过 Codex；另一张图显示 Gemini 4 Neon 在 T3 Code 的输出 token 占比一路升到接近全部。工程侧，Claude Code 用 Bun 编译成原生代码，Anthropic 推出让 agent 拥有自己身份的开放标准 WAG；GitHub 的 Copilot Fusion 在一个科研工作流基准上排到第一。软件工厂的争论也有了续集：Garry Tan 说他开源了自己的那套。国内这边，图拉鼎发布 Shipkey 1.0，陈成放出用变异测试精简测试集的 /prune-tests。

## 今日推荐

## 1. Antigravity：Theo 说桌面端比 Codex app 好用，T3 Code 里的用量也超过了 Codex

Theo 发帖说「我可能会因为这条惹麻烦」：Antigravity 桌面端现在用起来比 ChatGPT/Codex app 更好。随后 argofowl 给出 T3 Code 内部的数据：前一天发往 Antigravity 的消息占 16.5%，Codex 占 15.8%，这是 Antigravity 连续第二天领先；一个月前 Antigravity 还不到 1%，Codex 有 24%；Claude Code 仍以 62.5% 排第一。Theo 转发并回应：「是的，Antigravity 现在在 T3 Code 里比 Codex 更受欢迎。」

同一天，Google Antigravity 官方宣布 Nano Banana 3 开始在 Antigravity 推出：通过内置的图像生成 subagent 为项目生成素材，支持精确的 hex 色值与字体、透明背景、更清晰的文字渲染，以及多轮编辑中更强的一致性。这是图像模型接入编码环境，用来生成项目素材，不是编码模型本身换代。

**为什么值得看**：一句主观体验，加上一个产品内的用量变化，两件事叠在同一天，说明 Antigravity 正在从边缘选项变成被拿来和 Codex 直接比较的桌面端。要注意口径：16.5% 是 T3 Code 内部的消息占比，不是全行业份额；Claude Code 仍遥遥领先。

**原帖与资料**：[Theo：Antigravity 桌面端比 Codex app 好用](https://x.com/theo/status/2130156396742414382)
[argofowl：Antigravity 在 T3 Code 中超过 Codex](https://x.com/argofowl/status/2130251970028212673)
[Theo：回应 argofowl](https://x.com/theo/status/2130261204883165336)
[Google Antigravity：Nano Banana 3 进入 Antigravity](https://x.com/antigravity/status/2130383646628417612)

[![Google Antigravity 博客卡片：Nano Banana 3 in Google Antigravity](/images/twitter-hots/2026-12-09/01-antigravity.jpg)](https://x.com/antigravity/status/2130383646628417612)

---

## 2. Claude Code：用 Bun 提前编译成原生代码，内存和 CPU 降约四成

Bun 作者 Jarred Sumner 发帖：Claude Code 现在用 Bun 提前编译（AOT）成原生代码，内存少 40%、CPU 少 40%、启动快 20%、二进制小 22%。配图是按版本统计的 p50：内存方面 Linux 降 41%、Windows 降 40%、macOS 降 59%；CPU 方面 Windows 降 40%、Linux 降 44%、macOS 降 43%。图注说明统计对象是各版本最忙那天、运行不到 19 小时的交互会话，并与 2.1.337 对比。

Theo 转发并说，这会让「T3 Code 吃内存」的反馈至少减少一半。

**为什么值得看**：编码 agent 经常长时间挂在终端里，内存和 CPU 占用直接影响同时开多少个会话。这条是运行时层面的改进，不涉及模型能力；数字来自 Bun 作者给出的自家统计。

**原帖与资料**：[Jarred Sumner：Claude Code 用 Bun 编译成原生代码](https://x.com/jarredsumner/status/2130400680649359760)
[Theo：T3 Code 吃内存的反馈会减少](https://x.com/theo/status/2130447846663172157)

[![Claude Code 各版本内存与 CPU p50 曲线，标注用 Bun 提前编译后的降幅](/images/twitter-hots/2026-12-09/02-claude-code-bun.jpg)](https://x.com/jarredsumner/status/2130400680649359760)

---

## 3. Claude：推出 WAG 开放标准，让 agent 用自己的身份访问系统

ClaudeDevs 宣布 Claude Managed Agents 和 Claude Tag 开始以 beta 形式支持 Workload Authorization Grant（WAG）。官方博客解释：过去的授权默认每个请求背后有一个人，agent 代表团队或组织工作时，往往只能共用 API key 或服务账号，结果系统分不清是哪个 agent 在调用，agent 常常拿到超出需要的权限，停掉一个 agent 还得给所有 agent 换 key。WAG 基于 OAuth：平台给每个 agent 签发短期凭证，agent 把它交给目标系统的授权服务器，服务器确认来自可信平台后返回访问令牌。没有共享密钥，权限按 agent 划定，撤销一个也不影响其他部署。

博客写明，WAG 作为 IETF 草案提出，由 Anthropic、Defakto、Okta、OpenAI 和 Ping Identity 的工程师共同起草；Datadog、PostHog 的 MCP server 已支持，Okta 正在做支持。Claude Tag 是公开 beta，Claude Managed Agents 是私有 beta。图拉鼎转发说，Claude 这个做法和 Shipkey 的思路一模一样，他可以马上接入这个标准。

**为什么值得看**：当团队把越来越多的云端 agent 接到内部系统时，「这个 agent 是谁、能碰什么、怎么单独吊销」会变成基础设施问题。WAG 把这件事做成开放标准，而且有 OpenAI 等公司参与起草，值得关注它能否成为通用做法。

**原帖与资料**：[ClaudeDevs：WAG beta](https://x.com/ClaudeDevs/status/2130359349377986909)
[Claude 博客：Workload Authorization Grant](https://claude.com/blog/workload-authorization-grant)
[图拉鼎：和 Shipkey 思路一致](https://x.com/turingou/status/2130393215459303571)

[![WAG 示意图：agent 平台签发 WAG，agent 向授权服务器换取访问令牌，再调用 MCP server 或 API](/images/twitter-hots/2026-12-09/03-claude-wag.jpg)](https://x.com/ClaudeDevs/status/2130359349377986909)

---

## 4. GitHub Copilot Fusion：运行时编排多个模型，在 Terminal-Bench-Science 排第一

GitHub 发帖称 Copilot Fusion Max 在 Terminal-Bench-Science 0.1 排行榜排第一，解决率 78.1%，比第二名 GPT-6 Astra max（Codex）高 10 个百分点，成本低 74%；第三名是 Claude Code 上的 Opus 5.5。GitHub 文档把 Copilot Fusion 描述为运行时的模型路由与编排器：你在模型选择器里选的不是某个具体模型，而是一套会按任务挑选模型和执行方式的系统。它有三种执行方式：单模型完成；级联，由高效模型起草、评审决定接受还是升级到更强模型；评审，多个模型并行批评草稿，原模型再据此修改。文档还写明，到 2026 年 12 月 31 日，付费 Copilot 用户使用 Copilot Fusion 的模型费用打七折。VS Code 官方账号也展示了在 VS Code 里用 Compare Models 对比 Fusion 与其他模型的结果，GitHub 同时预告了 GitHub Copilot Day 直播。

**为什么值得看**：这是把「选哪个模型」这件事交给系统在运行时决定的产品化尝试。榜单成绩和成本对比都是 GitHub 自己公布的，适合当作了解它定位的材料，而不是直接换工具的依据。

**原帖与资料**：[GitHub：Copilot Fusion Max 排名第一](https://x.com/github/status/2130398686069035060)
[VS Code：在 VS Code 中对比 Copilot Fusion](https://x.com/code/status/2130407068670599228)
[GitHub 文档：About GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)

[![Terminal-Bench-Science 0.1 排行榜：Copilot Fusion Max 以 78.1% 排第一](/images/twitter-hots/2026-12-09/04-copilot-fusion.jpg)](https://x.com/github/status/2130398686069035060)

---

## 5. T3 Code：Gemini 4 Neon 的用量占比一路上升，0.1.15 发布并上线 thread groups

Theo 发了一张「Daily Usage Share Takeover（Nov 10 to Dec 6）」的堆叠柱状图，配文「Neon has taken over my T3 Code contributions」。图中 Gemini 4 Neon 在 11 月 18 日出现，之后在 T3 Code 的输出 token 占比持续上升，到 12 月 6 日已接近全部。

产品更新方面，Theo 发布 T3 Code 0.1.15：重做 onboarding，更容易接入 Claude、Codex 和 Antigravity；线程加载更快，向上滚动时按块加载；cmd+enter 发送并跳到下一个线程；Antigravity 在可用时默认使用你的 agy cli；桌面端和服务器的内存、CPU 占用明显下降；可以固定环境；通过 T3 Connect 自动连接你的机器。之后他宣布 thread groups 已在 nightly 上线，需要在 labs 里打开。

**为什么值得看**：T3 Code 是一个能接多家 agent 的客户端，它内部的模型用量变化可以作为用户偏好迁移的一个侧面观察。0.1.15 和 thread groups 则是客户端体验上的迭代。

**原帖与资料**：[Theo：Neon 接管了 T3 Code 的用量](https://x.com/theo/status/2130204400924926424)
[Theo：T3 Code 0.1.15 发布](https://x.com/theo/status/2130140976459219361)
[Theo：thread groups 上线 nightly](https://x.com/theo/status/2130221161799942436)

[![T3 Code 每日用量占比图：Gemini 4 Neon 从 11 月 18 日起持续上升](/images/twitter-hots/2026-12-09/05-t3-code-neon.jpg)](https://x.com/theo/status/2130204400924926424)

---

## 6. Garry Tan：开源自己的 software factory，用 Capy 和 gstack 搭起来

接续前两天关于 software factory 的争论，Garry Tan 引用 poteto 那条「别再说 software factory」的帖子，写道：我运行着自己的 software factory，并且把它完全开源了。他给的试用方式是用 Capy 建一个 captain，让它使用 gstack。按他的说法，Capy 给每个 repo 一个常驻的 Captain，带自己的云 VM 和并行 worker 线程；gstack 给这些 worker 真正的工程习惯：动手前先写 plain-English 计划，跨模型 code review（模型不给自己的作业打分），自动化 QA，以及绿灯即合并。稍后他补充，GStack 现在跑在一个纯 eval 驱动的自动循环里，每一行都要靠效果证明自己该留下还是被删掉，并附上 gstack-evals 仓库。

**为什么值得看**：昨天 poteto 的主张是把「工厂」落到自己代码库里的确定性技术；今天 Garry Tan 给出的是一套可以拿来试的开源实现。两者角度不同：一个讲工程技术清单，一个讲把多个 worker、评审和合并串成流水线。它是作者对自己系统的介绍，效果需要自己验证。

**原帖与资料**：[Garry Tan：开源自己的 software factory](https://x.com/garrytan/status/2130339030223159538)
[Garry Tan：GStack 的 eval 驱动循环](https://x.com/garrytan/status/2130340290791903384)
[GitHub：garrytan/gstack-evals](https://github.com/garrytan/gstack-evals)

[![根据 Garry Tan 帖子整理的卡片：开源自己的 software factory，用 Capy 和 gstack 搭建](/images/twitter-hots/2026-12-09/06-gstack.jpg)](https://x.com/garrytan/status/2130339030223159538)

---

## 7. OpenAI：Codex 协助发现并追踪 .NET Framework 严重漏洞，微软已修补

OpenAI 发帖：微软修补了 Windows 上 .NET Framework 的一个严重漏洞，这个漏洞由 Searchlight Cyber 使用 Codex 和 OpenAI 的 Daybreak 模型发现，OpenAI 协调了响应过程。OpenAI 说，调查广泛使用的软件中的漏洞时，最难的部分之一是判断同一个 bug 在不同产品里能让攻击者做什么；他们一起用 Codex 追踪这个漏洞在 Microsoft Exchange 和 SharePoint 中的影响，在自己的实验室里验证，再把结果报告给微软。OpenAI 认为，随着模型进步，衡量 AI 在网络安全领域进展的一个最清晰指标，是能把「发现漏洞」到「最后一台受影响机器打上补丁」之间的时间缩短多少。

**为什么值得看**：这是编码 agent 被用在漏洞研究与协同披露流程里的一个公开案例。它讲的是响应流程，不涉及具体漏洞细节；效果描述来自 OpenAI 自己的叙述。

**原帖与资料**：[OpenAI：Codex 协助发现 .NET Framework 漏洞](https://x.com/OpenAI/status/2130429982266843333)

[![OpenAI 配图：Scaling a coordinated response to critical vulnerabilities](/images/twitter-hots/2026-12-09/07-openai-codex-vuln.jpg)](https://x.com/OpenAI/status/2130429982266843333)

---

## 8. Shipkey 1.0：云端 agent 的密钥不进沙盒，按需签发短期令牌

图拉鼎（@turingou）宣布今年第 26 款 App Shipkey 1.0 在 App Store 上架。他说全面切换到云环境开发后，工作都在云端的 Claude Projects 和 Codex Cloud 里跑，最麻烦的是密钥：每开一个云环境都要自己配一遍，长期有效的 key 放进自己管不了的沙盒，一次提示注入或一个有问题的依赖就可能漏出去。Shipkey 年初是一个把散落在各个 .env 里的 key 扫出来存进 1Password 的命令行工具，这次重做成统一管理所有云环境启动脚本和密钥的工具。云环境里不放任何 key，真 key 只在你自己 Cloudflare 账户里的网关中；新环境跑同一份启动脚本，开口要权限，拿到的是几小时就过期的令牌，每次授权都用 passkey 签名。项目仍是 MIT 开源，不需要 Shipkey 账号，Claude Code、Codex、Cursor、Gemini CLI 都有插件。

**为什么值得看**：云端 agent 越多，长期密钥散落在各个沙盒里的风险越大。Shipkey 和同一天的 WAG 指向同一个问题：让 agent 拿到短期、可控、可撤销的访问，而不是长期 key。

**原帖与资料**：[图拉鼎：Shipkey 1.0 上架](https://x.com/turingou/status/2130216217697042522)

[![根据图拉鼎帖子整理的卡片：Shipkey 1.0 统一云环境的启动脚本和密钥管理](/images/twitter-hots/2026-12-09/08-shipkey.jpg)](https://x.com/turingou/status/2130216217697042522)

---

## 9. /prune-tests：用变异测试把测试集压到「刚好还能抓到同样的 bug」

陈成（@chenchengpro，Qoder）发布新 skill /prune-tests：把测试集削减到仍能抓到当前所有能抓到的 bug 的最小集合。它让每个测试跑遍每个变异体，保留那些唯一能抓到某个 bug 的测试，删掉其余的；目标是测试数量和运行时间都降到十分之一。他说当天下午在自己的项目上跑了一轮，删掉了 40% 的测试用例。随后他又在 qodercli 的一个 package 上跑了一轮，同样删掉 40% 用例，并解释了以 Stryker 为例的 kill matrix 流程：先改源码生成变异体，再记录每个测试能抓到哪些变异体，然后贪心挑选；因为变异类型有限、还有超时问题，他最后加了一轮 AI review，把误删的用例补回来。

**为什么值得看**：agent 写代码的速度越快，测试跑得越慢就越成为瓶颈。用变异测试判断哪些测试是冗余的，是一个可操作的思路；40% 是作者在自己项目上的结果。

**原帖与资料**：[陈成：New skill /prune-tests](https://x.com/chenchengpro/status/2130241141488693370)
[陈成：在 qodercli 上的实测与 kill matrix 说明](https://x.com/chenchengpro/status/2130266105277247763)

[![根据陈成帖子整理的卡片：/prune-tests 用变异测试精简测试集](/images/twitter-hots/2026-12-09/09-prune-tests.jpg)](https://x.com/chenchengpro/status/2130241141488693370)

---

## 10. Gemini 4 Neon 清理代码：一个项目删掉 38%，另一个百万行项目「删不掉」

tualatrix 让 Gemini 4 Neon 对一个基本 100% 用 GPT 写的项目执行「在不影响功能的情况下，清理一半的代码」。Neon 的结论是：纯 Swift 代码可稳健净削减 40%–48%（约 5.8 万–7.0 万行）。几小时后他更新：共删除了 5 万 6 千行代码，约占总代码的 38%，App 继续正常工作。

但他也给出反例：对「AI 就是老板最喜欢的员工，无条件执行」这一说法，他回应 Gemini 4 Neon 不是这样，它聪明得多。在他百万行代码的 PopAgent 项目上，同样的提示词下，Neon 告诉他删不掉，只能优化约几千行。

**为什么值得看**：同一个模型、同一句提示，在两个项目上给出完全不同的判断，说明「让 AI 删一半代码」的结果更多取决于原代码的质量。这是作者的个人案例，不是模型评测。

**原帖与资料**：[tualatrix：Neon 判断可削减 40%–48%](https://x.com/tualatrix/status/2130112909523202230)
[tualatrix：实际删除 5.6 万行](https://x.com/tualatrix/status/2130238612411490324)
[tualatrix：百万行项目删不掉](https://x.com/tualatrix/status/2130133265893949736)

[![tualatrix 截图：Gemini 4 Neon 分析全面代码清扫与重构的结论](/images/twitter-hots/2026-12-09/10-neon-cleanup.jpg)](https://x.com/tualatrix/status/2130112909523202230)
