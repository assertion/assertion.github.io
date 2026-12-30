---
layout: post
title: "AI Twitter Hots · 2026-12-30"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Google, Gemini 4 Hydrogen, Gemini 4 Carbon, Hugging Face, Clem Delangue, T3 Code, Theo, App Store, Grok Bot, Grok Build, poteto, Anthropic, Claude Desktop, Addy Osmani, OpenCode, OpenAI, Codex, Tibo, Google Antigravity, MCP Apps, Agent Orchestration, Devin, Multica Projects, Notion, Warp, Perplexity, Aravind Srinivas, MiniMax M4, DeepSeek, Liu Shengyu, Manus
lang: en
permalink: /2026/12/30/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-30
issue: 107
item_count: 10
headline: "Google Gemini 4 code theft over Christmas triggers FBI probe as T3 Code faces 24-hour App Store ban countdown; Grok Build PR-less multi-project ops & Perplexity's 4T tokens surge"
highlights:
  - label: "Security perimeters and platform gates under pressure: Gemini 4 theft and T3 Code's App Store warning"
    text: "Google disclosed a Christmas intrusion via an employee credential vulnerability into a cloud testing environment, copying code for Gemini 4 Hydrogen and Carbon with the FBI now investigating; meanwhile, T3 Code faces a 24-hour App Store removal deadline after mentioning Claude in its description, and Anthropic's Addy Osmani issued a public apology."
  - label: "Multi-agent engineering goes factory-scale: Grok Build ships PR-less to main as orchestration converges"
    text: "@poteto detailed three collaborating Grok Build Projects—Coordinator, Feature Engine, and Performance Engine—merging straight to main via a sole-writer Merge Queue with no PRs; Multica Projects entered beta while Devin, Notion, and Warp mapped out 2027's orchestration, shared knowledge, and verification stack."
  - label: "Agent compute and eval rigor accelerate: Perplexity hits 4T tokens, MiniMax M4 reaches ~900 tok/s"
    text: "Perplexity's coding tokens jumped 33% day-over-day to 4T while MiniMax M4 posted ~900 tok/s single-session throughput on GB300 NVL72 ahead of open weights; DeepSeek kernel engineer Liu Shengyu reflected on AI designing computing kernels, and Manus published its single-dimension Agent-as-a-Judge routing methodology."
products: [Google, Gemini 4, Hugging Face, T3 Code, Grok Build, Anthropic, Claude Desktop, OpenAI, Codex, Google Antigravity, Devin, Multica Projects, Notion, Warp, Perplexity, MiniMax M4, DeepSeek, Manus]
stats:
  - value: "4T"
    caption: "Total tokens consumed across Perplexity's native desktop and CLI coding apps (growing 33% day-over-day)"
  - value: "~900 tok/s"
    caption: "MiniMax M4 single-session per-user inference throughput on GB300 NVL72"
  - value: "24h"
    caption: "Countdown before T3 Code risks App Store removal after a review standoff over mentioning Claude"
stat:
  value: "4T"
  caption: "Total tokens consumed across Perplexity's native desktop and CLI coding apps (growing 33% day-over-day)"
---

Wednesday's X timeline was defined by two powerful currents. On one side, security and platform-trust shocks hit frontier labs and developer distribution alike: **Google** confirmed a Christmas-holiday breach of a cloud testing environment that exfiltrated code for **Gemini 4 Hydrogen** and **Gemini 4 Carbon** (now under FBI investigation), **T3 Code** ran into a 24-hour App Store removal countdown, and **Anthropic** followed up on its desktop fingerprinting backlash with a direct public apology. On the other, software engineering practice took another visible leap forward—from **Grok Build** multi-project PR-less merges straight to `main` and **Google Antigravity**'s four cross-platform upgrades, to **Perplexity** crossing 4 trillion coding tokens (+33% day-over-day) alongside deep technical dispatches from **MiniMax M4**, **DeepSeek**, and **Manus**.

---

## 1. Google discloses Christmas theft of Gemini 4 Hydrogen and Carbon code as FBI investigates, reigniting the open-source security debate

