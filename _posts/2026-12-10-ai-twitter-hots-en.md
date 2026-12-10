---
layout: post
title: "AI Twitter Hots · 2026-12-10"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Google AI Ultra, Gemini 4, OpenCode, OpenClaw, Pi, Linear, Workbench, Cursor, poteto, MiniMax Code, Claude Code, GPT-6.2, T3 Code, Factory, Devin
lang: en
permalink: /2026/12/10/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-10
issue: 87
item_count: 10
headline: "Google AI Ultra reaches 7 third-party coding agents, Linear launches Workbench, and Cursor's report shows developers running several agents at once"
highlights:
  - label: "Ultra leaves Google's apps"
    text: "Google started a 30-day pilot: a personal AI Ultra subscription can use Gemini 4 inside OpenCode, OpenClaw, Pi, Amp, Hermes Agent, omp, and fx from Vercel. The allowance is separate and does not count against Antigravity, the Gemini app, or AI Studio. Logan Kilpatrick said the third-party allowance is a small bucket, and heavy everyday coding is still best done in Antigravity."
  - label: "Linear Workbench"
    text: "At Orbit, Linear launched Workbench, a cloud IDE for all your agents. It can use Linear Code, or Codex, Cursor, Devin, or a local agent, and it puts live previews and code review in the same interface."
  - label: "Several agents at once"
    text: "Cursor's Fall 2026 Developer Habits Report says developers are moving from single-threaded prompting to directing multiple agents at once. The post says 35% of developers are running 2+ conversations; the chart labels \"2+ at once\" at 34.5%. Cloud agent volume is up 70x+ since November 2025."
products: [Google AI Ultra, Gemini 4, OpenCode, OpenClaw, Pi, Amp, Linear, Workbench, Cursor, MiniMax Code, Claude Code, GPT-6.2, T3 Code, Factory, Devin]
stats:
  - value: "7"
    caption: "Number of third-party coding agents in the first wave of the Google AI Ultra pilot"
  - value: "35%"
    caption: "Share of developers running 2+ conversations at once, as stated in Cursor's report post (the chart shows 34.5%)"
  - value: "57.1%"
    caption: "Fewer raw tokens MiniMax says MiniMax Code used than Claude Code on 230 internal coding tasks"
stat:
  value: "7"
  caption: "Number of third-party coding agents in the first wave of the Google AI Ultra pilot"
---

Thursday's timeline was dominated by Google bringing the AI Ultra subscription into third-party coding agents. Google and Logan Kilpatrick both described a 30-day pilot running through January 9, 2027: a personal Ultra subscription can use Gemini 4 inside OpenCode, OpenClaw, Pi, Amp, Hermes Agent, omp, and fx from Vercel, on a separate allowance that does not count against Antigravity, the Gemini app, or AI Studio. Logan added that this third-party allowance is a small bucket, and that if you want more Neon, Antigravity is still the best deal.

On the product side, Linear launched Workbench at Orbit, a cloud IDE for all your agents. Cursor published its Fall 2026 Developer Habits Report, saying developers are moving from one prompt at a time to directing several agents at once. MiniMax said MiniMax Code used 57.1% fewer raw tokens than Claude Code on 230 internal coding tasks, with benchmark scores within 0.6 points.

On the opinion side, poteto proposed that "the language you choose is a form of agent harness," and said he is building a new language. Theo said the GPT-6.2 models aren't just "bad," they will actively ruin your code. ClaudeDevs pointed to an engineering blog: from June to October, merged changes across Claude Code and the Claude apps grew more than sevenfold, while the revert rate fell by about two thirds. T3 Code can pop threads out into multiple windows, and Theo showed one thread opening sub-threads on different harnesses and different computers. Factory said it is free for individual developers who already have an AI partner plan. Devin's threat scans can now fix findings automatically and open a PR.

## Today's picks

## 1. Google AI Ultra: the subscription can use Gemini 4 inside 7 third-party coding agents

