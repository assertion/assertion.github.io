---
layout: post
title: "AI Twitter Hots · 2026-12-18"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, OpenCode, Rune, Rust, Claude, Quick Write, ZDR, Claude Code, Perplexity, Code Mode, harness, Vercel, AI-native SDLC, Addy Osmani, T3 Code, OpenRouter, Grok Build, Grok Bot, Cognition, Devin, Gemini 4 Neon, Node.js, CVE-2026-143945, DeepSeek, Agensh 1.5, Zed, Delta, Pi
lang: en
permalink: /2026/12/18/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-18
issue: 95
item_count: 11
headline: "OpenCode drops Electron for a native Rust desktop app; Perplexity launches its Coding Agent; Claude ships Quick Write and enterprise ZDR"
highlights:
  - label: "OpenCode native desktop"
    text: "OpenCode announced that its desktop app has dropped Electron and been rewritten from scratch as a fully native app across macOS, Windows, and Linux. Team member Dax noted it is built on Rune, their cross-platform UI library in Rust, for snappier performance and lower memory usage."
  - label: "Perplexity Coding Agent"
    text: "Perplexity CEO Aravind Srinivas announced that Perplexity is now a coding agent, with 80% of internal PRs in the first week of December created with Perplexity. Rewriting the harness in Code Mode helped drive 3.7x merged PR growth over 6 months and a >55% drop in revert rate."
  - label: "Claude Quick Write & ZDR"
    text: "Claude desktop launched Quick Write so users can hold a shortcut and speak instead of typing in almost any app, while the Claude Platform opened public beta for Zero Data Retention (ZDR) with Enterprise Frontier Safeguards for downstream products."
products: [OpenCode, Claude, Perplexity, Vercel, T3 Code, Grok Build, Grok Bot, Cognition, Devin, Node.js, DeepSeek, Microsoft Research, Zed, Pi]
stats:
  - value: "80%"
    caption: "Share of Perplexity's internal PRs created with Perplexity in the first week of December"
  - value: "3.7x"
    caption: "Growth in merged PRs at Perplexity over the past 6 months"
  - value: "11"
    caption: "Discussions curated in this issue"
stat:
  value: "80%"
  caption: "Share of Perplexity's internal PRs created with Perplexity in the first week of December"
---

Friday's timeline centered on two standout themes: native desktop craftsmanship and ground-up agent harness rewrites. OpenCode announced it is leaving Electron behind with a fully native desktop app across macOS, Windows, and Linux powered by Rune, its cross-platform Rust UI library. Perplexity officially launched its Coding Agent, sharing that 80% of internal PRs in the first week of December were generated with Perplexity and detailing how rewriting its harness in Code Mode drove 3.7x merged PR growth over six months.

Platform and model updates arrived at full speed as well. Claude desktop introduced Quick Write for system-wide voice input alongside multilingual voice translation, while the Claude Platform opened public beta for Zero Data Retention (ZDR) with Enterprise Frontier Safeguards. Grok Build launched on Android while Grok Bot added 150+ connectors this month and rolled out developer-focused 1.12.1 upgrades. Cognition published a report on integrating Google's Gemini 4 Neon into Devin's harness for tasks previously routed to Opus 5.5. Vercel echoed yesterday's Shopify PR-velocity-versus-incidents curve, rolled out third-party Audited ZDR, and recommended DeepSeek V4.1 Flash 1214 for subagent delegation.

On the tooling and infrastructure front, T3 Code claimed it overtook OpenRouter in raw token throughput while dramatically speeding up its mobile app; Node.js issued an urgent 26.15.1 security release fixing a critical `JSON.parse()` vulnerability (CVE-2026-143945); Microsoft Research unveiled Agensh 1.5, a decentralized 16-agent harness for long coding tasks; and Zed shipped a Delta plugin for Pi to keep agent conversations and git worktrees in sync across tools and machines.

## Today's Picks

## 1. OpenCode Desktop drops Electron for a fully native Rust rewrite on Rune

OpenCode announced that there is "no more electron": OpenCode Desktop has been rewritten from scratch to be fully native across macOS, Windows, and Linux, making it noticeably snappier with lower memory consumption.

