---
layout: post
title: "AI Twitter Hots · 2026-12-29"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Anthropic, Claude Desktop, Addy Osmani, OpenAI, Codex Cloud, Tibo, Greg Brockman, poteto, Google Antigravity, Gemini 4 Neon, Kimi K3.2 Flash, Moonshot, T3 Code, Theo, Mistral, ACP, Pi Roam, Mario Zechner, Armin Ronacher, Perplexity, Aravind Srinivas, Manus, Persistent Mode, Reflection AI, Beam, vLLM, MOBIUS-1 Flash
lang: en
permalink: /2026/12/29/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-29
issue: 106
item_count: 10
headline: "Anthropic pulls Claude Desktop anti-fraud check & deletes data as Codex Cloud ships iPhone app building from iPhone; Kimi K3.2 Flash hits API and Perplexity tops 3T coding tokens in 10 days"
highlights:
  - label: "Trust and ecosystem friction flare up across desktop clients and protocols"
    text: "Anthropic ended a Dec 15–27 anti-fraud device-check test affecting fewer than 10% of personal Claude Desktop accounts, pledging to delete collected data and remove the code; meanwhile, as T3 Code crossed 1M users, Theo bulk-closed all Mistral issues and PRs over broken ACP bindings and a 9k-line workaround dispute."
  - label: "Mobile app creation and overnight autonomy accelerate"
    text: "OpenAI Codex Cloud added live iPhone app building and previewing right from an iPhone with no Xcode setup, letting Greg Brockman ship his first iOS app after nearly 20 years of coding; Manus launched Persistent Mode for overnight build-test-refine loops, and @poteto's three elemental project skills sparked wide discussion on autonomous engineering."
  - label: "Holiday compute and cost-efficient inference surge in parallel"
    text: "Perplexity's engineering harness crossed 3T tokens in 10 days across desktop and CLI while Google Antigravity reset Gemini quotas again for all users; Kimi K3.2 Flash launched on API with 1M context at $0.30/MTok input, Pi Roam passed 1,300 community plugins, and Reflection AI Beam plus MOBIUS-1 Flash pushed open-weight serving and routing speed."
products: [Anthropic, Claude Desktop, OpenAI, Codex Cloud, Google Antigravity, Gemini 4 Neon, Kimi K3.2 Flash, T3 Code, Mistral, Pi Roam, Perplexity, Manus, Reflection AI Beam, vLLM, MOBIUS-1 Flash]
stats:
  - value: "3T"
    caption: "Total tokens processed by Perplexity's coding product (Mac/Windows apps and CLI) within 10 days of launch"
  - value: "1,300+"
    caption: "Third-party plugins already built by the community for Pi Roam"
  - value: "$0.30/MTok"
    caption: "Input price for Kimi K3.2 Flash API with a 1M-token context window ($0.006/MTok cached input)"
stat:
  value: "3T"
  caption: "Total tokens processed by Perplexity's coding product (Mac/Windows apps and CLI) within 10 days of launch"
---

Tuesday's X timeline split along two unmistakable fault lines. On one side, trust and ecosystem friction came to a head: **Anthropic** scrambled to shut down, delete data from, and strip out a controversial anti-fraud device check in **Claude Desktop**, while **T3 Code** celebrated passing one million users even as it abruptly closed every **Mistral** issue and PR over ACP protocol friction. On the other side, agent capability and inference economics kept racing ahead: **OpenAI Codex Cloud** brought live iOS app building straight to the iPhone, **Google Antigravity** and **Codex** rolled out fresh year-end quota resets, **Perplexity** topped 3 trillion coding tokens in ten days, and **Kimi K3.2 Flash**, **Pi Roam**, **Manus**, and open-weight serving stacks all shipped major milestones.

---

## 1. Anthropic shuts down Claude Desktop anti-fraud device check, deletes collected data, and removes the code

Reverse-engineering reports exposing an encrypted anti-fraud module inside **Claude Desktop** spread rapidly across X and Hacker News, triggering sharp developer backlash over local privacy and desktop-client transparency. In response, **Addy Osmani (@addyosmani)** posted an official update linking to Anthropic's support notice announcing that the test has been turned off for all users, all data collected during the test is being deleted, and the inactive code is being removed via an app update.