Google posted: "You asked to use Gemini models in third-party coding agents. Now you can." In the new pilot, Google AI Ultra subscribers get a separate monthly allowance in OpenCode, OpenClaw, Hermes Agent by Nous Research, Amp, fx by Vercel, Pi, and omp by stencil_labs.

Logan Kilpatrick was more specific: this is a 30-day pilot so people can try Gemini Neon and so Google can learn; the quota for third-party harnesses is a "small monthly bucket"; "The most Neon for your buck is still Antigravity." Google's blog says the pilot runs through January 9, 2027, and that this allowance does not affect existing usage limits in Antigravity, the Gemini app, or Google AI Studio. The blog lists the models you can pick: Gemini 4 Neon, Gemini 4 Carbon, Gemini 4 Hydrogen, and Gemini 3.5 Flash-Lite. Eligible accounts are individual Ultra subscribers and family plan managers on a personal Google Account (@gmail.com). During the pilot, other members of a Google Family group, AI Pro, Plus, and Workspace are not included. Connecting only grants those apps permission to run inference on the Ultra plan; it does not open Gmail, Drive, or API keys.

Armin Ronacher, the author of Pi, posted that Google AI Ultra now works in Pi. OpenClaw's official account said OpenClaw 12.6+ can use a Google AI Ultra subscription directly, and said it is officially supported by Google DeepMind. Guillermo Rauch of Vercel said he was excited to partner with Google AI to bring the Ultra subscription to fx. Theo quoted Logan's post and wrote only "Huge!"

**Why it matters**: Subscription allowance used to be largely locked inside Google's own products. Connecting it to several third-party coding agents, with a separate allowance, changes which tool you can use Gemini in, not the model itself. Mind the limits: it is a 30-day pilot, the third-party allowance is described as small, and it is mainly for personal Ultra.