Core team member Dax (@thdxr) added that the app is built on Rune, their cross-platform UI library in Rust, and that most of the rewrite was completed in a month by a 23-year-old engineer from Australia. In related posts, Dax reflected on team strategy and craft: months ago he told the team that instead of being a team making a coding agent, they should aim to be the team best at using them; and responding to people asking for "the skill you used to make this," he pointed to a community showcase as proof that the real differentiator is "vanilla opencode + trying hard."

**Why it matters**: As AI coding clients routinely ship as heavy Electron wrappers, OpenCode's native Rust rewrite raises the bar on baseline responsiveness and memory footprint—while the team's emphasis on becoming power users first highlights how product taste is forged through dogfooding.

**Source links**: [OpenCode: No more Electron—fully native desktop rewrite](https://x.com/opencode/status/2133552919609778442)
[Dax: Built with Rune, a cross-platform UI library in Rust](https://x.com/thdxr/status/2133553786144657677)
[Dax: Aim to be the team best at using coding agents](https://x.com/thdxr/status/2133676718288220468)
[Dax: Vanilla opencode + trying hard](https://x.com/thdxr/status/2133569436355600390)

[![OpenCode announces fully native desktop rewrite powered by Rust UI library Rune](/images/twitter-hots/2026-12-18/01-opencode-native-rune.jpg)](https://x.com/thdxr/status/2133553786144657677)

---

## 2. Claude Desktop launches Quick Write voice input; Claude Platform opens Enterprise ZDR beta (plus Claude Code 2.1.352)

Claude introduced Quick Write in the Claude desktop app, letting users hold a shortcut and speak instead of typing in almost any app on their computer—or ask Claude to draft a reply on the spot. It is rolling out in beta across Free, Pro, Max, and Ultra plans, alongside dictation in 60 languages, voice mode in 50 languages, and live spoken translation in beta on iPhone and Android.

For builders and enterprise vendors, the Claude Platform opened public beta for Zero Data Retention (ZDR) with Enterprise Frontier Safeguards (EFS). Previously limited to a company's internal usage, EFS ZDR can now be extended by companies building coding agents, analytics, legal, or financial products on Claude directly to their eligible customers, including access to frontier models such as Claude Fable 5.2.

Meanwhile, ClaudeCodeLog noted the release of Claude Code 2.1.352 with 112 CLI changes and 6 system prompt updates, including `/code-review --stack` to review an entire branch stack in one run and group findings by branch.

**Why it matters**: System-wide voice input lowers the friction of writing prompts, specs, and replies across desktop workflows, while extending ZDR and safety monitoring to downstream products removes a major compliance barrier for enterprise coding agents built on the Claude Platform.

**Source links**: [Claude: Quick Write voice input in Claude desktop](https://x.com/claudeai/status/2133624240683589660)
[Claude: Dictation in 60 languages and voice mode in 50](https://x.com/claudeai/status/2133624245741580689)
[Claude Platform: ZDR with Enterprise Frontier Safeguards in public beta](https://x.com/claudeai/status/2133640163351777650)
[ClaudeCodeLog: Claude Code 2.1.352 highlights](https://x.com/ClaudeCodeLog/status/2133636394383704317)

[![Claude Desktop introduces Quick Write system-wide voice input](/images/twitter-hots/2026-12-18/02-claude-quick-write.jpg)](https://x.com/claudeai/status/2133624240683589660)

---

## 3. Perplexity launches Coding Agent: 80% of internal PRs now generated with Perplexity, plus Code Mode harness rewrite

Perplexity CEO Aravind Srinivas announced that Perplexity is now a coding agent. Rather than shipping as soon as an internal harness existed, the team waited until its own engineers migrated organically from their existing tools—and by the first week of December, 80% of Perplexity's internal PRs were created with Perplexity.

Srinivas explained the architectural shift: Perplexity Computer originally launched as a cloud agent inside a sandbox, which saw fast general adoption but struggled with serious developers whose credentials, tooling, and tinkering live on local or custom dev machines. The team solved this by orchestrating across machines and rewriting the harness from scratch in Code Mode so every task—engineering or otherwise—runs as code inside a single company-wide harness. Over the past 6 months, merged PRs grew 3.7x (and 2.6x outside engineering), while over the last 3 months incidents fell 11% and the revert rate dropped more than 55%.

CTO Denis Yarats and cofounder Johnny Ho also shared technical details on how the rebuilt model-agnostic harness compares favorably to native harnesses on the exact same models, along with a write-up on using Perplexity for engineering.

**Why it matters**: Perplexity's postmortem on why cloud-sandbox-only agents struggle to win over senior engineers—and its concrete internal metrics after unifying around a cross-machine Code Mode harness—shows how much leverage now sits in harness architecture even when holding the underlying model constant.

**Source links**: [Aravind Srinivas: Perplexity is now a coding agent](https://x.com/AravSrinivas/status/2133618590335094924)
[Aravind Srinivas: Rewriting the harness in Code Mode](https://x.com/AravSrinivas/status/2133620236817457204)
[Aravind Srinivas: Intelligence Architecture blog post](https://x.com/AravSrinivas/status/2133666417740300761)
[Denis Yarats: Rebuilding the Perplexity Computer harness from scratch](https://x.com/denisyarats/status/2133618377419608190)
[Johnny Ho: The job of a software engineer is to automate yourself](https://x.com/randomjohnnyh/status/2133623956234265048)

[![Aravind Srinivas and Denis Yarats detail Perplexity Coding Agent and its Code Mode harness](/images/twitter-hots/2026-12-18/03-perplexity-coding-agent.jpg)](https://x.com/AravSrinivas/status/2133618590335094924)

---

## 4. Vercel and Addy Osmani extend the AI-native SDLC debate: PR velocity up, incidents and reverts down

Following yesterday's viral Shopify chart showing surging PR velocity alongside falling incident rates, Vercel CEO Guillermo Rauch shared that Vercel is seeing almost the exact same curve: more merged PRs than ever, more shipped changelogs than ever, and dramatically fewer incidents. Addressing skepticism that PR counts can be inflated by splitting PRs smaller, Rauch noted that Vercel's PR graph matches the exact shape of its changelog rate—a proxy for customer-facing improvements actually worth announcing.

On the same day, Addy Osmani shared Anthropic's guide "The path to an AI-native SDLC: where and how to start," citing that from June to September merged PRs to the Claude Code codebase more than doubled while the revert share fell by more than 40%. The guide argues that accelerating coding alone just backs up work at code review and release evidence, recommending teams start by agreeing on targets, finding their biggest bottleneck, and fixing it with one team. Warp CEO Zach Lloyd chimed in that when standout engineers ship thousands of PRs via automation, leadership's priority should be engineering a shared team agent "factory" to raise the floor for everyone.

**Why it matters**: With Shopify, Vercel, Claude Code, and Perplexity all reporting similar trends, the engineering conversation is moving past whether AI writes "slop" toward how to measure real delivery (changelogs, revert rates) and upgrade review and release pipelines to match agent-scale throughput.

**Source links**: [Guillermo Rauch: Vercel's PR velocity, changelogs, and incidents](https://x.com/rauchg/status/2133635805621129381)
[Addy Osmani: The path to an AI-native SDLC and Claude Code repo metrics](https://x.com/addyosmani/status/2133626124265816114)
[Zach Lloyd: Building a team agent factory to raise the floor](https://x.com/zachlloydtweets/status/2133581002156953749)

[![Guillermo Rauch shares Vercel PR velocity and incident trend](/images/twitter-hots/2026-12-18/04-vercel-pr-velocity.jpg)](https://x.com/rauchg/status/2133635805621129381)

---

## 5. T3 Code says it overtook OpenRouter in raw token throughput while speeding up mobile

Replying to a clip of Stripe's Patrick and John Collison discussing OpenRouter's explosive growth (and estimating the average user now uses 12 AI models), Theo posted that T3 Code is growing even faster—having overtaken OpenRouter for raw token throughput two weeks ago—while joking that "unlike OpenRouter, we make $0 off these tokens."

Later the same day, Theo added that the T3 Code mobile app now feels "impossibly fast" after the team focused on shaving off every millisecond of latency.

**Why it matters**: Long-context, multi-turn tool calls in coding agents are pushing raw token volume past traditional chat aggregators, underscoring how fast zero-markup token pass-through paired with snappy client UX is reshaping developer distribution.

**Source links**: [Theo: T3 Code overtook OpenRouter for raw token throughput](https://x.com/theo/status/2133558165719630118)
[Theo: Making $0 off these tokens](https://x.com/theo/status/2133559340636446929)
[Theo: T3 Code mobile app latency improvements](https://x.com/theo/status/2133690911708295283)

[![Theo shares T3 Code token throughput comparison](/images/twitter-hots/2026-12-18/05-t3-code-throughput.jpg)](https://x.com/theo/status/2133558165719630118)

---

## 6. Grok Build launches for Android; Grok Bot adds 150+ connectors and 1.12.1 developer updates

Grok Build announced Grok Build for Android, enabling developers to launch always-on Cloud Agents from anywhere or pick up active coding tasks directly from their phone.

Alongside it, Grok Bot announced 150+ new connectors added this month plus one-click connection for an entire Google Workspace or Microsoft 365 account. Eric Zakariasson highlighted the Grok Bot 1.12.1 rollout, which brings live cards for pull request links in chat, a wrap-lines toggle for code blocks, cross-sections with comment pins in the 3D viewer, and customizable fullscreen exit shortcuts.

**Why it matters**: Cloud coding agents are increasingly becoming mobile-accessible workflows for kicking off and monitoring background tasks, while live PR cards and broad workspace connectors tighten the loop between coding and everyday team tools.

**Source links**: [Grok Build: Introducing Grok Build for Android](https://x.com/build/status/2133598724538744852)
[Grok Bot: 150+ new connectors and one-click Workspace / M365](https://x.com/bot/status/2133703414232367600)
[Eric Zakariasson: Grok Bot 1.12.1 rollout highlights](https://x.com/ericzakariasson/status/2133636293255180403)

[![Grok Build launches for Android](/images/twitter-hots/2026-12-18/06-grok-build-android.jpg)](https://x.com/build/status/2133598724538744852)

---

## 7. Cognition integrates Google's Gemini 4 Neon into Devin's harness for tasks previously routed to Opus 5.5

Cognition published a report explaining why the team decided to incorporate Google's Gemini 4 Neon into Devin's harness to handle many tasks previously routed to Claude Opus 5.5.

On the same day, Y Combinator CEO Garry Tan also praised Gemini 4 Neon and shared his write-up on building an Autonomous Software Factory with Gemini 4.

**Why it matters**: Leading autonomous coding agents are moving decisively toward fine-grained multi-model routing rather than defaulting every step to a single top-tier model—making Devin's shift of production workloads from Opus 5.5 to Gemini 4 Neon a notable signal for cost-performance routing.

**Source links**: [Cognition: Why Devin incorporated Gemini 4 Neon](https://x.com/cognition/status/2133643714304323878)
[Lucas Kamada Kim: Cognition report thread](https://x.com/lucaskamadakim/status/2133643515230085501)
[Garry Tan: Autonomous Software Factory with Gemini 4 Neon](https://x.com/garrytan/status/2133668770443067870)

[![Cognition shares report on integrating Gemini 4 Neon into Devin's harness](/images/twitter-hots/2026-12-18/07-cognition-devin-gemini-4-neon.jpg)](https://x.com/cognition/status/2133643714304323878)

---

## 8. Node.js 26.15.1 urgent security release fixes critical `JSON.parse()` vulnerability CVE-2026-143945

The Node.js project released 26.15.1 to patch a critical memory corruption vulnerability in V8's `JSON.parse()` implementation (CVE-2026-143945). Every earlier release in the 26.x line is affected, while Node.js 24.x and 22.x are unaffected because they bundle older V8 versions.

According to the advisory, a remote, unauthenticated attacker who can send JSON to a Node.js 26 application can crash the process and—as demonstrated to the project—execute arbitrary code on the server. All 26.x users are urged to upgrade to 26.15.1 or later immediately.

**Why it matters**: Because so many AI coding CLIs, MCP servers, agent gateways, and build toolchains run on Node.js and parse untrusted JSON payloads continuously, any developer machine, sandbox, or production service on Node 26.x needs an immediate upgrade.

**Source links**: [Node.js: Security release 26.15.1 for CVE-2026-143945](https://x.com/nodejs/status/2133636197192810696)
[Node.js official vulnerability advisory](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability)

[![Node.js 26.15.1 fixes critical JSON.parse vulnerability CVE-2026-143945](/images/twitter-hots/2026-12-18/08-nodejs-cve-2026-143945.jpg)](https://x.com/nodejs/status/2133636197192810696)

---

## 9. DeepSeek V4.1 Flash 1214 emerges as a top subagent delegation model alongside Vercel Audited ZDR

Guillermo Rauch highlighted Vercel AI Gateway metrics showing that DeepSeek V4.1 Flash 1214 has become the most popular open-weight launch of the quarter—adopted by 3.3% of teams within 48 hours, 1.3x DeepSeek's October weights and 2.2x Amazon Ergo.

Rauch described DeepSeek's sweet spot as one of the strongest complements to large frontier models: being the best model to delegate tasks to. He shared a practical setup tip—adding a hint in `~/.fx/AGENTS.md` to route subagents to `deepseek/deepseek-v4.1-flash-1214` unless the delegated task's complexity is very high.

On the same day, Vercel also launched Audited ZDR on AI Gateway, enforcing six strict requirements (in-memory caches only, ZDR extended to subprocessors, no fallback to non-ZDR endpoints, no human/tooling prompt access, inference-only, no customer data in telemetry) backed by independent audits and live canary tokens sent through every route.

**Why it matters**: Pairing a frontier planner with a fast, inexpensive open-weight subagent is quickly becoming the standard multi-agent coding pattern, and verifiable Audited ZDR removes a key enterprise hurdle to routing real codebases through fast open-weight models.

**Source links**: [Guillermo Rauch: DeepSeek as the best model to delegate tasks to](https://x.com/rauchg/status/2133652411235614906)
[Guillermo Rauch: Audited ZDR requirements and canary token checks](https://x.com/rauchg/status/2133645637933756659)

[![Guillermo Rauch recommends delegating subagents to DeepSeek V4.1 Flash 1214 in AGENTS.md](/images/twitter-hots/2026-12-18/09-deepseek-v4-1-flash-zdr.jpg)](https://x.com/rauchg/status/2133652411235614906)

---

## 10. Microsoft Research releases Agensh 1.5: decentralized 16-agent coding harness beats a single agent at equal budget

Elvis Saravia (@omarsar0) broke down Microsoft Research's Agensh 1.5, a multi-agent harness for long-horizon coding tasks. Tested across five tough ProgramBench repositories (FFmpeg, gromacs, pandoc, PHP-src, and ctags) at an equal budget of 96 agent-hours—either 1 agent for 96 hours or 16 agents for 6 hours—using Claude Opus 5.5 in Claude Code and GPT 6.1 Sol in Codex, the 16-agent team dominated the cost-performance frontier after the first checkpoints while slashing wall-clock time.

Notably, Agensh 1.5 uses no central orchestrator: agents claim sub-tasks, merge code into a shared Gitea repo, and coordinate in Mattermost. The key upgrade over 1.0 is agent lifecycle management—rather than letting long-lived agents keep tinkering with their first claimed area, each agent decides when it is done and the harness spawns a fresh agent in its place. With Opus 5.5, v1.5 reached 75.7% test pass at $2,140 per task (versus 75.0% at $2,542 for v1.0), and jumped from 33.3% to 43.3% on the 20 hardest DeepSWE tasks with 8 agents.

**Why it matters**: Multi-agent setups frequently stall on central orchestrator bottlenecks or degraded long contexts; Agensh 1.5 shows how a simple shared-Git, chatroom, and fresh-agent-handover lifecycle can beat single-agent runs on both cost and pass rate at scale.

**Source links**: [Elvis Saravia: Breakdown of Microsoft Research's Agensh 1.5](https://x.com/omarsar0/status/2133599358574809354)

[![Microsoft Research Agensh 1.5 cost and test-pass comparison at 96 agent-hours](/images/twitter-hots/2026-12-18/10-agensh-1-5-multi-agent.jpg)](https://x.com/omarsar0/status/2133599358574809354)

---

## 11. Zed launches Delta plugin for Pi to sync agent threads and worktrees across tools

Zed announced a new Delta plugin for Pi (installed via `pi install npm:@zed-industries/delta-pi`). Delta keeps agent conversations and git worktrees synchronized across tools and machines, allowing teammates to collaborate in the same thread whether they are using Pi, Claude Code, or Delta.

**Why it matters**: Engineering teams rarely standardize on a single coding agent; turning conversation state and git worktrees into a shared sync layer across Pi, Claude Code, and Delta directly addresses one of the biggest friction points in multi-agent team workflows.

**Source links**: [Zed: Delta plugin for Pi](https://x.com/zeddotdev/status/2133593278859612440)

[![Zed launches Delta plugin for Pi](/images/twitter-hots/2026-12-18/11-zed-delta-pi.jpg)](https://x.com/zeddotdev/status/2133593278859612440)