**Google** VP of Security Engineering Heather Adkins and Google Cloud CISO Chris Betz published a joint security notice confirming that on December 24–25, 2026, an external attacker exploited an employee credential vulnerability to breach a standalone cloud testing environment hosting Gemini models and copy code from versions of two widely available models—**Gemini 4 Hydrogen** and **Gemini 4 Carbon**. Google said its teams blocked access and found no signs of model tampering, insider involvement, or unauthorized access to customer, user, training data, or unreleased next-generation models, adding that it is working with law enforcement; the *Financial Times* reported that the **FBI** is investigating.

The disclosure immediately sparked debate across cybersecurity and open-source circles. Investor **Sarah Guo (@saranormous)** noted that even Google—long regarded as a gold standard in infrastructure security—losing Gemini code on Christmas and filing an SEC 8-K proves traditional cybersecurity priors are dead. **@signulll** questioned the exact scope of the word "code" in Google's brief notice, stressing the gulf between source code and actual frontier model weights. **Hugging Face** CEO **Clem Delangue (@ClementDelangue)** argued the incident underscores why concentrating frontier capabilities in a handful of closed labs is inherently unsafe: weights can and will be stolen, making open-source AI essential to prevent extreme asymmetry of capability and power.

**Why it matters**: As frontier AI models become premier targets for sophisticated adversaries, the assumption that closed labs can indefinitely safeguard concentrated capabilities behind perimeter walls is cracking—driving both stricter zero-trust controls around model testing infrastructure and renewed momentum for open-weight ecosystems.

