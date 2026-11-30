---
layout: post
title: "AI Twitter 热点 · 2026-11-30"
categories: AI
description: "X 上 AI 编程工具、模型与工程实践的讨论摘要"
keywords: AI coding, OpenCode, Claude Opus 5.5, Gemini 4 Neon, Antigravity, Grok Bot, Perplexity, Claude Code, Anthropic
lang: zh
translation_key: ai-twitter-hots-2026-11-30
issue: 77
item_count: 10
headline: "OpenCode 桌面端上线 Automations，DHH 质疑 Opus 5.5 被削弱，杭州 Grok Bot Meetup 报名 1500 人"
highlights:
  - label: "OpenCode"
    text: "官方 changelog 写明 v2.4.3 把 Automations 视图做到了 Desktop 的侧边栏、标题栏和 Home，可查看、暂停或删除定时和事件驱动的自动化；官方还发了一支演示短片。"
  - label: "Opus 5.5"
    text: "DHH 公开怀疑 Opus 5.5 被削弱，说它开始犯以前没见过的低级错误，例如对着已经作废的分支开 PR。Addy Osmani 回应称 5.5 仍然强劲，并请他在出问题的会话里运行 /feedback。"
  - label: "Grok Bot"
    text: "马斯克写到，要把最难的工作交给 Grok Bot，就像雇了一位出色的员工。同一天，杭州 Meetup 主办方报出 Luma 报名 1500 人、场地 900 座并改到室外，马斯克给主办方回了一个 Cool。"
products: [OpenCode, Claude Opus 5.5, Anthropic, Gemini 4 Neon, Antigravity, Google, Grok Bot, Perplexity, Claude Code]
stats:
  - value: "1500 人"
    caption: "杭州 Grok Bot Meetup 主办方在活动当天公布的 Luma 报名人数；场地原有 900 个座位，后来改到室外"
  - value: "20%"
    caption: "Brian Roemmele 援引 Forter Intelligence 的说法，Grok Bot 在其商户网络 Cyber Week 代下单中所占的比例"
  - value: "98%"
    caption: "Lenny 节目介绍里说，Simon Willison 过去六个月里由 AI 写成的代码比例"
stat:
  value: "1500 人"
  caption: "杭州 Grok Bot Meetup 主办方在活动当天公布的 Luma 报名人数；场地原有 900 个座位，后来改到室外"
---

周一的时间线上，能直接上手的产品界面，和「这个模型是不是变差了」的争论叠在一起。OpenCode 把 Automations 做成了 Desktop 里可管理的视图，官方还配了一支把日程、CI 和消息交给自动化的短片。DHH 则公开怀疑 Opus 5.5 被削弱，说它开始犯以前没见过的低级错误。同一天，杭州一场 Grok Bot Meetup 的主办方报出 Luma 报名 1500 人，马斯克给主办方回了一个 Cool。

## 今日推荐

- **OpenCode**：v2.4.3 把 Automations 视图做到 Desktop 侧边栏和 Home，可查看、暂停或删除定时和事件驱动的自动化。

- **Opus 5.5**：DHH 质疑模型被 nerf；Addy Osmani 说 5.5 仍然强劲，并请他用 /feedback 提交线索。

- **Grok Bot**：马斯克让人把最难的工作交给它；杭州 Meetup 报名 1500、场地 900 座并改到室外。

## 1. OpenCode：Desktop 里的 Automations 视图

OpenCode 官方账号发了一支标题只有一行的视频：A U T O M A T I O N。画面里是 Desktop 的 Automations 面板：可以按 cron、Slack 消息、日历邀请、定时或 iMessage 触发任务，也能看到上一次运行的结果，并暂停、恢复或删除。短片里的例子包括工作日站会前提醒、每隔两小时检查失败的 CI 并合并已变绿的 PR、把「其实可以写成邮件」的会议直接拒绝，以及给家人自动回复。这是一支夸张的喜剧演示，后面的剧情不能当成真实使用数据。