**Posts and sources**: [Google: use Gemini in third-party coding agents](https://x.com/Google/status/2130825738446078054)
[Logan Kilpatrick: 30-day pilot, third-party quota is a small bucket](https://x.com/OfficialLoganK/status/2130793015321215148)
[Armin Ronacher: Google AI Ultra in Pi](https://x.com/mitsuhiko/status/2130793996465098873)
[OpenClaw: Google AI Ultra inside OpenClaw](https://x.com/openclaw/status/2130793311766233305)
[Guillermo Rauch: bringing the Ultra subscription to fx](https://x.com/rauchg/status/2130797506183467454)
[Theo: Huge!](https://x.com/theo/status/2130819141535961220)
[Google blog: Use your Google AI Ultra plan in eligible coding agents](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)

[![Google blog image: Google AI Ultra, use Gemini 4 directly in eligible coding agents, listing OpenCode, Hermes Agent, OpenClaw, Amp, Pi, omp, and fx](/images/twitter-hots/2026-12-10/01-google-ai-ultra.jpg)](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)

---

## 2. Linear: launches Workbench at Orbit, a cloud IDE for all your agents

At Orbit, Linear announced "the new Linear": go from customer feedback to working code, then review it against the problem it's meant to solve, all in Linear. The listed pieces include:

- Workbench: a cloud IDE for all your agents
- Linear Code: send fixes to the cloud agent, and test changes in a live preview
- Review Agent: code review that checks PRs against product plans and past decisions
- Signals: see where customers get stuck and what's worth fixing next
- Autopilot: move triage, projects, and PRs forward without manual follow-ups
- Documents: keep plans and decisions with the work they shape

The Workbench product page says you can bring Linear Code, Codex, Cursor, Devin, or an agent you built; local agents can use a subscription you already pay for; sessions live in the cloud, so you can start on desktop, check in from your phone, and finish on the web; agents start with the related issues and projects; you can give feedback mid-run or take over in the terminal; and any session can open a live preview. Jori Lallo of Linear said this is the first cloud agent interface that puts local and cloud agents together, along with reviews, and that running these agents from a phone feels smooth.

**Why it matters**: A project-management tool is moving into the stretch where you hand work to a coding agent, look at a preview, and review the result. The pitch is one interface for many agents, not another single coding model.

**Posts and sources**: [Linear: unveiling the new Linear at Orbit](https://x.com/linear/status/2130790323647631450)
[Linear: Meet the Workbench](https://x.com/linear/status/2130802499007488290)
[Jori Lallo: Workbench launching today](https://x.com/jorilallo/status/2130785249458270620)
[Linear product page: Introducing the Workbench](https://linear.app/workbench)

[![Card based on Linear's post: the new Linear and Workbench announced at Orbit](/images/twitter-hots/2026-12-10/02-linear-workbench.jpg)](https://x.com/linear/status/2130790323647631450)

---

## 3. Cursor: Fall 2026 Developer Habits Report, from single-threaded prompting to directing several agents

Cursor's official account @build published the Fall 2026 Developer Habits Report. The post says developers are shifting from single-threaded prompting to directing multiple agents at once: 35% of developers are running 2+ conversations, and cloud agent volume is up 70x+ since November 2025.

The chart is titled "Share of active agent users reaching peak overlapping conversations." The bars: all active users 100%; 2+ at once 34.5%; 3+ at once 9.5%; 4+ at once 3.4%; 5+ at once 1.6%. The 35% in the post and the 34.5% on the chart describe the same pattern in two phrasings; both are recorded here.

The next post in the thread adds: agent-led requests are nearly twice as likely as human-led requests to pass 30 minutes (2.7% vs. 1.4%), and cloud agents are 3.0x as likely as attended requests to reach 100+ tool calls.

**Why it matters**: This is Cursor describing a change in how people use its product, from its own data. It is not just longer single conversations: one person runs several agents at once, and unattended cloud tasks are more likely to run longer and make more tool calls. These shares come from Cursor's report, not an industry-wide survey.

**Posts and sources**: [Cursor: Fall 2026 Developer Habits Report](https://x.com/build/status/2130758567326261450)
[Cursor: agent-led requests are more likely to pass 30 minutes](https://x.com/build/status/2130758574171398562)

[![Cursor report chart: share of active agent users reaching peak overlapping conversations, 34.5% at 2+ at once](/images/twitter-hots/2026-12-10/03-cursor-habits.jpg)](https://x.com/build/status/2130758567326261450)

---

## 4. poteto: the programming language you choose is a form of agent harness

poteto posted that he is working on a new way to frame how the job of the software engineer is changing, and asked "does this resonate?" He said this is also why he is creating a new programming language: "the language you choose is a form of agent harness."

The attached drawing is a stack. From top to bottom: language designer, library maintainer, framework author, then a dashed box containing product engineer and consumer with taste. A note on the right says software engineers need to move up here to have more leverage and impact; because anyone can build, the bottom two layers are merging.

He later added that some of this thinking was inspired by how he thinks about companies most poised for breakout success in the AI era: platforms like Roblox, which build the framework (Roblox Studio), libraries (SDK), and language (Luau), where users empowered by AI can build games in the same system.

**Why it matters**: The discussion is not only about which coding agent is stronger. It treats the language, framework, and libraries themselves as a harness that constrains and amplifies the agent. This is the author's framing, not a product launch.

**Posts and sources**: [poteto: the language you choose is a form of agent harness](https://x.com/poteto/status/2130810986537885779)
[poteto: inspired by platforms like Roblox](https://x.com/poteto/status/2130814202428194898)

[![poteto's stack diagram: from language designer down to consumer with taste, with a note that engineers need to move up for more leverage](/images/twitter-hots/2026-12-10/04-poteto-language.jpg)](https://x.com/poteto/status/2130810986537885779)

---

## 5. MiniMax Code: says it used 57% fewer raw tokens than Claude Code on internal coding tasks

MiniMax posted "Efficiency Is All You Need," saying MiniMax Code uses 57% fewer raw tokens than Claude Code, within 0.6 benchmark points. The research looks at three dimensions of agent efficiency: token consumption, human attention, and workflow reuse.

The image is more specific: 57.1% fewer raw tokens than Claude Code on 230 internal coding tasks, under 8 harnesses, the same M4 checkpoint, and a single run. The table: MiniMax Code, 20.68M tokens per task and a benchmark score of 57.59%; Claude Code, 48.23M tokens and 58.18%. The chart also marks Pi, Codex, OMP, OpenCode, DeepSeek Harness, and Hermes.

A follow-up in the thread explains how they cut tokens: BM25 search over tool names, descriptions, and parameters; tool schemas loaded on demand; stable prompt prefixes for cache reuse; browser actions batched into one turn; page snapshots trimmed to one line per actionable element.

**Why it matters**: The comparison is not only about model scores. It is about the token cost of putting the same model through different harnesses. The numbers come from MiniMax's own internal tasks and chart, so they are best read as MiniMax's efficiency claim.

**Posts and sources**: [MiniMax: Efficiency Is All You Need](https://x.com/MiniMax_AI/status/2130561610251149464)
[MiniMax: how token usage was cut](https://x.com/MiniMax_AI/status/2130562277208420363)
[Ronny MiniMax: tech report and MiniMax Code links](https://x.com/Ronny_MiniMax/status/2130482999137575116)

[![MiniMax Code efficiency chart: 57.1% fewer raw tokens than Claude Code on 230 internal coding tasks](/images/twitter-hots/2026-12-10/05-minimax-code.jpg)](https://x.com/MiniMax_AI/status/2130561610251149464)

---

## 6. Claude Code: PRs doubled about every 45 days, and the change is which ones still need a human

ClaudeDevs posted: from June to October, merged changes across the Claude Code CLI and the Claude web, desktop, and mobile apps grew more than sevenfold, while the revert rate fell by about two thirds. They wrote up how they decide which PRs still need a human review, and how they test that against a year of real incidents and reverts.

The blog is titled "Our PRs doubled every 45 days. Here's how code review kept up." and is dated December 8, 2026. It says merged changes per week across those repos grew more than 12x in 23 weeks, and that PRs were doubling roughly every 45 days. If a person still has to approve every change, people are the limit. They built Claude Approvals, now in beta: a deterministic system that runs a set of checks on every change and defines who should approve it. When deciding whether a change needs an extra human, a complicated multi-vector decision tree had fine recall but poor precision, flagging too many safe changes. What worked better was simpler: describe the system, where the risks are, and where the cost of fixing is high, then have a classifier judge whether this change needs additional human input. Lower-risk changes whose signals are all green can land with one human in the loop, usually the person who asked Claude to build the change. Other parts of the code still require two humans.

**Why it matters**: Once coding agents multiply pull requests, review is often the bottleneck. This write-up is Anthropic describing how it narrowed "a human must look" to a subset of changes, and used the revert rate to watch whether quality held. The blog is dated December 8; the post on X falls inside this issue's window.

**Posts and sources**: [ClaudeDevs: 7x more merged changes, revert rate down by about two thirds](https://x.com/ClaudeDevs/status/2130803209757458886)
[Claude blog: Our PRs doubled every 45 days](https://claude.dev/blog/our-prs-doubled-every-45-days/)

[![Claude engineering blog cover: Our PRs doubled every 45 days. Here's how code review kept up.](/images/twitter-hots/2026-12-10/06-claude-review.jpg)](https://claude.dev/blog/our-prs-doubled-every-45-days/)

---

## 7. Theo: the GPT-6.2 models aren't just "bad," they will actively ruin your code

Theo posted: "The GPT-6.2 models aren't just \"bad\", they will actively ruin your code. Neon can't keep you safe." The post includes a video and quotes his own post from December 8, Shanghai time. That earlier post said: "Happened again. This time it went from 800 lines to 61,000 lines and ran for 2+ days without me noticing."

The new post does not spell out in text what the model specifically broke. What can be checked directly is this judgment, and the code-bloat case it quotes.

**Why it matters**: This is a strong negative judgment on GPT-6.2's coding results, with Neon brought in as a contrast that "can't keep you safe." It is Theo's personal judgment. The bloat example comes from his post two days earlier, not from a benchmark.

**Posts and sources**: [Theo: GPT-6.2 will actively ruin your code](https://x.com/theo/status/2130614981322477823)
[Theo: from 800 lines to 61,000 lines](https://x.com/theo/status/2130066901783236650)

[![Card based on Theo's post: the GPT-6.2 models aren't just bad, they will actively ruin your code](/images/twitter-hots/2026-12-10/07-theo-gpt.jpg)](https://x.com/theo/status/2130614981322477823)

---

## 8. T3 Code: multi-window lands, and one thread can open sub-threads on different harnesses and computers

Theo said he "caved": T3 Code now supports multiple windows, and you can pop any thread out to keep track of it. You opt in on the latest nightly, under labs.

In another post, he said there is still a lot of refinement to do, but it is surreal to have a thread that can open different threads with different harnesses on different computers and keep it all coherent in one place. The image shows a thread called "Multi-Model Greeting Sub Th…", with three sub-threads under it: "Hi from GPT-6.2 Sol", "Hi from Opus 5.5", and "Hi from Gemini 4 Neon", each on a different machine and model.

This continues the product line covered yesterday: yesterday, thread groups reached the nightly; today brings multi-window, plus a demo of sub-threads across harnesses and computers.

**Why it matters**: T3 Code is turning "manage several agents at once" into a client feature: not just more tabs, but a parent thread coordinating sub-threads on different harnesses and machines. Multi-window is currently in the nightly labs.

**Posts and sources**: [Theo: multi-window is now supported in T3 Code](https://x.com/theo/status/2130564297822806081)
[Theo: one thread opening sub-threads on different harnesses and computers](https://x.com/theo/status/2130555508671361505)

[![T3 Code interface: the thread list and review notes in the open thread](/images/twitter-hots/2026-12-10/08-t3-code.jpg)](https://x.com/theo/status/2130564297822806081)

---

## 9. Factory: free for individual developers who already have an AI partner plan

Factory posted: Factory is free for individual developers with an existing AI partner plan. You can sign in with ChatGPT or Vercel to:

- Hand off long-running work, then review the diff
- Do more with fewer tokens
- Customize workflows with skills, hooks, and integrations

**Why it matters**: This attaches Factory to a ChatGPT or Vercel plan the user already pays for, lowering the bar to buying a separate coding agent. The post does not say which plans count as an "AI partner plan," and it does not give a quota.

**Posts and sources**: [Factory: free for individual developers with an existing AI partner plan](https://x.com/factory/status/2130710180958765405)

[![Card based on Factory's post: Factory is free for individual developers with an existing AI partner plan](/images/twitter-hots/2026-12-10/09-factory.jpg)](https://x.com/factory/status/2130710180958765405)

---

## 10. Devin: threat scans can fix findings automatically and open a PR for severe issues

Devin's official account posted a "What's new in Devin" thread. The first item is auto-remediation for threat scans: threat scans in Devin Security Swarm now fix what they find automatically. Turn on an auto-remediation rule, and every Critical or High finding gets a fix session and a PR, with no one starting it by hand.

The image is the Threats page: a banner about an NSA-related threat, a list of CVEs including Mustache, React Router, and nginx, statuses such as Open and Investigating, and an Auto-triage toggle.

**Why it matters**: Security scanning moves from listing problems to opening a fix PR automatically. It is the first item in a product thread and did not draw a huge response, but it puts an agent on the loop from finding a vulnerability to proposing a fix.

**Posts and sources**: [Devin: auto-remediation for threat scans](https://x.com/devindevelopers/status/2130804315791261710)

[![Devin Threats page: the threat list, severity, and Auto-triage](/images/twitter-hots/2026-12-10/10-devin.jpg)](https://x.com/devindevelopers/status/2130804315791261710)