**Posts & links**: [Sarah Guo: Google's Christmas Gemini code intrusion and SEC 8-K prove traditional cybersecurity priors are dead](https://x.com/saranormous/status/2137970470494564745)
[signüll: Questioning the boundary between stolen model "code" and actual frontier weights in Google's disclosure](https://x.com/signulll/status/2138007921112043748)
[Clem Delangue: Concentrating frontier AI in a few labs isn't safe because weights will be stolen—open source reduces asymmetry](https://x.com/ClementDelangue/status/2137962226292031755)
[Hacker News: Discussion on Google disclosing attacker copied Gemini 4 Hydrogen and Carbon code](https://x.com/newsycombinator/status/2137919199796478173)
[Financial Times: FBI investigates theft of Google's state-of-the-art AI model](https://x.com/FT/status/2137997383917080877)

[![Sarah Guo sharing Google's Gemini 4 testing environment breach notice and SEC 8-K details](/images/twitter-hots/2026-12-30/01-gemini-code-theft.jpg)](https://x.com/saranormous/status/2137970470494564745)

---

## 2. T3 Code faces 24-hour App Store ban countdown while adding Grok Bot MCP setup and sparking a "ditch SSH for agents" debate

**T3 Code** creator **Theo (@theo)** warned that the app could be removed from the App Store within 24 hours simply for mentioning Claude in its store description. Apple flagged the listing on December 23 with a 7-day deadline; the team submitted the requested edits within an hour, yet Apple took over five days to re-review, refused to publish the update, and—after confirming the trademark issue was fixed—raised two new objections stemming from reviewer misunderstandings about how the app works. Even though the team replied within 10 minutes with requested video evidence, the clock kept ticking.

On the product front, T3 Code stayed in the spotlight all day: Theo showed how to connect T3 Code and existing coding subscriptions inside **Grok Bot** in roughly four clicks via `cmd+k "mcp"`; published a 22-minute video plus an in-flight Wi-Fi demo comparing T3 Code against running Claude Code over SSH (highlighting 3+ seconds of keystroke lag on SSH) that set off a lively debate over terminal workflows; pushed back on claims that T3 Code wastes tokens versus vanilla Codex (~11k vs ~10k tokens per task in the cited sample); and celebrated seeing T3 Code featured in official **TypeScript** launch materials.

**Why it matters**: Remote mobile control planes for local and cloud coding agents are becoming daily drivers, yet rigid App Store trademark enforcement and multi-day review bottlenecks expose how fragile mobile distribution remains for independent AI developer tools—even as dedicated agent clients pull decisively ahead of raw SSH on poor networks.

**Posts & links**: [Theo: T3 Code faces a 24-hour App Store ban countdown after review delays over mentioning Claude](https://x.com/theo/status/2138016006954193180)
[Theo: Four-click MCP setup to use T3 Code and existing subscriptions via Grok Bot](https://x.com/theo/status/2137803098911539676)
[Theo: 22-minute video on why developers should stop using SSH to control terminal coding agents](https://x.com/theo/status/2138014122327544253)
[Theo: In-flight demo comparing T3 Code responsiveness against Claude Code key lag over SSH](https://x.com/theo/status/2138076332819161459)
[Theo: Rebutting token-overhead claims against vanilla Codex (~11k vs ~10k tokens per task)](https://x.com/theo/status/2137815821040943262)
[Theo: T3 Code featured as a go-to example in official TypeScript launch materials](https://x.com/theo/status/2138027380623241645)

[![Theo sharing Apple's App Store review notice and 24-hour removal warning for T3 Code](/images/twitter-hots/2026-12-30/02-t3-code-appstore.jpg)](https://x.com/theo/status/2138016006954193180)

---

## 3. @poteto shares Grok Build multiplayer multi-Project engineering stats: minimal unstructured skills, heavy mechanical enforcement, and no PRs

Engineer **@poteto** shared the architecture and early stats behind her new project managed entirely in **Grok Build**, quickly drawing wide attention across engineering Twitter. Three Grok Build Projects collaborate continuously: she stays in the loop on the main **Coordinator** (handling strategy, triage, and audits), which orchestrates two other Projects—a **Feature Engine** (core builds and fixes) and a **Performance Engine** she dubs the "Perf Demon" (build and runtime speed)—alongside four human teammates collaborating inside multiplayer Projects.

What stood out most was the workflow discipline: there are no pull requests and no merge commits—all three Projects feed into a sole-writer **Merge Queue** (batches of at most three, core changes solo) landing straight onto `main`. Rather than piling on unstructured text or sprawling skill files, the setup leans heavily on deterministic **mechanical enforcement** and **extreme Shift Lefts** to catch regressions automatically before code hits main.

**Why it matters**: As teams move from "one developer steering one agent to open a PR" to "multiplayer teams running parallel autonomous Projects," quality no longer scales through longer prompt docs—it scales through strict automated gates, serialized merge queues, and relentless shift-left verification.

**Posts & links**: [poteto: Sharing architecture and stats from three collaborating Grok Build Projects shipping direct to main with no PRs](https://x.com/poteto/status/2137749795133354178)

[![poteto's diagram of three Grok Build Projects feeding a sole-writer Merge Queue straight to main](/images/twitter-hots/2026-12-30/03-grok-build-poteto.jpg)](https://x.com/poteto/status/2137749795133354178)

---

## 4. Anthropic fingerprinting fallout continues: Addy Osmani apologizes directly as OpenCode's Dax questions safety-driven access risk

Following the previous day's rollback and data-deletion notice, **Anthropic**'s **Addy Osmani (@addyosmani)** posted a personal apology to developers over the system fingerprinting check in Claude apps. He stated plainly that the team should have been far more transparent, that the shipped code was broader than needed, and that "whatever our reasons were," it wasn't okay. Addressing how it happened, he emphasized that humans decide what ships, confirmed the tests are off for everyone, pledged stronger pre-ship review, and called earning back developer trust his top priority entering the new year. The *Financial Times* also covered Anthropic disabling the hidden fraud test amid spyware accusations.

The episode widened into a broader platform-dependency debate. **OpenCode** co-founder **Dax (@thdxr)** wrote that although he rarely uses Claude anymore, he found himself wondering whether a lab with an extreme safety posture—one that frames disputes in existential terms—might revoke his access simply because he builds competing tools, striking a chord across the independent developer-tool community.

**Why it matters**: A single telemetry misstep can be patched with a rollback and stricter release reviews, but once developers start questioning both desktop client transparency and unilateral vendor revocation risk, model-agnostic, swappable coding harnesses shift from nice-to-have to essential insurance.

**Posts & links**: [Addy Osmani: Personal apology and pre-ship review commitment over Claude system fingerprinting check](https://x.com/addyosmani/status/2137782466043654191)
[Dax (@thdxr): Questioning whether Anthropic's safety posture could lead to revoking access for competitors](https://x.com/thdxr/status/2137983842539417993)
[Financial Times: Anthropic disables hidden Claude fraud test after spyware accusations](https://x.com/FT/status/2137974804682535180)

[![Addy Osmani's public apology regarding the Claude apps system fingerprinting check](/images/twitter-hots/2026-12-30/04-anthropic-apology-card.jpg)](https://x.com/addyosmani/status/2137782466043654191)

---

## 5. OpenAI Codex polls developers on 2027 priorities as community dissects browser-based iOS runtime and Apple distribution friction

In the closing days of the year, **OpenAI Codex** lead **Tibo (@thsottiaux)** sparked massive developer engagement with two concise prompts: first asking what the team should fix or simplify first thing next year, and then teasing "When is a good time?"—drawing waves of feature requests and quota-reset anticipation.

Meanwhile, discussion continued around **Codex Cloud**'s no-Xcode mobile iOS app builder. Developer **@trq212** highlighted that the experience runs an iOS-compatible runtime directly in the browser, eliminating local Xcode setup altogether. **Theo (@theo)** captured the sharpest irony of the moment in a viral dialogue: an AI can now build a full game idea in 1.5 hours for ~$30 in tokens, yet letting friends install it on their iPhones immediately runs into Apple's $100/year developer fee, multi-day account gating, up to a month of review, and the dreaded "do you have a Mac around?" hurdle for Windows users.

**Why it matters**: AI has collapsed the cost of writing an app to hours and tens of dollars, shifting the real bottleneck from code generation to OS signing, build toolchains, and app-store distribution gates—making cloud runtimes and frictionless sharing the next decisive battleground.

**Posts & links**: [Tibo: Asking developers what OpenAI Codex should improve first thing in 2027](https://x.com/thsottiaux/status/2137980066672112019)
[Tibo: Teasing timing with "When is a good time?"](https://x.com/thsottiaux/status/2138064766333804799)
[trq212: Highlighting Codex Cloud's browser-based iOS-compatible runtime that skips Xcode](https://x.com/trq212/status/2137766204886409402)
[Theo: Contrasting a 1.5-hour $30-token AI game build with Apple's App Store distribution barriers](https://x.com/theo/status/2137744405453037792)

[![Tibo asking the developer community for OpenAI Codex's top 2027 priorities](/images/twitter-hots/2026-12-30/05-codex-2027-card.jpg)](https://x.com/thsottiaux/status/2137980066672112019)

---

## 6. Google Antigravity ships four cross-platform upgrades: remote File Viewer on desktop, web session forking, interactive MCP Apps, and synced plugins

**Google Antigravity (@antigravity)** rolled out four synchronized upgrades across its web interface and latest desktop app for personal Google Accounts, with the Enhanced File Viewer also live for Workspace and Enterprise plans:

1. **Enhanced File Viewer in the desktop app**: Rich side-panel previews from remote web agents—covering HTML, charts, tables, Markdown, notebooks, and images/SVGs—now work natively on desktop.
2. **Remote conversation forking on the web**: A "Fork in New Sandbox" action splits an active remote session into a fresh sandbox copy while preserving in-progress code and files, letting two agents explore parallel paths.
3. **Interactive MCP Apps in remote web chats**: Instead of reading raw JSON or plain text from connected MCP plugins, users can interact directly with live dashboards, previews, and tool UIs inside browser chats and the side panel.
4. **Synced plugins across desktop and web**: Install and sign in to a Marketplace plugin once to keep it synced across both surfaces, with hook-bearing plugins pausing for local review before activating on desktop.

**Why it matters**: From sandbox forking for parallel exploration to upgrading MCP outputs from raw text into interactive UIs—with explicit local review for hook-enabled plugins—Antigravity is closing the UX gap between cloud sandboxes and local IDEs.

**Posts & links**: [Google Antigravity: Overview of four new updates live across web and desktop](https://x.com/antigravity/status/2138005673271075090)
[Google Antigravity 1/: Enhanced File Viewer brings rich remote previews to desktop](https://x.com/antigravity/status/2138005702023004354)
[Google Antigravity 2/: "Fork in New Sandbox" enables parallel remote web sessions](https://x.com/antigravity/status/2138005729738993972)
[Google Antigravity 3/: Interactive MCP Apps bring live dashboards and tool UIs into web chats](https://x.com/antigravity/status/2138005733710938573)
[Google Antigravity 4/: Cross-platform plugin sync with local security review for hooks](https://x.com/antigravity/status/2138005739515846728)

[![Google Antigravity's four cross-platform web and desktop updates overview](/images/twitter-hots/2026-12-30/06-antigravity-updates.jpg)](https://x.com/antigravity/status/2138005673271075090)

---

## 7. 2027 agent orchestration converges: hierarchical delegation, Multica Projects beta, Notion's shared context layer, and Warp's "factory engineering"

Heading into 2027, builders across the AI engineering ecosystem converged on a remarkably consistent blueprint for multi-agent software development. **Nader Dabit (@dabit3)** laid out a 15-point highest-leverage orchestration architecture—proactive top-level delegation, recursive session ownership, elastic VM/GPU capacity, model-agnostic tiering (frontier leads paired with cost-efficient sidekicks), scoped agent identities and budgets, compounding shared memory, closed-loop browser/simulator verification, lateral peer messaging, and near-zero plumbing—while also posting a 5-minute walkthrough of **Devin**'s 2026 lineup (Devin Bots, cloud iOS/Android simulators, Memory & Dreaming, and Devin Security red-teaming).

On the same day, **@jiayuan_jy** launched **Multica Projects (beta)**, contrasting a "project-centric" workspace—where each Project has a Lead Agent managing goals, task decomposition, and shared team context—against bot-centric setups that spawn a new bot per ongoing effort. **Notion (@NotionHQ)** summed up the shared-memory layer in one line ("Write it down once. Let every agent read it."), while **Warp** CEO **Zach Lloyd (@zachlloydtweets)** framed the shift as "factory engineering": software engineering is now about building systems of agents backed by property tests, formal verification, and agentic QA rather than babysitting individual agents to a PR.

**Why it matters**: Single-agent chat coding is hitting its ceiling; 2027's competitive edge is crystallizing around project-scoped shared memory, tiered multi-model orchestration, and rigorous automated verification pipelines.

**Posts & links**: [Nader Dabit: Highest-leverage agent orchestration architecture for software engineering heading into 2027](https://x.com/dabit3/status/2137937637969125448)
[Nader Dabit: 5-minute walkthrough of Devin's 2026 capabilities including cloud simulators and Devin Security](https://x.com/dabit3/status/2138026150945337485)
[jiayuan_jy: Launching project-centric Multica Projects (beta) with per-project Lead Agents](https://x.com/jiayuan_jy/status/2137881101792387276)
[Notion: "Write it down once. Let every agent read it."](https://x.com/NotionHQ/status/2137751048836252108)
[Zach Lloyd: Factory engineering—building systems of agents rather than driving individual PRs](https://x.com/zachlloydtweets/status/2137958027474948460)
[Zach Lloyd: Primer on agent verification methods including property tests, formal verification, and agentic QA](https://x.com/zachlloydtweets/status/2138010931678339208)

[![Nader Dabit's 2027 multi-agent software engineering orchestration diagram](/images/twitter-hots/2026-12-30/07-agent-orchestration.jpg)](https://x.com/dabit3/status/2137937637969125448)

---

## 8. Perplexity coding tokens climb 33% in a day to cross 4 trillion as Aravind Srinivas eyes the quadrillion era

Just one day after passing 3 trillion tokens, **Perplexity** CEO **Aravind Srinivas (@AravSrinivas)** announced that token consumption across Perplexity's native desktop apps and CLI coding tools has already reached **4 trillion (4T)**, growing **33% day-over-day**, with developers coding across both frontier proprietary and open-weight models.

Sharing a breakdown chart, Srinivas noted that the majority of Perplexity's tokens are now driven by autonomous agents—a share set to climb further as businesses deploy more persistent agents through **Perplexity Teammates**. He remarked on the sheer pace of scale, observing that the industry has moved from measuring tokens in trillions to quadrillions and wondering how soon quintillions will follow.

**Why it matters**: Jumping from 3T to 4T in a single day vividly illustrates how persistent background agents and multi-model CLIs multiply inference demand far beyond human-paced chat—rewriting capacity planning for model providers and inference clouds alike.

**Posts & links**: [Aravind Srinivas: Perplexity coding tools cross 4T tokens, growing 33% day-over-day](https://x.com/AravSrinivas/status/2138001208426246513)
[Aravind Srinivas: Majority of Perplexity's tokens now come from agents and Perplexity Teammates](https://x.com/AravSrinivas/status/2138040222042685441)
[Aravind Srinivas: Reflecting on the shift from measuring tokens in trillions to quadrillions](https://x.com/AravSrinivas/status/2137809436303622604)

[![Aravind Srinivas sharing Perplexity's agent token share chart](/images/twitter-hots/2026-12-30/08-perplexity-4t-tokens.jpg)](https://x.com/AravSrinivas/status/2138040222042685441)

---

## 9. MiniMax M4 hits ~900 tok/s single-session throughput on GB300 NVL72 as DeepSeek engineer Liu Shengyu reflects on AI designing computing kernels

Two standout dispatches highlighted China's open-model and systems-engineering momentum. **MiniMax (@MiniMax__AI)** reported SemiAnalysis InferenceX benchmark results for **MiniMax M4** on **GB300 NVL72**: roughly **900 tok/s per user** on a single session, and **130+ tok/s per user at 960 concurrent sessions**. Built for high-concurrency agentic workloads with **MSA2** and **MFlashKV**, the team thanked SemiAnalysis, SGLang, and vLLM for the benchmark and teased that **open weights are up next**.

Meanwhile, a translated year-end essay by **DeepSeek** researcher **Liu Shengyu**—former captain of Peking University's Weiming Supercomputing Team who joined DeepSeek in April 2025 and delivered the primary attention kernel for DeepSeek V4.1—drew wide discussion via Hacker News and X. Liu candidly examined AI's leap from coding assistant to designing low-level computing kernels, reflecting on the open- vs closed-source divide and the paradox of helping train models that could render his own elite kernel-optimization craft obsolete.

**Why it matters**: Sustaining 130+ tok/s per user across nearly a thousand concurrent sessions makes massively parallel agent swarms economically and interactively viable, while a top kernel engineer's candid reflection underscores how rapidly AI is climbing up—and down—the deepest layers of the software stack.

**Posts & links**: [MiniMax: MiniMax M4 posts ~900 tok/s single-session and 130+ tok/s at 960 concurrent sessions on GB300 NVL72, open weights next](https://x.com/MiniMax__AI/status/2137724823216517544)
[Hacker News: DeepSeek engineer Liu Shengyu on AI moving from coding help to designing computing kernels](https://x.com/newsycombinator/status/2137768305880658100)

[![MiniMax M4 high-concurrency InferenceX benchmark summary on GB300 NVL72](/images/twitter-hots/2026-12-30/09-minimax-m4-card.jpg)](https://x.com/MiniMax__AI/status/2137724823216517544)

---

## 10. Manus opens up its multi-task model evaluation playbook: why single-dimension Agent-as-a-Judge beats 1–10 holistic LLM scoring

**Manus (@ManusAI)** published an engineering deep dive detailing how it evaluates models and routes each stage of a user's workflow to the best-fit model. Public leaderboards, the team argued, mostly measure single-turn Q&A, competition math, or fixed-answer coding tasks—missing multi-turn workflow reliability and ready-to-use deliverable quality. A model strong at iterative code edits can still produce thin research reports, while a top reasoning model may misformat financial spreadsheet formulas.

To guide routing and product iteration with real evidence, Manus rejects asking an LLM to assign a single 1-to-10 score to a report, slide deck, spreadsheet, or website, since holistic grades hide where an output actually broke. Instead, Manus breaks user-facing quality into independent, single-purpose dimensions—from factual verifiability and linked spreadsheet formulas to mobile web smoothness—allowing automated **Agent-as-a-Judge** evaluators to answer one narrow question at a time consistently, then validating those offline metrics against anonymized, aggregated production delivery outcomes and user feedback.

**Why it matters**: As multi-model routing becomes table stakes for general-purpose coding and productivity agents, the durable moat isn't wiring up more model APIs—it's owning a deliverable-grounded evaluation loop calibrated against real production outcomes.

**Posts & links**: [Manus: Engineering deep dive on evaluating and routing models across multi-turn tasks](https://x.com/ManusAI/status/2137928338861961449)

[![Manus multi-task model evaluation and Agent-as-a-Judge framework overview](/images/twitter-hots/2026-12-30/10-manus-model-evals.jpg)](https://x.com/ManusAI/status/2137928338861961449)
