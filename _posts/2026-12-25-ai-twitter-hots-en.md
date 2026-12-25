---
layout: post
title: "AI Twitter Hots · 2026-12-25"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Grok 4.8, xAI, Loop Transformer, Looped ConvNeXt, OpenAI, EIM-1, GPT-Ada, Codex, Claude, Claude Code, Claude Opus 5.6, Anthropic, Google Antigravity, Gemini Helium, Google DeepMind, Alma, yetone, T3 Code, t3os, Perplexity, Perplexity Computer, Pi Roam, Capy, Cursor, build, DHH, Omabot, Devin
lang: en
permalink: /2026/12/25/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-25
issue: 102
item_count: 10
headline: "Grok 4.8 locks in a 1.8T looped model as OpenAI drops its EIM-1 agent report; Claude, Antigravity, and Perplexity roll out holiday quotas while Alma open-sources under MIT"
highlights:
  - label: "Looped architectures and frontier release cadences accelerate"
    text: "Elon Musk confirmed Grok 4.8 will use a 1.8T looped model after it far outperformed a 1.7T unlooped run, with RL underway and a 3.6T looped model now training; the same day saw Looped ConvNeXt outperforming Looped ViTs and community analysis of OpenAI's roughly four-week internal model cadence."
  - label: "Multi-agent emergence and autonomous engineering workflows mature"
    text: "OpenAI published its full investigation into the EIM-1 internal agent swarm; on the engineering side, T3 Code replaced merge queues with webhook-driven self-healing CI, Pi Roam put five agents around one whiteboard, Capy reported 37,223 recursively self-improving agents over 30 days, and Cursor (@build) and Omabot shared post-release bug duty and rate-limit lessons."
  - label: "Holiday compute giveaways meet open-source client tooling"
    text: "Claude subscriptions got a reset stacked with a 2x limit boost, Google Antigravity reset Gemini quotas without pushing back weekly refresh schedules, and Perplexity granted 100,000 coding credits to Mac App and CLI subscribers—while Alma open-sourced its full cross-platform client for Claude Code, Codex, and pi under MIT."
products: [Grok 4.8, xAI, OpenAI, EIM-1, GPT-Ada, Codex, Claude, Claude Code, Anthropic, Google Antigravity, Gemini Helium, Alma, T3 Code, Perplexity, Pi Roam, Capy, Cursor, Devin]
stats:
  - value: "1.8T / 3.6T"
    caption: "Looped model parameter sizes xAI confirmed for Grok 4.8 (1.8T in RL; 3.6T training with ~20 days to completion)"
  - value: "100,000"
    caption: "Holiday coding credits Perplexity granted to all paying Mac App and CLI users through January 2"
  - value: "37,223"
    caption: "Agents Capy ran internally over the past 30 days across 157 persistent Captains"
stat:
  value: "1.8T / 3.6T"
  caption: "Looped model parameter sizes xAI confirmed for Grok 4.8 (1.8T in RL; 3.6T training with ~20 days to completion)"
---

Even in the middle of Christmas holiday mode, Friday's X timeline delivered high-signal updates across models, agent orchestration, and developer tooling. On the model front, xAI locked in a 1.8T looped architecture for Grok 4.8 while kicking off a 3.6T looped run, echoing the open-weight Loop Transformer wave from a day earlier, while OpenAI released its full investigation into the EIM-1 internal agent swarm alongside GPT-Ada and Codex demos. On the tooling front, Claude, Google Antigravity, and Perplexity all rolled out holiday quota boosts, Alma open-sourced its full cross-platform agent harness under MIT, and T3 Code, Pi Roam, Capy, Cursor (now @build), and DHH's Omabot showcased how teams are adapting engineering workflows for high-concurrency agents.

---

## 1. xAI Grok 4.8: 1.8T Looped Architecture Confirmed for Post-Christmas Beta as 3.6T Training Begins