和视频同一天，OpenCode 的 changelog 写明：v2.4.3 把 Automations 视图做到了所有 Desktop 构建的侧边栏、标题栏和 Home，用来查看各服务器上的定时或事件驱动自动化、它们会唤醒哪个 session，并直接暂停、恢复或删除。自动化能力本身——按一次、间隔、cron，或在已连接的 MCP 服务器推送事件时，运行一段 prompt、脚本或固定的 shell 命令——是此前 v2.4.0 已经加入的；今天铺开的，是桌面端的管理界面。不需要这项功能时，可以在配置里把 `automations` 设为 false。

**为什么值得看**：这不是又一份发版清单，而是官方选择用一支完整短片，把「agent 在你不盯着的时候继续干活」当成产品主叙事。对已经在用 OpenCode 的人，今天能确认的是：这些自动化终于可以在 Desktop 里集中看见和关掉。

**原帖与资料**：[OpenCode：AUTOMATION](https://x.com/opencode/status/2127112496519528559) · [Changelog：Automations in Desktop（v2.4.3）](https://opencode.ai/changelog)

[![OpenCode Desktop 的 Automations 面板：按 cron、Slack、日历和定时触发多项自动化](/images/twitter-hots/2026-11-30/01-opencode-automations.jpg)](https://x.com/opencode/status/2127112496519528559)

---

## 2. DHH 问：Opus 5.5 是不是被削弱了？

DHH 写道，他没想到自己会问出这句话：他们真的把 Opus 5.5 nerf 了吗？他说模型突然开始犯以前从没见过的低级错误，并开玩笑是不是「被 Neon 的竞争压力压垮了」。在后续回复里，他把一个具体例子说得更清楚：对着已经作废的分支开 PR。长期把 Opus 5.5 当主力之后，这种基础失误让他觉得不对劲。

Addy Osmani 回复说，5.5 仍然强劲，并请 DHH 在察觉到被削弱的那次会话里运行 /feedback，再把 feedback id 私信给他，他愿意去看。DHH 答应下次会这样做，同时说希望这只是「风吹草动」。到目前为止，这仍是使用者感受加上一条愿意接反馈的回应，并没有官方说明模型被改过。

**为什么值得看**：当一个已经把某代模型用得很熟的人突然说「它开始犯以前不会犯的错」，讨论的重心就从发版表转到了日常手感。Addy 给出的路径很具体——用 /feedback 留下可追查的会话——比空泛地争论「有没有被偷偷砍」更有用。

**原帖与资料**：[DHH：Opus 5.5 是不是被 nerf 了](https://x.com/dhh/status/2127133986421981644) · [Addy Osmani：请跑 /feedback](https://x.com/addyosmani/status/2127147950984077341) · [DHH：例如对着作废分支开 PR](https://x.com/dhh/status/2127149229596405914)

[![DHH 发问：他们真的把 Opus 5.5 削弱了吗](/images/twitter-hots/2026-11-30/02-dhh-opus-nerf.jpg)](https://x.com/dhh/status/2127133986421981644)

---

## 3. Neon 仍然很难被当成「主力订阅」：封号风险和生态缺口

一条传得很广的 Google 账号被封，最初被不少人猜成和 Antigravity 或 Gemini 有关。Google 的 Varun Mohan（@_mohansolo）随后澄清：这次封号和账号长期不用、以及隔了很久才激活试用有关，并不是因为使用了 Antigravity。Theo 也跟进说，账号已经解封，封禁原因不是 Antigravity 或 Gemini；但他同时认为，这种突然失去账号的体验仍然很糟，需要更持久的修复。

同一时间窗口里，injaneity 写了一条更完整的使用建议：他很喜欢 Gemini 4 Neon，但并不能真心把它推荐给大多数人当主力订阅。理由有三条。第一，如果你做的事情稍微「敏感」一点——比如安全和科研——往往需要用小号，而一旦被封，可能连主邮箱一起丢掉，这就足以让人却步。第二，小号拿不到 Gmail、Drive、Calendar 这类集成，而这些集成在 OpenAI 和 Anthropic 那边是有的。第三，Neon 目前主要只能在 Antigravity 里用（以及包装它的 t3code），不太适合当作私人 agent 的底座。他写到：自己支持 Logan Kilpatrick 团队，但 Neon 现在的处境是「模型很强，却被它周围的生态拖住了」。

**为什么值得看**：官方已经把那次病毒式封号从「用了 Antigravity 被封」里摘了出去，但 injaneity 指出的是另一件事：就算这一次不是工具本身导致的，账号风险、集成缺失和入口过窄，仍然会决定人们敢不敢把 Neon 设成默认。

**原帖与资料**：[Varun Mohan：封号与 Antigravity 无关](https://x.com/_mohansolo/status/2127065492393431175) · [Theo：已解封，但仍需更持久的修复](https://x.com/theo/status/2127166757223928261) · [injaneity：不能把 Neon 当成大多数人的主力订阅](https://x.com/injaneity/status/2126874875348570352)

[![injaneity：喜欢 Neon，但不能把它推荐给大多数人当主力订阅](/images/twitter-hots/2026-11-30/03-neon-ecosystem.jpg)](https://x.com/injaneity/status/2126874875348570352)

---

## 4. Antigravity：在插件市场里用 /gmail 处理收件箱

Google Antigravity 官方宣布，现在可以直接在产品里处理收件箱。输入 /gmail，就能整理未读邮件、起草回复，以及打标签或归档。官方特别写明：真正发出回复，需要明确批准。入口在插件市场。

这是一项可以直接去试用的能力。它把「让 agent 碰邮箱」的权限切在发送这一步，而不是只允许它准备草稿、却完全不提供发送路径。能处理得多快、审批会不会打断节奏，还要看实际使用，官方帖里没有给出这些数字。

**为什么值得看**：邮箱是很多 agent 工作流里最容易卡住的一步。官方把发送做成需要明确批准的动作，等于承认这件事既要能做完，又不能默认代发。

**原帖与资料**：[Antigravity：用 /gmail 处理收件箱](https://x.com/antigravity/status/2127085180875685897)

[![Antigravity 官方演示：在产品里用 /gmail 整理邮件并在发送前确认](/images/twitter-hots/2026-11-30/04-antigravity-gmail.jpg)](https://x.com/antigravity/status/2127085180875685897)

---

## 5. Grok Bot：把最难的工作交给它，杭州 Meetup 报名 1500 人

马斯克写道：把你最难的工作交给 Grok Bot，就像雇了一位出色的员工。同一天，他还引用了 Brian Roemmele 的一条数据帖，只回了一个词：Cool。Brian 称，Forter Intelligence 在其商户网络里追踪 Cyber Week（11 月 26 日至 29 日）由 AI agent 直接下的订单：Grok Bot 占 20%，平均客单价 281 美元；ChatGPT 占 18%，平均客单价 241 美元。这是 Forter 网络上的第三方口径，不是 xAI 官方统计，也尚未看到 Forter 自己的完整公开说明，数字宜当作一家支付风控公司被转述的快报，而不是已经核对过的行业排名。

中文时间线上更吵的，是杭州的线下活动。SpaceXSI 社区 Build 大使铁柱（@cgnot996）和韭二（@li9292）筹办的杭州 Grok Bot Meetup 在 11 月 29 日举行。铁柱当天上午写到：Luma 报名 1500 人，场内 900 个座位，先到先得；因为报名太踊跃，连夜说服场地改成室外。他当时的说法是「不敢说全球最大，全国最大的 Grok Bot Meetup 应该就是这场了」。活动结束后，他又写：这是目前全球实到人数最多的一场，但没有在那条总结里给出最终到场人数。当天稍晚，马斯克直接回复两位主办方：Cool。铁柱随后把这条回复截图发了出来。他在回复里还提到，深圳 12 月 12 日还有一场。

**为什么值得看**：一边是产品主张——把难事交给 agent，一边是一个订阅门槛并不低、在国内使用也并不顺畅的工具，在杭州办出了报名 1500 人的线下场，并且被马斯克本人回了一句。主办方给出的是报名和座位数；「全球实到最多」是事后自我表述，目前没有公开的最终点人数。

**原帖与资料**：[马斯克：把最难的工作交给 Grok Bot](https://x.com/elonmusk/status/2126964230603612423) · [马斯克转述 Forter 口径：Cool](https://x.com/elonmusk/status/2126963783973077475) · [Brian Roemmele：Cyber Week 代下单占比](https://x.com/BrianRoemmele/status/2126876837020368972) · [铁柱：报名 1500，座位 900，改到室外](https://x.com/cgnot996/status/2126865631245140303) · [铁柱：活动结束后的总结](https://x.com/cgnot996/status/2127073387038319101) · [马斯克回复主办方：Cool](https://x.com/elonmusk/status/2127155634386911438) · [铁柱：马斯克回复了](https://x.com/cgnot996/status/2127173259900989510)

[![杭州 Grok Bot Meetup 主办方公布：Luma 报名 1500 人，场地改为室外](/images/twitter-hots/2026-11-30/05-hangzhou-meetup.jpg)](https://x.com/cgnot996/status/2126865631245140303)

---

## 6. Dax 问：Agent 写出来的大量代码，还要不要做形式化验证？

OpenCode 的 Dax（@thdxr）写到，他们团队正在产出大量主要由 agent 写成的软件，但好像还没认真碰过形式化证明。「这东西真的有用吗，我们应该去看一看吗？」稍后他又补了一句玩笑：自己刚用 TLA+ 正式验证了应用，修了 28 个本来也不会被触发的 bug。

回复里比较接近实践的看法是：形式化方法更适合顺序、竞态、重试、同步和账单这类「次序一旦错了就很贵」的核心路径；对普通 CRUD 和界面，规格本身的成本往往高于它能抓住的问题。也有人提到，属性测试、状态机和模型检查，可能比把整份业务代码翻译进证明语言更划算。

**为什么值得看**：当代码越来越多是模型写出来的，测试策略也会跟着变。Dax 的问题不是「证明好不好看」，而是一个已经在大量使用 agent 的团队，该不该把形式化验证排进工具箱。答案还没有定论，但讨论已经落到具体场景上。

**原帖与资料**：[Dax：形式化证明有用吗](https://x.com/thdxr/status/2127093586923528395) · [Dax：用 TLA+ 修了 28 个不会被触发的 bug](https://x.com/thdxr/status/2127118443015213377)

[![Dax 问：团队大量使用 agent 写代码，形式化证明是否值得投入](/images/twitter-hots/2026-11-30/06-dax-formal-proofs.jpg)](https://x.com/thdxr/status/2127093586923528395)

---

## 7. Perplexity：用 Neon 审计 Claude 写出来的代码

Perplexity 官方账号 AskPerplexity 宣布上线一个名为 Code Quality Auditor 的 Teammate，用 Gemini 4 Neon 去审计由 AI 生成的仓库，查找隐藏的覆盖、缺陷和 token 浪费。Aravind Srinivas 转发时写到：他们做了一个用 Neon 审计 Claude 生成代码的 Teammate，用来抓潜在 bug、隐藏覆盖，以及不对齐的 token 使用。

官方演示里的数字是：在一次运行中，它顺着一份 90 天的 Claude API 花费台账，找到三处配置泄漏，并把预估的年度消耗砍掉 66%，相当于一年省下 97.5 万美元。这是产品方自己展示的一次演示结果，不是独立审计。官方称，所有 Perplexity Computer 用户现在都可以在网页端使用。Aravind 另外给了添加入口。

**为什么值得看**：用一个模型去复查另一个模型写出来的代码和花费，已经从口头建议变成了一个可以添加的 Teammate。至于它在别人的仓库里能不能复现这组节省数字，还需要自行验证。

**原帖与资料**：[AskPerplexity：Code Quality Auditor](https://x.com/AskPerplexity/status/2127163475206218217) · [Aravind：用 Neon 审计 Claude 生成的代码](https://x.com/AravSrinivas/status/2127165008266318202) · [添加这个 Teammate](https://www.perplexity.ai/teammates/t/3fe44481-7d17-438c-bd13-c9f0a0c8f68d?source=thread_share)

[![Perplexity 发布 Code Quality Auditor：用 Gemini 4 Neon 审计 AI 生成的仓库](/images/twitter-hots/2026-11-30/07-perplexity-auditor.jpg)](https://x.com/AskPerplexity/status/2127163475206218217)

---

## 8. Simon Willison：从前回避管理的工程师，发现现在的工作就是这个

Lenny Rachitsky 剪了一段和 Simon Willison 的访谈。他在介绍里写到：Simon 做了 27 年软件工程师，过去六个月里 98% 的代码是 AI 写的，但他从未这么累，也从未觉得脑力被抽得这么空。影片里的那句话是：很多工程师花了一整段职业选择去避开管理岗，「而突然间，这就是现在的工作。」Lenny 用来概括的观点是：有过管理经验的人，反而更适应带着 AI coding agent 干活；一直做独立贡献者的人，更容易找不着北。

这是访谈里的观察，不是一次对照实验。98% 这个比例也来自节目对 Simon 工作方式的介绍，不宜外推成所有人的现状。但它把一个已经在发生的角色变化说得很直白：当模型承担了大部分键入，剩下的工作更像拆任务、盯质量和做判断。

**为什么值得看**：关于「程序员会不会被替代」的空泛争论很多，这段访谈落到了一个更具体的点上：不会写代码的人未必能接管，但习惯带人、做取舍的人，可能先适应这种新的分工。

**原帖与资料**：[Lenny：突然间，这就是现在的工作](https://x.com/lennysan/status/2127179231037956572) · [访谈介绍：过去六个月 98% 的代码由 AI 写成](https://x.com/lennysan/status/2127139254367338638)

[![Lenny 访谈切片：Simon Willison 谈 AI coding agent 如何把工作变成了管理](/images/twitter-hots/2026-11-30/08-simonw-managers.jpg)](https://x.com/lennysan/status/2127179231037956572)

---

## 9. 有人已经半年没有亲手打开过 Gmail

signulll 写了一份自己这一年生活变化的清单，收藏量很高。他写到：大概有六个月没有亲手检查过邮件，也几乎没打开过 Gmail；很少自己去「逛开放网络」，看见感兴趣的链接会丢给 agent，由 agent 根据他的习惯决定何时、如何处理；日常要用的软件，大多是用大实验室提供的工具自己做的；除了还在看的信息流，生活里几乎没有不先经过大模型的事情。他承认自己是个例，但猜测这类做法以后会以某种形式变成多数人的常态。帖子引用了 Casey Newton 对新闻通讯打开率下降、以及 Substack 和 Beehiiv 接触出售传闻的报道，用来解释他为什么觉得通讯这种形态会过时。

这是个人工作方式的自述，不是调查。它之所以值得单独记下，是因为「邮件和浏览都先经过 agent」已经不再只是概念演示，而是有人把它当成了稳定的日常。

**为什么值得看**：当有人可以半年不打开 Gmail，产品和通讯的默认假设都会被改写。这并不能证明所有人都该这么做，但能说明 agent 工作流已经开始替代一部分原来必须由人守着的入口。

**原帖与资料**：[signulll：这一年生活怎么变了](https://x.com/signulll/status/2127145132570902816)

[![signulll：大概六个月没有亲手检查过邮件，也很少自己逛开放网络](/images/twitter-hots/2026-11-30/09-signulll-agent-life.jpg)](https://x.com/signulll/status/2127145132570902816)

---

## 10. Claude Code 手机端还不能把消息排进队列

Will Depue 抱怨，Claude Code 的手机端不能把消息排进队列。在桌面或 CLI 上，很多人已经习惯在模型还没答完时先把下一句指令排上；到了手机端，这个能力缺席就变得非常碍事。这是一条具体的产品缺口，不是对模型质量的整体评价。帖子本身没有附带官方回应，也看不到排期。

**为什么值得看**：移动端一旦承担长任务，能不能排队，决定的是你能不能在等上一条结果的时候把下一步也交代清楚。缺了它，手机就更像一个只能同步盯着的远程窗口，而不是可以连续布置工作的 agent 入口。

**原帖与资料**：[Will Depue：Claude Code 手机端不能排队发消息](https://x.com/willdepue/status/2126924851151819013)

[![Will Depue 抱怨 Claude Code 手机端无法将消息加入队列](/images/twitter-hots/2026-11-30/10-claude-code-mobile.jpg)](https://x.com/willdepue/status/2126924851151819013)
