---
layout: post
title: "AI Twitter Hots · 2026-12-24"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Claude Code, Boris Cherny, Claude, Claude Opus 5.6, Anthropic, Lean, GLM-5.4, Z.ai, Loop Transformer, OpenAI, GPT-Ada, Agents API, Codex, Sam Altman, Devin, Cognition, OpenCode, Code Mode, SubQ Savant, Google Antigravity, Gemini Helium, Gemini Neon, Google DeepMind, Rex, Mitchell Hashimoto, Lua, T3 Code, Atlassian, GitHub, Git 2.98, gh secure, Linear, Replit, Sherlock, Exa for Open Source, Microsoft Security
lang: en
permalink: /2026/12/24/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-24
issue: 101
item_count: 10
headline: "Claude Code creator shares 12 new workflows; Z.ai open-weights Loop Transformer flagship GLM-5.4; Devin offers 30 free days for ChatGPT users as OpenCode defaults to Code Mode"
highlights:
  - label: "Coding workflows shift to cloud autonomy and code-native tools"
    text: "Claude Code creator Boris Cherny shared 12 updated habits—doing 95% of work in cloud Projects and scheduled Routines with end-to-end verification and minimal scaffolding; OpenCode published its Code Mode architecture ahead of making it the default, replacing bloated upfront tool registries with code execution."
  - label: "Model architectures and product surfaces expand fast"
    text: "Z.ai open-weighted GLM-5.4, its first flagship model built on the Loop Transformer architecture, echoing wider discussions on latent-space reasoning; OpenAI showcased GPT-Ada animating editable worlds, shipped three prebuilt engineering agents in Agents API beta, and upgraded stereo audio generation in Codex."
  - label: "Aggressive developer incentives meet pragmatic systems engineering"
    text: "Cognition offered ChatGPT users 30 days of free Devin usage up to Devin Max; Linear launched free review-agent credits, GitHub shipped Git 2.98 and gh secure, and Exa committed $1.2M to open-source maintainers—while Theo and Mitchell Hashimoto shared grounded lessons from SQLite storage tuning and embedded Lua."
products: [Claude Code, Claude, Anthropic, GLM-5.4, Z.ai, OpenAI, GPT-Ada, Codex, Devin, Cognition, OpenCode, Google Antigravity, Gemini Helium, Gemini Neon, Rex, T3 Code, GitHub, Linear, Replit, Exa]
stats:
  - value: "95%"
    caption: "Share of work Claude Code creator Boris Cherny now does in Projects (with the remaining 5% in Slack Tag)"
  - value: "106T"
    caption: "Total tokens processed by OpenCode Go during its promo period across 144.7K users"
  - value: "$1.2M"
    caption: "Total cash and credits committed by Exa for Open Source to sponsor maintainers"
stat:
  value: "95%"
  caption: "Share of work Claude Code creator Boris Cherny now does in Projects (with the remaining 5% in Slack Tag)"
---

Thursday's X timeline delivered a remarkably dense snapshot of AI coding engineering at the close of 2026: Claude Code creator Boris Cherny laid out 12 updated workflow habits, OpenCode explained its shift to making Code Mode the default, and OpenAI brought its internal PR review and CI diagnosis agents into the Agents API beta. Meanwhile, Z.ai open-weighted its Loop Transformer flagship GLM-5.4, Devin opened a rare 30-day free tier for ChatGPT users, Google Antigravity marked its first year, and GitHub, Linear, Replit, Rex, and T3 Code shipped concrete updates for real-world engineering teams.

---

## 1. Claude Code & Anthropic: Boris Cherny details 12 updated workflows; mobile widgets and Lean formal math library launch

Claude Code creator **Boris Cherny** published an extensive thread breaking down how his Claude Code workflow in late 2026 has evolved completely from a year ago:

- **95% in Projects, 5% in Slack Tag, running in the cloud**: Rather than juggling terminal tabs and local git worktrees, he moved virtually all development to the cloud about six months ago—letting Claude orchestrate subagents unattended for hours, days, or weeks while reserving local sessions only for local-only tasks.
- **Auto mode everywhere + end-to-end verification**: A second Claude evaluates tool permissions automatically; his most durable tip remains giving Claude a way to verify its work end-to-end (built-in cloud iOS simulator, Chrome extension, or Docker services) via nested `verify` skills inside `.claude/skills/`.
- **Heavy use of Routines and automated code review**: Weekly scheduled Routines delete dead code, fuzz the app for crashes, fix flaky tests, trim bundle sizes, and speed up CI. Inside Anthropic, most code reviews, PR stewarding, and approvals are now handled by Claude.
- **Less scaffolding, bigger prompts**: In follow-up replies, he advised developers to start by deleting stale `CLAUDE.md` scaffolding and graph MCPs before adding anything back, document principles and threat models in `docs/PRODUCT.md`, `DESIGN.md`, and `SECURITY.md`, ask Opus 5.6 for tasks that feel "too hard," and request interactive artifacts and explanatory videos to unpack complex systems.

The thread spread rapidly across developer circles, with builders urging peers to feed it straight to their coding agents to extract immediate workflow upgrades. On the same day, Anthropic upgraded **Claude widgets** on iPhone and Android (letting users ask Opus 5.6 for custom styles and pin widgets to the Lock Screen, Control Center, or Action button) and published mathematician David Jordan's write-up on formalizing quantum topology in **Lean**.

**Why it matters**: Hearing the creator of Claude Code move from local CLI tabs to cloud Projects, scheduled Routines, and end-to-end verification loops clarifies where top AI engineering teams actually spend their effort now—less on typing patches, more on verification harnesses, threat models, and high-level delegation.