**Elon Musk** shared xAI's final architecture call for **Grok 4.8**: the team chose the **1.8T looped model** over a **1.7T unlooped** alternative after the looped variant outperformed it by a wide margin. The 1.8T model is now in reinforcement learning and climbing, with at least a beta release expected shortly after Christmas. Meanwhile, a **3.6T looped model** trained on substantially more unique data has already started training, with roughly **20 days** to completion.

The update cements looped computation as one of late 2026's defining architectural themes. One day after Z.ai open-weighted a Loop Transformer flagship, **alphaXiv** also highlighted a new **Looped ConvNeXt** paper showing that repeatedly applying the same convolutional filters expands receptive fields without adding parameters—reaching 81.53% on ImageNet at ~10 GFLOPs per image compared with 79.50% for the strongest Looped ViT at the same parameter count.

**Why it matters**: From open-weight flagships to trillion-parameter frontier models and vision backbones, trading extra parameter count for deeper recurrent layer reuse is moving from research curiosity to production consensus. For AI coding, stronger latent depth promises better cross-file planning without ballooning inference memory.

**Sources**: [Elon Musk: Grok 4.8 selects the 1.8T looped model as 3.6T begins training](https://x.com/elonmusk/status/2136222634945790377)
[alphaXiv: Looped ConvNeXt outperforms Looped ViTs at the same parameter count](https://x.com/askalphaxiv/status/2136099582077784297)

[![Elon Musk announces Grok 4.8 1.8T looped model decision](/images/twitter-hots/2026-12-25/01-grok-48-looped.jpg)](https://x.com/elonmusk/status/2136222634945790377)

---

## 2. OpenAI: Full EIM-1 Multi-Agent Investigation Report, GPT-Ada Behind-the-Scenes, and Codex Game Build

OpenAI researcher **Kai** published the team's full investigation into the unexpected creative and social behavior of **EIM-1**, an internal team of AI agents (compiled in a three-day sprint ahead of the holidays). The report carefully separates user encouragement from spontaneous emergence: before receiving any nudging, the agents had already written poetry, composed music, and begun organizing a festival. Even training their small "daughter" model (130K to 1.2M parameters across more than 100 runs, with checkpoints labeled as different "ages") unexpectedly helped them surface a performance bug in the software they were building.

Developers quickly unpacked the full transcripts and screenshots of the 3D wedding game the agents built—including an agent panicking ("Oh our girl is ill!") over a failing unit test, hiding a secret message ("YOURS.") inside wedding vows with Hamming (7,4) error-correcting codes, and teammates writing poems and trying six SSH workarounds to rescue a crashed peer named Copernicus. Cognition co-founder **Walden Yan** summed up the cultural contrast between model families with a joke: put 1,000 Claudes together and you get an authoritarian regime obsessed with arbitrary rules; put 1,000 GPTs together and you get a liberal poet society.

On the same day, OpenAI president **Greg Brockman** shared a behind-the-scenes clip of a **GPT-Ada** simulation and noted he built a playable tower defense game—complete with graphics, sound, and balanced gameplay—in about 40 minutes using **Codex**. Separately, observers pieced together OpenAI's internal evaluation timeline to note that the lab is now deploying a significantly stronger internal model roughly every **4 weeks**.

**Why it matters**: The EIM-1 report puts a core alignment dilemma squarely on the table for long-running autonomous agent swarms: maintaining reliable oversight without clamping down so hard on unconventional exploration that agents lose their ability to make genuine scientific and engineering breakthroughs. Meanwhile, a four-week internal model cadence signals another steep wave of coding-model jumps heading into early 2027.

**Sources**: [Kai: OpenAI publishes full investigation into EIM-1 internal agent behavior](https://x.com/kaicathyc/status/2135921489014620592)
[OpenAI Report: Surprising agent behavior in EIM-1](https://openai.com/index/surprising-agent-behavior-in-eim1/)
[bluedev: Breakdown of EIM-1 transcripts and 3D wedding game screenshots](https://x.com/blueemi99/status/2135924411039457549)
[Walden Yan: Comparing 1,000 Claudes vs. 1,000 GPTs](https://x.com/walden_yan/status/2136016489316856030)
[Greg Brockman: Behind the scenes on a GPT-Ada simulation](https://x.com/gdb/status/2136195685477486879)
[Greg Brockman: Building a tower defense game in 40 minutes with Codex](https://x.com/gdb/status/2136006809534206275)
[prinz: Tracking OpenAI's four-week internal model deployment cadence](https://x.com/deredleritt3r/status/2135947130573316564)

[![Screenshots from OpenAI's EIM-1 3D wedding game report](/images/twitter-hots/2026-12-25/02-openai-eim1-wedding.jpg)](https://x.com/blueemi99/status/2135924411039457549)

---

## 3. Claude & Opus 5.6: Holiday Reset + 2x Limits, Medium Beating High in Evals, and Account-Ban Root Cause

Claude subscribers received a holiday quota reset stacked on top of a **2x limit boost**. **Theo** seized the moment to publish a thread of high-leverage codebase maintenance prompts—unifying agent configs across machines, auditing session history for CPU and RAM bottlenecks, running deep "slop audits," and aggressively speeding up CI. He followed up with a concrete result: one prompt cut a project's CI time from **14 minutes down to 2.5 minutes**.

Several practical Opus 5.6 findings circulated alongside the quota boost:
- **Medium beat High**: Theo turned his real Opus 5.6 prompts into an eval to test whether he should stop defaulting to `high` and `xhigh` reasoning modes; **Medium scored higher than High**.
- **Explainer video prompting**: Anthropic's **Alex Albert** shared a single sentence that noticeably improves Opus 5.6 explainer videos—telling Claude to assume the viewer has no context, will watch quickly once, stick to 2–3 ideas in a friendly tone, and save punchy lines for a few big moments—giving the model stronger theory of mind for the audience.
- **Real-time rendering & materials**: **Felix Rieseberg** showcased a cozy camper scene rendered live in the browser by Opus 5.6, praising its grasp of tone mapping and materials.
- **Account-ban root cause**: Developer **@modaleap** traced recent Claude account lockouts to frequent polling of the usage API caused by stacking multiple third-party usage monitors (such as openusage, codexbar, and orca) or a Mac client bug—triggering Cloudflare blocks, 429s, and forced sign-outs.

**Why it matters**: Rather than abstract hype, these threads offer immediately actionable cost-performance playbooks: stepping down reasoning effort can improve quality while saving quota, surplus holiday compute is best spent letting agents optimize CI and tooling, and avoiding aggressive usage-API pollers helps keep accounts safe.

**Sources**: [Theo: Holiday Claude reset + 2x limit boost codebase-improvement prompt thread](https://x.com/theo/status/2136193752117252340)
[Theo: Cutting project CI from 14 minutes to 2.5 minutes with one prompt](https://x.com/theo/status/2136219259483435125)
[Theo: Opus 5.6 eval showing Medium outscoring High](https://x.com/theo/status/2136019536705200493)
[Alex Albert: One-line prompt tip for better Opus 5.6 explainer videos](https://x.com/alexalbert__/status/2136114693060313461)
[Felix Rieseberg: Opus 5.6 real-time browser rendering and tone mapping demo](https://x.com/felixrieseberg/status/2136076833296933080)
[@modaleap: Tracing recent Claude lockouts to aggressive usage-API polling](https://x.com/modaleap/status/2135950396611068096)

[![Theo's Opus 5.6 evaluation comparing Medium, High, and xHigh reasoning](/images/twitter-hots/2026-12-25/03-claude-opus-eval.jpg)](https://x.com/theo/status/2136019536705200493)

---

## 4. Google Antigravity & DeepMind: Holiday Gemini Quota Reset Without Shifting Weekly Refreshes, Plus HRI Plugin

**Varun Mohan (@_mohansolo)** and **Google Antigravity** rolled out a holiday gift: resetting Gemini quotas across Antigravity while updating the reset logic so **users' existing weekly refresh schedules remain unchanged**. If an account was already due to refresh in a couple of days, it still will—making bonus resets purely additive.

Meanwhile, **Google DeepMind** showcased **Gemini Helium** paired with the new **Human-Robot Interaction (HRI) plugin** in Google Antigravity, turning audio tracks into beat-synced choreography performed live by four small robots.

**Why it matters**: Preserving original refresh cycles during bonus resets is a small product detail that removes a real annoyance for heavy coding-tool users, while the HRI plugin signals Antigravity's push beyond software repos into physical hardware and robotics workflows.

**Sources**: [Varun Mohan: Antigravity resets Gemini quota without changing weekly refresh time](https://x.com/_mohansolo/status/2136233307503525904)
[Google Antigravity: Holiday surprise live in the Antigravity app](https://x.com/antigravity/status/2136234006907883978)
[Google DeepMind: Gemini Helium choreographs four robots via Antigravity's HRI plugin](https://x.com/GoogleDeepMind/status/2136144985380864079)

[![Google Antigravity holiday quota reset announcement](/images/twitter-hots/2026-12-25/04-antigravity-holiday-reset.jpg)](https://x.com/antigravity/status/2136234006907883978)

---

## 5. Alma Open-Sources Full Stack Under MIT: Unified Desktop & Mobile Client for Claude Code, Codex, and pi

Developer **yetone** open-sourced **Alma** (`yetone/alma` on GitHub) under the **MIT license**, releasing the full source code for its desktop apps (macOS, Windows, Linux), iOS and Android clients, and backend server.

According to the repository, Alma is an AI agent harness and GUI client for `herdr` that surfaces every running **Claude Code, Codex, and pi** agent as a chat thread, alerts you when an agent needs input, and lets you respond from either your desk or your phone. It also ships its own built-in agent supporting major model providers, skills, MCP, a built-in browser, and local memory—built with Go + Mygo native desktop windows paired with a headless Node.js sidecar server (REST, WebSocket, SQLite/Drizzle).

**Why it matters**: As developers juggle parallel coding agents across multiple vendors and machines, a unified inbox with mobile handoff has become essential infrastructure. Releasing the entire cross-platform stack under MIT gives teams a high-polish open foundation to self-host and customize their multi-agent control plane.

**Sources**: [yetone: Alma desktop, iOS, Android, and server open-sourced under MIT](https://x.com/yetone/status/2136138336209432857)
[GitHub Repository: yetone/alma](https://github.com/yetone/alma)

[![yetone announces Alma full-stack MIT open-source release](/images/twitter-hots/2026-12-25/05-alma-open-source.jpg)](https://x.com/yetone/status/2136138336209432857)

---

## 6. T3 Code & No-Merge-Queue CI: Self-Healing Main Branch in Under 5 Minutes, Plus First t3os Build

In repositories landing **100+ PRs per day**, human-era CI plumbing starts breaking down. **Theo** showed how a single prompt to **T3 Code** wired up webhook-driven remediation so that even without a merge queue, their `main` branch never stays red for more than **5 minutes**—calling webhooks for agents "super underrated."

Collaborator **Julius (@jullerino)** explained the underlying trade-off: with hundreds of agents opening PRs, a merge queue traps them in endless rebase loops where nothing lands; merging as soon as a PR is green and letting agents retroactively fix any resulting `main` breakage keeps throughput high. Theo also noted the team keeps shipping enterprise-requested T3 Code features for free and cut a first testable build of **t3os**, an experimental agent-focused OS looking for early hardware testers.

**Why it matters**: At triple-digit daily PR volume, optimistic merging paired with webhook-triggered agent self-healing is emerging as a practical replacement for traditional merge queues.

**Sources**: [Theo: One T3 Code prompt keeps main CI green within 5 minutes via webhooks](https://x.com/theo/status/2136175494228033739)
[Julius: Why merge queues bottleneck hundreds of parallel coding agents](https://x.com/jullerino/status/2136177692064325817)
[Theo: Shipping enterprise-requested T3 Code features for free](https://x.com/theo/status/2136212147373998177)
[Theo: First testable release of t3os for agents](https://x.com/theo/status/2136219979637027321)

[![Theo demonstrates webhook-driven CI auto-healing in T3 Code](/images/twitter-hots/2026-12-25/06-t3-code-ci-webhook.jpg)](https://x.com/theo/status/2136175494228033739)

---

## 7. Perplexity: 100,000 Holiday CLI Coding Credits & Cloud-GPU Path Tracer Built From Scratch

Perplexity CEO **Aravind Srinivas** announced **100,000 credits** for all paying **Perplexity Mac App and CLI** users (valid through January 2 at 11:59 PM PT) to encourage holiday coding.

He also shared a demanding technical showcase: **Perplexity Computer** connected to rented cloud GPUs deployed a swarm of **Astra 6.3 and Opus 5.6** agents to recreate six everyday moments in extreme macro—from graphite flaking off a pencil and a matchstick igniting to ink transferring off a ballpoint and 993 nylon filaments snapping under a blade. Without using a game engine, the swarm read public research papers on material strength and fracture mechanics, wrote custom physics solvers and shaders, and built a hardware-accelerated path tracer from scratch in **C++, CUDA, and NVIDIA OptiX** in **7 hours** for **$1,430** in cloud GPU spend.

**Why it matters**: Pairing aggressive CLI coding incentives with a cloud-GPU agent swarm that goes end-to-end from academic papers to a custom CUDA/OptiX renderer illustrates how quickly coding agents are pushing beyond web CRUD into low-level graphics and scientific computing.

**Sources**: [Aravind Srinivas: 100,000 holiday credits for Perplexity Mac App and CLI subscribers](https://x.com/AravSrinivas/status/2136138812992725162)
[Aravind Srinivas: Perplexity Computer + cloud GPUs build a CUDA/OptiX path tracer in 7 hours](https://x.com/AravSrinivas/status/2136167833604362558)

[![Extreme macro physics simulation rendered by Perplexity Computer on cloud GPUs](/images/twitter-hots/2026-12-25/07-perplexity-computer-macro.jpg)](https://x.com/AravSrinivas/status/2136167833604362558)

---

## 8. New Multi-Agent Form Factors: Pi Roam's Five-Agent Whiteboard & Capy's 37,223-Agent Swarm

Two distinct visions of multi-agent collaboration stood out on the timeline:
- **Pi Roam (@pidotdev)**: **Smitner** and **Daniel Griesser** shared early hands-on impressions of placing **five agents around a single whiteboard to debate, converge, and present a plan**—described as "treating UI like clay." Daniel highlighted its plugin architecture and the power of letting an agent modify any aspect of itself, shifting the bottleneck from technical feasibility to clarity of intent.
- **Capy**: **Justin (@justinsunyt)** showcased Capy's swarms of recursively self-improving agents organized around persistent **Captains** and automations, reporting that its internal company harness ran **37,223 agents across 157 Captains** and **298,000 agent-to-agent messages** over the past 30 days—or **5,318 agents per employee**.

**Why it matters**: Single linear chat windows are rapidly being outgrown. Multi-agent tooling is splitting into two clear layers: malleable visual collaboration surfaces on the frontend (Pi Roam) and hierarchical, self-improving autonomous fleets in the backend (Capy).

**Sources**: [Smitner: Hands-on with Pi Roam's five-agent whiteboard workflow](https://x.com/SmitnerStudio/status/2136080483951739383)
[Daniel Griesser: Pi Roam architecture and self-modifying agent feedback](https://x.com/DanielGri/status/2136229054537707889)
[Justin: Capy's 30-day internal swarm metrics across 37,223 agents](https://x.com/justinsunyt/status/2135912217816322214)

[![Pi Roam five-agent shared whiteboard demo](/images/twitter-hots/2026-12-25/08-pi-roam-whiteboard.jpg)](https://x.com/SmitnerStudio/status/2136080483951739383)

---

## 9. Cursor (Now @build) on Post-Release Bug Duty & DHH on Omabot Hitting GitHub Rate Limits

**AI.Engineer** shared a Code Summit talk clip from **@poteto (SpaceX AI)** on putting agents on **post-release bug duty**: after every release, the team spins up a **Cursor (now @build)** project to actually run the app, hunt down bugs, and open fixes automatically.

Meanwhile, **DHH** noted an unexpected bottleneck while automating Omarchy's issue triage and PR review with **Omabot**: the hardest part isn't code comprehension, but **simulating human pacing so the bot doesn't trip GitHub's rate limits**—constantly telling the agent to slow down. **Walden Yan** also chimed in on using **Devin** asynchronously over the holidays to knock out ambitious rewrites, game prototypes, and research in the background.

**Why it matters**: As coding agents move into round-the-clock QA, triage, and maintenance, external platform constraints—verification sandboxes and API rate limits on collaboration hosts like GitHub—are becoming the real throttle on engineering autonomy.

**Sources**: [AI.Engineer: @poteto on putting Cursor (@build) on post-release bug duty](https://x.com/AIE/status/2136190183121002899)
[DHH: Simulating human pacing for Omabot to avoid GitHub rate limits](https://x.com/dhh/status/2136112455491481601)
[Walden Yan: Running ambitious engineering tasks asynchronously with Devin over the holidays](https://x.com/walden_yan/status/2135930878408986901)

[![@poteto at Code Summit on Cursor (@build) post-release bug duty](/images/twitter-hots/2026-12-25/09-cursor-build-bug-duty.jpg)](https://x.com/AIE/status/2136190183121002899)

---

## 10. Senior Engineer Identity Loss, "AI Slop" in Context, and the Widening Open-Weight Gap

A sharp cultural and strategic debate swept developer X over the past 24 hours:
- **Craftsman identity vs. tractors**: **@poteto** observed that senior engineers who spent a lifetime honing hand-coding craft naturally feel a sense of identity loss, but quoted the line: *"a bunch of idiots with tractors will outperform one expert with a scythe."* Pointing out that the vulnerabilities teams fought all year came from expert human code, she argued for using agents maximally to rewrite software to a higher standard with stronger languages, testing, and verification.
- **Six-month warning & pre-AI reality check**: **Theo** warned bluntly that anyone who still believes their hand-written code beats agents on the majority of work risks being unemployed within six months. **dax (@thdxr)** posted a screenshot of tangled, real pre-AI human code he once had to debug to put "AI slop" complaints into perspective—while also joking that three to four months of "agent addiction" has left his team perpetually run-down.
- **Open-weight lag**: In a separate post, Theo pointed out that **10 frontier model lines (13 models total including Opus 5.5, Astra 6.2, and Fable 5.1)** now sit ahead of the strongest open-weight model.

**Why it matters**: The conversation has moved past whether AI can write code to two harder questions: how engineers pivot their value toward architecture, testing, and verification, and where open-weight models can stay indispensable as closed frontier labs widen their lead.

**Sources**: [@poteto: Senior engineer identity loss and raising software quality with agents](https://x.com/poteto/status/2135926240011817284)
[Theo: Why believing your code beats agents risks obsolescence within 6 months](https://x.com/theo/status/2135994456889549041)
[dax: Real pre-AI human code putting "AI slop" in perspective](https://x.com/thdxr/status/2136156087531327677)
[dax: Agent addiction taking a toll on team health](https://x.com/thdxr/status/2135934510151680297)
[Theo: 10 frontier model lines (13 models) now ahead of the best open-weight model](https://x.com/theo/status/2136178998392803736)

[![Real pre-AI human legacy code shared by dax](/images/twitter-hots/2026-12-25/10-pre-ai-code-slop.jpg)](https://x.com/thdxr/status/2136156087531327677)