According to Anthropic's disclosure, the test ran from December 15 to 27 to combat bulk fake-account creation and access reselling, reaching fewer than 10% of Free, Pro, Max, and Ultra accounts on Claude Desktop while never running on Team or Enterprise plans, API accounts, or **Claude Code** in the terminal. Anthropic acknowledged that although its intent was limited to abuse-prevention signals, the code shipped in the app was broader than the test required and could have allowed access to data it did not collect, pledging greater transparency going forward. Across the timeline, **Pietro Schirano (@skirano)** and **swyx (@swyx)** also recapped the broader shift in developer sentiment toward Anthropic.

**Why it matters**: As coding tools move from browser tabs into full-privilege desktop apps and persistent local agents, developers have near-zero tolerance for opaque telemetry or overbroad anti-abuse checks—once trust cracks, it erodes primary-tool adoption far faster than benchmark swings.

**Source posts**: [Addy Osmani: official update on removing the anti-fraud device check from Claude Desktop](https://x.com/addyosmani/status/2137717905844519226)
[Hacker News: discussion of the Claude Desktop anti-fraud module confirmation](https://x.com/newsycombinator/status/2137398505824194850)
[Pietro Schirano: recapping Anthropic's turbulent week of developer trust issues](https://x.com/skirano/status/2137578976478458326)
[swyx: contrasting Anthropic's 2025 vs. 2026 community vibe shift](https://x.com/swyx/status/2137692204474978510)

[![Addy Osmani sharing Anthropic's official notice removing the Claude Desktop anti-fraud test](/images/twitter-hots/2026-12-29/01-claude-desktop-antifraud.jpg)](https://x.com/addyosmani/status/2137717905844519226)

---

## 2. OpenAI Codex Cloud lets you build and live-preview iPhone apps from your iPhone, while Tibo skewers token-price comparisons

**OpenAI Developers (@OpenAIDevs)** announced that **Codex Cloud** now lets builders create and live-preview iOS apps right from an iPhone or desktop: describe the app in chat, interact with a live preview alongside the conversation, and iterate on the fly with zero Xcode setup. OpenAI co-founder **Greg Brockman (@gdb)** quickly shared his own milestone: after nearly 20 years of programming without ever building an iOS app, he built his first one directly from his phone.

Meanwhile, Codex lead **Tibo (@thsottiaux)** paired a pointed jab at the day's desktop-privacy controversy ("We thought about shipping some spyware, but instead we're going to stick to the script and ship a reset by 4pm PST") with a widely shared thread dismantling industry comparisons of per-million-token pricing. Using the 27-byte Japanese phrase "お誕生日おめでとう" (14 tokens in GPT-3 vs. 9 tokens in GPT-4), he argued that there is no universal token—and even with identical tokenizers, reasoning length, tool calls, retries, and autonomous agent loops mean builders should optimize for the total cost of successfully completing a task rather than the sticker price per million tokens.

**Why it matters**: Zero-Xcode iOS creation with live mobile previews removes one of the last high-friction environment barriers in consumer software, while Tibo's "cost per completed task" framing highlights why naive $/MTok tables increasingly mislead agent builders.

**Source posts**: [OpenAI Developers: build and live-preview iPhone apps from your iPhone in Codex Cloud](https://x.com/OpenAIDevs/status/2137619257206976604)
[Greg Brockman: building his first iOS app from his phone after nearly 20 years of programming](https://x.com/gdb/status/2137635018843603293)
[Tibo: roasting competitor spyware headlines while announcing another 4pm PST Codex quota reset](https://x.com/thsottiaux/status/2137685978311720999)
[Tibo: why there is no universal token and why task-completion cost matters more than $/MTok](https://x.com/thsottiaux/status/2137718503365054966)

[![OpenAI Codex Cloud demo showing live iPhone app creation and preview directly on iPhone](/images/twitter-hots/2026-12-29/02-codex-ios-preview.jpg)](https://x.com/OpenAIDevs/status/2137619257206976604)

---

## 3. @poteto shares three elemental project skills for more autonomous 2027 coding agents

Veteran engineer **lauren (@poteto)** sparked massive bookmarking and discussion by sharing three foundational agent skills she has been relying on in her new project:

- `/design-principles`: durable principles used to make technical and product decisions;
- `/project-goals`: how success is measured for the overall project and its subsystems;
- `/empirical-research`: empirically checking new asks and ideas against those principles and existing skills.

She argued that in 2027 developers may only need these three elemental skills to unlock substantially greater agent autonomy—requiring humans to stay tightly in the loop early on while fleshing out principles, goals, and evaluations, after which models become highly capable of making sound decisions on the engineer's behalf.

**Why it matters**: Instead of accumulating brittle one-off prompt hacks, codifying design principles, success metrics, and empirical validation into reusable project-level skills turns senior engineering judgment into an executable contract that lets agents make real trade-offs.

**Source posts**: [@poteto: sharing /design-principles, /project-goals, and /empirical-research as three elemental skills for autonomous agents](https://x.com/poteto/status/2137630422595231887)

[![@poteto sharing three elemental project-level skills for autonomous coding agents](/images/twitter-hots/2026-12-29/03-poteto-three-skills.jpg)](https://x.com/poteto/status/2137630422595231887)

---

## 4. Google Antigravity resets Gemini quotas again for year-end sprint as Theo praises Gemini 4 Neon

**Google Antigravity** lead **Varun Mohan (@_mohansolo)** announced another full Gemini quota reset for all Antigravity users without altering their weekly refresh schedules, framing it as one final year-end push with **Neon** and **Helium**. The **@antigravity** account followed up with a showcase thread inviting users to share what they are shipping.

Right around the same time, developer **Theo (@theo)** chimed in succinctly: "**Gemini 4 Neon** is still an incredible model." Amid a wave of holiday compute resets across major coding platforms, Google's combination of bonus Antigravity quota and strong word of mouth for Gemini 4 Neon is keeping heavy builders engaged through the final week of the year.

**Why it matters**: Year-end holidays have turned into an all-out compute-generosity contest among coding platforms; resetting quotas without pushing back weekly refresh timers pairs smartly with Neon's practitioner credibility to lock in daily developer habits.

**Source posts**: [Varun Mohan: resetting Gemini quota again for all Antigravity users for a year-end push with Neon and Helium](https://x.com/_mohansolo/status/2137657618319728735)
[Google Antigravity: inviting builders to share what they are shipping with the quota reset](https://x.com/antigravity/status/2137659072765911178)
[Theo: praising Gemini 4 Neon as an incredible model](https://x.com/theo/status/2137657105649742063)

[![Varun Mohan announcing another Gemini quota reset for all Google Antigravity users](/images/twitter-hots/2026-12-29/04-antigravity-gemini-reset.jpg)](https://x.com/_mohansolo/status/2137657618319728735)

---

## 5. Kimi K3.2 Flash launches on the Kimi API with 1M context and native image/video input

**Moonshot AI (@Kimi_Moonshot)** launched **Kimi K3.2 Flash** on the Kimi API, positioning it for fast, cost-efficient coding, reasoning, and agentic workflows. The release brings a **1M-token context window** alongside **native image and video input**.

Pricing is aggressively tuned for high-volume agent loops: **$0.30/MTok** input, **$0.006/MTok** cached input, and **$1.20/MTok** output. For repo-scale retrieval, multimodal UI debugging, and multi-turn tool-calling pipelines, ultra-low cached-input pricing sharply reduces the cost of replaying long conversation contexts.

**Why it matters**: As coding agents spend more time in iterative multi-step loops over large repositories, pairing million-token context with sub-cent cached input and native visual/video understanding is quickly becoming the baseline spec for high-throughput workhorse models.

**Source posts**: [Kimi / Moonshot AI: launching Kimi K3.2 Flash on API with 1M context, native image/video input, and $0.30/MTok pricing](https://x.com/Kimi_Moonshot/status/2137580165806903682)

[![Kimi K3.2 Flash official API launch graphic and pricing breakdown](/images/twitter-hots/2026-12-29/05-kimi-k32-flash.jpg)](https://x.com/Kimi_Moonshot/status/2137580165806903682)

---

## 6. T3 Code crosses 1M users: cross-machine session migration on a plane and a public breakup with Mistral over ACP

**T3 Code** creator **Theo (@theo)** announced that the coding app has crossed **one million users**, using the milestone to nudge Microsoft to fix Azure-signed app warnings (which Microsoft engineers quickly resolved). On the product side, he demoed prompting his agent mid-flight—"I'm on a plane and want to move this thread off of my laptop, pick a better machine"—to seamlessly migrate an active coding thread onto remote hardware, while also soliciting GitHub issues and PRs to dogfood **T3 Bots / Captains / Squads**.

The biggest fireworks, however, came from his candid "Story time! Here's why I don't like working with **Mistral**" thread. T3 Code integrates dozens of providers via **ACP (Agent Client Protocol)**—some well-maintained like Antigravity, others like Mistral much rougher. After a community member opened a 9,000-line PR bypassing ACP to hit Mistral's server directly (likely violating ToS) and a Mistral employee responded to a direct clarification question with only "ACP is supported," Theo prompted Opus to close every Mistral-related issue and PR on the T3 Code repo and posted a screenshot proving he wasn't bluffing.

**Why it matters**: The blowup highlights the emerging protocol-governance fault line in multi-model coding harnesses: when popular third-party clients standardize on open interfaces like ACP, a provider's protocol upkeep and clarity on official integration boundaries directly determine whether it stays supported.

**Source posts**: [Theo: announcing T3 Code has crossed one million users and flagging Microsoft signing warnings](https://x.com/theo/status/2137579480575099305)
[Theo: demoing natural-language cross-machine thread migration from a laptop on a plane](https://x.com/theo/status/2137617162399559894)
[Theo: detailing the Mistral ACP friction and 9,000-line ToS-workaround PR dispute](https://x.com/theo/status/2137680009653592282)
[Theo: sharing screenshot proof of bulk-closing Mistral issues and PRs on T3 Code](https://x.com/theo/status/2137681169143705844)

[![Theo demoing natural-language cross-machine thread migration in T3 Code on a flight](/images/twitter-hots/2026-12-29/06-t3-code-cross-machine.jpg)](https://x.com/theo/status/2137617162399559894)

---

## 7. Pi Roam passes 1,300 community plugins as Mario Zechner reflects on malleable coding agents

Flask creator **Armin Ronacher (@mitsuhiko)** shared a quick ecosystem milestone: **Pi Roam** already has **more than 1,300 community plugins**, accompanied by an auto-generated taxonomy showcasing the breadth of extensions builders are churning out around the lightweight agent runtime.

In parallel, Pi creator **Mario Zechner (@badlogicgames)** posted an excerpt from his work-in-progress essay *"wtf is pi roam?"* addressing lineage in the space: he credited **DeepSeek's Cordis / DSH** for pioneering the concept in a more general, principled way beyond UX, while noting that original Pi was among the first to lean fully into **malleable coding agents** that can modify themselves via plugins. **@pidotdev** also amplified a two-minute video explainer walking through why Pi Roam's architecture resonates with power users.

**Why it matters**: Surpassing 1,300 plugins shows that many developers no longer want rigid, closed IDEs—they want Emacs-style self-extensible harnesses where the coding agent writes and evolves its own plugins on demand.

**Source posts**: [Armin Ronacher: reporting more than 1,300 community plugins for Pi Roam with a categorized overview](https://x.com/mitsuhiko/status/2137496337520410627)
[Mario Zechner: sharing an excerpt from "wtf is pi roam?" on malleable coding agents and Cordis/DSH](https://x.com/badlogicgames/status/2137579888844636208)
[Pi official account: amplifying a two-minute Pi Roam explainer video](https://x.com/pidotdev/status/2137613884689379665)

[![Armin Ronacher sharing a categorized report of Pi Roam's 1,300+ community plugins](/images/twitter-hots/2026-12-29/07-pi-roam-plugins.jpg)](https://x.com/mitsuhiko/status/2137496337520410627)

---

## 8. Perplexity's coding harness crosses 3T tokens in 10 days as Aravind shows holiday agent momentum

**Perplexity** CEO **Aravind Srinivas (@AravSrinivas)** reported that **Perplexity for Engineering**—spanning its Mac app, Windows app, and CLI—has already crossed **3 trillion (3T) tokens** within **10 days of launch**. He pitched the experience around simplicity: effortless switching across frontier models, configuring multiple local and remote runtime machines, and running open-weight models inside a single harness.

Earlier in the day, he posted an upward-sloping holiday usage chart with the caption "Agents work even when humans are on vacation." Backed by holiday credits and free access to featured models, Perplexity is rapidly translating its multi-model routing DNA into serious developer throughput.

**Why it matters**: Hitting 3T tokens in 10 days underscores how fast a clean multi-model, multi-machine coding harness can scale—and confirms that autonomous agents are smoothing out traditional holiday troughs in developer compute demand.

**Source posts**: [Aravind Srinivas: Perplexity's coding apps and CLI cross 3T tokens within 10 days of launch](https://x.com/AravSrinivas/status/2137596350699278678)
[Aravind Srinivas: sharing a holiday usage chart showing agents working while humans are on vacation](https://x.com/AravSrinivas/status/2137413646980698120)

[![Aravind Srinivas sharing Perplexity's rising holiday agent usage chart](/images/twitter-hots/2026-12-29/08-perplexity-3t-tokens.jpg)](https://x.com/AravSrinivas/status/2137413646980698120)

---

## 9. Manus launches Persistent Mode for overnight building, testing, and iterative refinement

**Manus (@ManusAI)** introduced **Persistent Mode**, designed for longer-horizon, quality-gated execution: "Rome wasn't built in a day. Good thing Manus works nights, too." Rather than stopping after a single pass, users can set a high quality bar and let Manus spend extended time building, testing, and refining the deliverable until it meets their standards.

The launch mirrors a broader shift across both coding and general-purpose agents toward asynchronous, overnight execution loops—where the hard engineering problem moves from one-shot generation to reliable verification, recovery, and knowing when the bar is truly met.

**Why it matters**: Moving from interactive chat to persistent, standard-driven overnight runs bakes evaluation directly into the execution loop, shifting the user's role from micromanaging steps to defining acceptance criteria.

**Source posts**: [Manus: announcing Persistent Mode for overnight building, testing, and refinement](https://x.com/ManusAI/status/2137564796338008564)

[![Manus Persistent Mode launch video thumbnail](/images/twitter-hots/2026-12-29/09-manus-persistent-mode.jpg)](https://x.com/ManusAI/status/2137564796338008564)

---

## 10. Open-weight serving and routing breakthroughs: Reflection AI Beam runs 1M context on 4 B300s, vLLM highlights MOBIUS-1 Flash

Two open-weight infrastructure milestones stood out for teams scaling agentic workloads. First, **Reflection AI (@reflection_ai)** detailed its day-0 collaboration with **NVIDIA**, **SGLang**, **vLLM**, **TRT-LLM**, and **TokenSpeed** on quantization, kernels, and speculative decoding for **Beam**: open **FP8** and **NVFP4** checkpoints halve **1M-context** serving from 8 down to **4 B300 GPUs** while preserving roughly **99%** of BF16 benchmark quality—delivering **4.2×** throughput per GPU at 100 tok/s per user and **6.0×** at 50 tok/s per user (4-GPU NVFP4 vs. 8-GPU BF16).

Second, **vLLM (@vllm_project)** and **Xunzhuo Liu (@XunzhuoLiu)** spotlighted **MOBIUS-1 Flash**, a **9B** open-weight Loop Transformer purpose-built for fast decisions: **70 ms** per decision, **93.1%** on Decision Bench, and multimodal support across text, images, video, and PDFs. Paired with **vLLM Semantic Router** in FP8 on a single AMD Instinct MI325X, it read a 2,000-token document once to answer 64 questions in **222 ms** versus **4.5 s** for 64 separate calls.

**Why it matters**: Economical 24/7 coding agents depend on both ends of the inference stack—pushing million-token frontier models onto half the GPUs (Beam NVFP4) while offloading routing, gating, and batch decisions to millisecond-class open models (MOBIUS-1 Flash).

**Source posts**: [Reflection AI: open FP8 and NVFP4 checkpoints cut Beam 1M-context serving from 8 to 4 B300 GPUs](https://x.com/reflection_ai/status/2137595364379427284)
[vLLM Project: MOBIUS-1 Flash with vLLM Semantic Router answering 64 questions in 222 ms vs. 4.5 s](https://x.com/vllm_project/status/2137540469546754534)
[Xunzhuo Liu: introducing MOBIUS-1 Flash, a 9B open-weight Loop Transformer built to decide](https://x.com/XunzhuoLiu/status/2137520806909673636)

[![MOBIUS-1 Flash 9B open-weight decision model and vLLM Semantic Router demo thumbnail](/images/twitter-hots/2026-12-29/10-inference-beam-mobius.jpg)](https://x.com/XunzhuoLiu/status/2137520806909673636)