**Sources & links**: [Boris Cherny: How I use Claude Code today (12-part thread)](https://x.com/bcherny/status/2135821781680509089)
[Boris Cherny: 1/ 95% in Projects, 5% in Tag](https://x.com/bcherny/status/2135821783450460597)
[signulll: Send this thread to your agent for 3 actionable takeaways](https://x.com/signulll/status/2135830521242669242)
[Claude: Updated iPhone and Android widgets](https://x.com/claudeai/status/2135828725987987575)
[Anthropic: Formalizing quantum topology in Lean](https://x.com/AnthropicAI/status/2135847190467641383)

[![Boris Cherny showcasing Claude Code Projects workflow](/images/twitter-hots/2026-12-24/01-claude-code-bcherny-projects.jpg)](https://x.com/bcherny/status/2135821783450460597)

---

## 2. Z.ai: Open-weights flagship GLM-5.4 on Loop Transformer architecture, echoing latent-reasoning debates

**Z.ai** (Zhipu AI) officially open-weighted its flagship model **GLM-5.4** (publishing both `zai-org/GLM-5.4` and `GLM-5.4-BF16` on Hugging Face). It is the lab's first flagship model built on the **Loop Transformer** architecture and ships with day-one deployment support across **SGLang, vLLM, TokenSpeed, and Transformers**.

The architectural choice landed right alongside a parallel debate on X: commentators cited reporting that OpenAI's GPT-Ada may also exemplify looped transformers—reusing the same layers multiple times so a model can think harder without emitting extra tokens—while **swyx** highlighted how latent-space reasoning ("neuralese") outperforms explicit Chain of Thought and raises new alignment and observability questions.

**Why it matters**: Bringing Loop Transformer from research papers and closed-model speculation into a production-ready open-weight flagship—complete with SGLang and vLLM support—lets engineering teams benchmark iterative depth reasoning directly on real coding and agent workloads.

**Sources & links**: [Z.ai: GLM-5.4 is now open-weight on Loop Transformer](https://x.com/Zai_org/status/2135764857261838341)
[swyx: On neuralese vs. Chain of Thought](https://x.com/swyx/status/2135582415393566933)
[kimmonismus: Looped transformers and GPT-Ada](https://x.com/kimmonismus/status/2135419227972472993)

[![Z.ai open-weights GLM-5.4 flagship model](/images/twitter-hots/2026-12-24/02-glm-5-4-loop-transformer.jpg)](https://x.com/Zai_org/status/2135764857261838341)

---

## 3. OpenAI & Codex: Agents API beta adds three prebuilt engineering agents, GPT-Ada animates worlds, Codex upgrades stereo audio, and Sam Altman proposes a federal AI agency

OpenAI made waves across developer tooling, multimodal showcases, and AI governance over the past 24 hours:

- **Three prebuilt engineering agents in Agents API beta**: Distilling how OpenAI's own engineers review pull requests and hunt down flaky tests, OpenAI Developers introduced three customizable prebuilt agents for **CI diagnosis, code review, and security review**.
- **GPT-Ada & code-driven animation**: OpenAI and Greg Brockman previewed *Animating worlds*, showing artists collaborating with Voyager model **GPT-Ada** to build and refine fully editable animations via coding and tool use—preserving fine-grained control from scene lighting to facial timing. OpenAI's Thibault Sottiaux summed it up: "Code can do it all in the hands of a skilled operator."
- **Upgraded sound generation in ChatGPT and Codex**: Developers can now generate and layer realistic stereo SFX, ambience, instrumental music, and speech for games, videos, and interactive worlds.
- **Sam Altman calls for a federal AI agency**: Writing that frontier models are now smarter than people in important ways and noting OpenAI has slowed capability gains to prioritize safety, Altman proposed a federal agency with a dual mandate—preventing catastrophic harm while ensuring broad access—focused strictly on frontier labs with capability limits backed by safety cases.

**Why it matters**: Packaging CI diagnosis, code review, and security review as first-class Agents API templates—alongside richer multimedia generation inside Codex—shows frontier labs turning their internal engineering playbooks directly into developer platform primitives.

**Sources & links**: [OpenAI Developers: Three prebuilt engineering agents in Agents API beta](https://x.com/OpenAIDevs/status/2135824420178682339)
[OpenAI: Animating worlds collaboratively with GPT-Ada](https://x.com/OpenAI/status/2135793003688288338)
[OpenAI Developers: Improved stereo sound generation in ChatGPT and Codex](https://x.com/OpenAIDevs/status/2135893530501685493)
[Sam Altman: Five principles for a federal AI agency](https://x.com/sama/status/2135841878721589325)
[Thibault Sottiaux: Code can do it all](https://x.com/thsottiaux/status/2135837162646167813)

[![OpenAI Agents API beta prebuilt engineering agents preview](/images/twitter-hots/2026-12-24/03-openai-agents-api-gpt-ada.jpg)](https://x.com/OpenAIDevs/status/2135824420178682339)

---

## 4. Devin (Cognition): 30 days of free usage for ChatGPT subscribers, up to a Devin Max plan

**Cognition** rolled out a holiday offer giving ChatGPT users **30 days of free Devin usage**—up to the equivalent of a **Devin Max** plan, powered by GPT models—by connecting their ChatGPT account before January 3. Nader Dabit noted this is the first time Cognition has offered a free tier like this, and also launched *Return Offer*, a startup-fundraising mini-game awarding up to $5,000 in Devin credits.

**Why it matters**: Offering a month of Max-level autonomous coding usage directly to ChatGPT's subscriber base underscores how intensely cloud coding agents are competing to win developer habits and convert paid AI users into daily agent workflows.

**Sources & links**: [Cognition: Free Devin for ChatGPT users](https://x.com/cognition/status/2135827449904861296)
[Nader Dabit: First time offering 30 days free to all ChatGPT subscribers](https://x.com/dabit3/status/2135830462530568291)
[Nader Dabit: Return Offer game for up to $5,000 in Devin credits](https://x.com/dabit3/status/2135885136986058957)

[![Devin 30 days free for ChatGPT users announcement](/images/twitter-hots/2026-12-24/04-devin-free-chatgpt.jpg)](https://x.com/cognition/status/2135827449904861296)

---

## 5. OpenCode: Prepares to flip Code Mode on by default; SubQ Savant 1.4/1.5 lands on OpenCode Go after 106T-token promo

Ahead of making **Code Mode** the default in **OpenCode**, the team published a detailed technical write-up (`anoma.ly/notes/codemode`) explaining why standard upfront tool registries break down at scale: registering hundreds of tools upfront is like launching every app on your computer at boot—it bloats context and degrades tool selection, while step-by-step tool calls add model round-trips to multi-step data pipelines. With Code Mode, agents write and run code to compose tools directly. Co-founder Dax Raad (`@thdxr`) praised the team's implementation as exceptionally smooth.

On the same day, OpenCode announced that **SubQ Savant 1.4 and 1.5** are live in **OpenCode Go**, revealing **106T tokens** processed across **144.7K users** during the recent promo period.

**Why it matters**: Treating code execution rather than static tool schemas as the primary agent interface is rapidly becoming a core pattern for open-source coding agents—taming MCP/tool sprawl while speeding up complex multi-step workflows.

**Sources & links**: [OpenCode: Code Mode architecture write-up ahead of making it default](https://x.com/opencode/status/2135839794999496852)
[Dax Raad: Praising Code Mode in OpenCode](https://x.com/thdxr/status/2135847572350648739)
[OpenCode: SubQ Savant 1.4 & 1.5 available in OpenCode Go (106T tokens)](https://x.com/opencode/status/2135888503557042251)

[![SubQ Savant 1.4 and 1.5 launch in OpenCode Go](/images/twitter-hots/2026-12-24/05-opencode-codemode-savant.jpg)](https://x.com/opencode/status/2135888503557042251)

---

## 6. Google Antigravity & DeepMind: Year-one review and Gemini Helium + Neon building a 3D basketball dashboard

**Google Antigravity** published its **2026 Year in Review**, tracing its first year from early prototypes to agents spanning phone, desktop, and CLI across hundreds of releases, with more planned for 2027.

Alongside the milestone, **Google DeepMind** showcased a two-model workflow: **Gemini Helium** analyzed raw basketball game footage to log shots, timestamps, and stats, and **Gemini Neon** then built an interactive 3D-court dashboard inside Google Antigravity with per-player filtering. DeepMind also recapped how Antigravity expanded into everyday scientific research in 2026, assisting with literature analysis, chemical data, drug candidates, and human DNA studies.

**Why it matters**: Pairing a fast multimodal perception model with a coding model inside one agent environment demonstrates a practical division of labor—and shows Antigravity stretching beyond standard software repos into scientific and visual computing.

**Sources & links**: [Google DeepMind: Gemini Helium + Neon building a 3D basketball dashboard in Antigravity](https://x.com/GoogleDeepMind/status/2135754506176516497)
[Google Antigravity: 2026 Year in Review](https://x.com/antigravity/status/2135831337936265483)
[Google DeepMind: Antigravity for everyday research in 2026](https://x.com/GoogleDeepMind/status/2135813347052536029)

[![Gemini Helium and Neon building an interactive 3D basketball dashboard in Google Antigravity](/images/twitter-hots/2026-12-24/06-google-antigravity-helium-neon.jpg)](https://x.com/GoogleDeepMind/status/2135754506176516497)

---

## 7. Rex (Mitchell Hashimoto): Post-1.0 embedded Lua performance gains and why agents excel at Lua

**Mitchell Hashimoto** shared four benchmark charts detailing major performance and resource-usage improvements to **Rex**'s embedded **Lua** runtime since 1.0, covering configuration, scripting, custom blocks, and event handling.

He explained why Lua shines as an extensibility layer in the agent era: coding agents write Lua effortlessly, it needs no compile step, supports runtime reloading, and is trivial to share—making it ideal for rapid prototyping. On security, Lua runs sandboxed inside a memory-safe host language and is executed via an external process further isolated by OS primitives such as Linux cgroups. He also noted that undergraduate OS and compiler courses remain two of the highest-leverage skills in modern systems work.

**Why it matters**: As developer tools increasingly ask how to let agents extend software safely at runtime, Hashimoto's design offers a crisp blueprint: a lightweight, hot-reloadable, tightly sandboxed scripting layer beats heavy compiled plugin architectures for agent-driven customization.

**Sources & links**: [Mitchell Hashimoto: Rex embedded Lua performance and sandboxing improvements](https://x.com/mitchellh/status/2135824068561801706)

[![Mitchell Hashimoto's Rex embedded Lua benchmark improvements](/images/twitter-hots/2026-12-24/07-rex-lua-performance.jpg)](https://x.com/mitchellh/status/2135824068561801706)

---

## 8. T3 Code & Theo: Atlassian confirms broad internal adoption; Opus, Astra, and Neon hit a 30% ceiling on SQLite optimization

Open-source coding client **T3 Code** picked up a notable enterprise endorsement as Atlassian engineers confirmed widespread internal adoption and praised the team's PR review and merge speed, prompting founder **Theo** to celebrate "T3 Code 🤝 Atlassian."

Even more instructive was Theo's engineering post-mortem on cutting T3 Code's SQLite storage footprint by **~80%** for heavy users in nightly builds (alongside a labs toggle to prune old tool-call outputs). When he asked **Opus, Astra, and Neon** to propose optimizations, the best they managed was ~30% with heavy compromises. Reaching 80% still required profiling actual storage usage, instrumenting custom debug telemetry, reading the code directly, forming hypotheses, and validating them in isolated test environments.

**Why it matters**: On the same day grand predictions about the "last human commit" made the rounds, Theo's SQLite case study drew a clear, empirical line around current frontier models: feature generation is largely automated, but deep systems optimization still depends on human profiling, measurement, and architectural judgment.

**Sources & links**: [Theo: Why Opus, Astra, and Neon topped out at ~30% on SQLite storage optimization](https://x.com/theo/status/2135899342976512427)
[Theo: ~80% SQLite space reduction live in T3 Code nightly](https://x.com/theo/status/2135891929061863631)
[Theo: T3 Code 🤝 Atlassian](https://x.com/theo/status/2135839812766884200)
[Tyler Brown: Confirming broad T3 Code usage at Atlassian](https://x.com/TylerBrownAT/status/2135716540943323342)

[![Theo's T3 Code SQLite storage reduction comparison](/images/twitter-hots/2026-12-24/08-t3-code-sqlite-optimization.jpg)](https://x.com/theo/status/2135891929061863631)

---

## 9. GitHub, Linear & Replit: Git 2.98 and `gh secure`, Linear review-agent credits, and Replit's Sherlock security agent

Three major developer platforms rolled out workflow and security upgrades over the past 24 hours:

- **GitHub**: Highlighted **Git 2.98**, which speeds up pushes to large repositories and improves alternates object-sharing performance as the project prepares for Git 3.0; also released **`gh secure`**, a free GitHub Security Lab CLI extension that enables five repository security settings—including branch protection, secret scanning, Dependabot, and CodeQL—in a single command.
- **Linear**: Announced **$10 in free credits per seat** ($100 minimum, up to $10,000 per workspace; valid for 30 days) for **Linear's code review agent**.
- **Replit**: Published Part 1 of *Self-Driving Security at Replit*, detailing **Sherlock**, its internal AI security agent that investigates alerts within a minute for as little as $1 in tokens across 100M+ security signals per second—and separately added one-click import for **Claude Artifacts**.

**Why it matters**: As AI accelerates code generation, fast large-repo pushes, one-command repository hardening, automated code review, and dollar-scale alert triage are rapidly becoming baseline guardrails for modern engineering orgs.

**Sources & links**: [GitHub: Highlights from Git 2.98](https://x.com/github/status/2135563551267815872)
[GitHub: gh secure CLI extension](https://x.com/github/status/2135891963798765935)
[Linear: Free credits for Linear's code review agent](https://x.com/linear/status/2135866379119280206)
[Replit: Inside Sherlock, Replit's internal AI security agent](https://x.com/Replit/status/2135782498957177041)
[Replit: One-click Claude Artifacts import](https://x.com/Replit/status/2135827793313476991)

[![Summary card of GitHub, Linear, and Replit engineering updates](/images/twitter-hots/2026-12-24/09-github-linear-replit-devtools.jpg)](https://x.com/github/status/2135563551267815872)

---

## 10. Exa for Open Source & Agentic Security: Exa pledges $1.2M to maintainers; Satya Nadella on the attacker-agent alignment problem

AI search infrastructure company **Exa** announced **Exa for Open Source** (`exa.ai/oss`), committing **$1.2M in cash and credits** to sponsor open-source maintainers who keep foundational developer tooling running.

On the security front, Microsoft CEO **Satya Nadella** highlighted Microsoft Security's new report (*Behind the prompts: What agentic attackers' own conversations reveal*), framing the **"attacker-agent alignment problem"**: attackers can use agents to start fires, but struggle to control how those fires spread—making machine-speed defensive primitives essential to keep defenders ahead.

**Why it matters**: Direct million-dollar sponsorship for open-source maintainers alongside cloud-scale analysis of real-world agentic attacks underscores two foundational pillars for 2027: sustaining the open-source commons and defending software infrastructure at machine speed.

**Sources & links**: [Exa: Announcing Exa for Open Source ($1.2M in cash and credits)](https://x.com/ExaAILabs/status/2135805786194686141)
[Satya Nadella: On the attacker-agent alignment problem](https://x.com/satyanadella/status/2135897554567184725)

[![Exa for Open Source $1.2M sponsorship announcement](/images/twitter-hots/2026-12-24/10-exa-oss-agent-security.jpg)](https://x.com/ExaAILabs/status/2135805786194686141)
