---
layout: post
title: "AI Twitter Hots · 2026-12-19"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Gemini 4 Helium, Google DeepMind, Antigravity, GitHub Copilot, Grok Build, Perplexity, Meta, Muse Glimmer 1.5, OpenAI, Etched, Kimi-K3, MLA kernel, Skydive, GPT-6.3 Astra, GPT-Live-1.2, Codex, Anthropic, FlashProve, Rattle, Vercel, Token Pass, OpenCode, LiteLLM, Grok Bot, Cua Driver Live, OpenClaw, CoreWeave, DexTutor
lang: en
permalink: /2026/12/19/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-19
issue: 96
item_count: 11
headline: "Google ships Gemini 4 Helium across coding tools; Meta open-sources 30B local coding model Muse Glimmer 1.5; OpenAI and Etched hit 97% of ceiling on a custom-chip kernel in 28 hours"
highlights:
  - label: "Gemini 4 Helium rollout"
    text: "Google DeepMind launched Gemini 4 Helium for speed and efficiency across coding and complex workflows, landing day-one in Google Antigravity, GitHub Copilot, Grok Build, and Perplexity—matching Gemini Hydrogen's top intelligence score in Antigravity with over 40% fewer output tokens and up to 2x faster coding turns."
  - label: "Meta Muse Glimmer 1.5"
    text: "Meta open-sourced Muse Glimmer 1.5, a 30B Apache 2.0 agentic and coding model with muse-inference for local deployment. Using 4-bit weights and a compressed KV cache, it fits 1M+ tokens of context into 32GB on supported Macs or single consumer GPUs."
  - label: "OpenAI × Etched kernel"
    text: "Working with Etched on custom chip architecture outside its training data, OpenAI's models built a Kimi-K3 MLA kernel from scratch and optimized it to 97% of its estimated performance ceiling in 28 hours."
products: [Google DeepMind, Gemini 4 Helium, Google Antigravity, Meta, Muse Glimmer 1.5, OpenAI, Etched, Anthropic, FlashProve, Rattle, Vercel, OpenCode, LiteLLM, Grok Bot, Cua, OpenClaw, CoreWeave, DexTutor]
stats:
  - value: "97%"
    caption: "Estimated performance ceiling reached in 28 hours by OpenAI's AI-built Kimi-K3 MLA kernel on Etched's custom chip"
  - value: "1M+"
    caption: "Context window tokens Muse Glimmer 1.5 fits in 32GB on supported local hardware"
  - value: "11"
    caption: "Discussions curated in this issue"
stat:
  value: "97%"
  caption: "Estimated performance ceiling reached in 28 hours by OpenAI's AI-built Kimi-K3 MLA kernel on Etched's custom chip"
---

Saturday's timeline brought a dense wave of model releases and systems-engineering milestones. Fast, cost-efficient workhorse models took center stage: Google DeepMind dropped Gemini 4 Helium with day-one rollouts across Google Antigravity, GitHub Copilot, Grok Build, and Perplexity, while Meta open-sourced Muse Glimmer 1.5—a 30B Apache 2.0 local coding and agentic model that packs 1M+ tokens of context into 32GB of memory using 4-bit weights and a compressed KV cache.

Deep infrastructure and research updates landed right alongside them. OpenAI and Etched revealed that OpenAI's models wrote a Kimi-K3 MLA kernel from scratch on Etched's out-of-distribution custom chip architecture and optimized it to 97% of its estimated performance ceiling in 28 hours. OpenAI also shipped Windows support for Skydive (computer), detailed how Codex agents profiled ChatGPT's new MDX-based Intelligent UI stack to cut >2x server CPU overhead down to low single digits, launched GPT-Live-1.2 with live video input, and published early findings warning that researchers already struggle to tell what key decisions Codex made. Meanwhile, Anthropic open-sourced a 30x faster update to its provable-inference prototype FlashProve, even as its Dec 17 formal-verification language preview Rattle continued driving developer tests and a 191 KB WebAssembly browser compiler.

Across developer tooling and adjacent frontiers, Vercel opened its $5/month Token Pass (up to $100 in ZDR tokens for any coding agent) to Hobby users; OpenCode v2.6.0 shipped LiteLLM Enterprise integration with Okta SSO and team-scoped budgets; Grok Bot 1.13.1 rolled out editable, rollbackable skill files and point-and-chat in the composer; Cua Driver Live launched an open-source realtime computer-use alternative to Skydive; CoreWeave joined ClawHub with serverless Kimi/DeepSeek/Qwen inference and Agent Lens observability; and DexTutor showed coding agents teaching dual five-fingered robots and outperforming human teleoperators in simulation.

## Today's Picks

## 1. Google DeepMind launches Gemini 4 Helium across Antigravity, GitHub Copilot, Grok Build, and Perplexity

Google DeepMind officially dropped Gemini 4 Helium, a model engineered for speed and efficiency across coding, reasoning, and multi-step workflows. It introduces a minimal thinking level for fast, simple requests, cleaner code edits, and becomes the default model for the Gemini agent inside the Gemini app.

Ecosystem adoption arrived immediately on day one. Google Antigravity rolled Helium out to all users, noting that at High thinking it matches Gemini Hydrogen's top score on the Artificial Analysis Intelligence Index while using over 40% fewer output tokens, and completes coding turns up to 2x faster at Extra High in internal tests—illustrated by a `/swarm` demo where 25 Gemini Helium subagents playtested a game and flagged bugs for Gemini Neon to fix. GitHub Copilot made Gemini Helium generally available across the Copilot app, CLI, and VS Code; Grok Build added it at $1.50/M input and $7.50/M output tokens; and Perplexity launched it across Ask and Computer modes, reporting a 43% higher score at Extra High reasoning (23.3% vs. 16.3%) at 32% lower cost than Claude Opus 5.5 on its internal Frontier Knowledge Work benchmark.

**Why it matters**: As coding agents move from single-turn chat to high-concurrency subagent swarms and long tool-calling loops, making near-frontier intelligence default at flash-class latency and lower token burn dramatically expands what teams can run continuously.

**Source links**: [Google DeepMind: Dropping Gemini Helium](https://x.com/GoogleDeepMind/status/2133963958016999919)
[Google DeepMind: Minimal thinking level and platform rollout](https://x.com/GoogleDeepMind/status/2133963961175314607)
[Google Antigravity: Gemini Helium rollout and /swarm speedups](https://x.com/antigravity/status/2133990061561553301)
[Google DeepMind: 25 Gemini Helium subagents running QA in Antigravity](https://x.com/GoogleDeepMind/status/2134045838598893973)
[Google: Gemini Helium coding demo, disco edition](https://x.com/Google/status/2134039753381285922)
[GitHub: Gemini Helium generally available in GitHub Copilot](https://x.com/github/status/2134003867952034236)
[Grok Build: Gemini Helium live with API pricing](https://x.com/build/status/2134069587792781466)
[Perplexity: Frontier Knowledge Work benchmark vs. Claude Opus 5.5](https://x.com/perplexity_ai/status/2134086822766759970)
[Aravind Srinivas: Helium pareto gains on Perplexity](https://x.com/AravSrinivas/status/2134088356174921739)
[Haider: Gemini 4 Helium cost and speed breakdown](https://x.com/haider1/status/2134012070731428179)

[![Google DeepMind launches Gemini 4 Helium](/images/twitter-hots/2026-12-19/01-gemini-helium.jpg)](https://x.com/GoogleDeepMind/status/2133963958016999919)

---

## 2. Meta open-sources Muse Glimmer 1.5: 30B Apache 2.0 local coding model fitting 1M+ context in 32GB

Meta released Muse Glimmer 1.5, a 30B open-weights model under the Apache 2.0 license with weights available on dev.meta.ai and Hugging Face, alongside `muse-inference`, an open-source local inference package tuned for the model.

In a thread detailing the release, Alexandr Wang explained that Muse Glimmer 1.5 retains Glimmer 1.0's 30B architecture while being fully retrained for agentic and coding workloads, running locally on a supported Mac or a PC with a single consumer GPU. It uses shorter reasoning traces and fewer tool calls, accelerates generation with dflash-2, and pairs 4-bit weights with a compressed KV cache to fit 1M+ tokens of context into 32GB on supported hardware—enough headroom for large repositories and long tool histories. DHH praised the benchmark leaps as a major open-weight comeback for Meta.

**Why it matters**: Local coding models have long hit a wall on large repos and long agent sessions due to VRAM and context limits; packing a capable 30B model, 1M+ context, and an Apache 2.0 license into 32GB consumer hardware makes private, zero-egress local coding agents genuinely practical.

**Source links**: [AI at Meta: Releasing Muse Glimmer 1.5 and muse-inference](https://x.com/AIatMeta/status/2134035004175028414)
[Alexandr Wang: Muse Glimmer 1.5 overview (1/3)](https://x.com/alexandr_wang/status/2134033542409601057)
[Alexandr Wang: 4-bit weights, compressed KV cache, and 1M+ context in 32GB (2/3)](https://x.com/alexandr_wang/status/2134033545391681651)
[Alexandr Wang: dflash-2, muse-inference, and Apache 2.0 weights (3/3)](https://x.com/alexandr_wang/status/2134033548860620803)
[DHH: Meta's open-weight benchmark leap](https://x.com/dhh/status/2134049450565730733)

[![Meta open-sources 30B local coding model Muse Glimmer 1.5](/images/twitter-hots/2026-12-19/02-meta-muse-glimmer-1-5.jpg)](https://x.com/AIatMeta/status/2134035004175028414)

---

## 3. OpenAI × Etched: AI builds a Kimi-K3 MLA kernel from scratch in 28 hours to 97% of custom-chip ceiling

OpenAI shared early results from its collaboration with AI inference chipmaker Etched: working on Etched's custom chip architecture—which was completely outside the models' training data—OpenAI's models wrote a Kimi-K3 MLA (Multi-head Latent Attention) kernel from scratch and optimized it to 97% of its estimated performance ceiling in 28 hours.

Etched confirmed the joint effort to accelerate inference on its first-gen hardware. OpenAI highlighted the milestone as evidence that frontier models can dramatically speed up software bring-up for new hardware architectures and accelerate the infrastructure that runs AI itself.

**Why it matters**: For custom AI silicon, the hardest moat is rarely tape-out—it is hand-tuned kernels and compiler maturity; reaching 97% of theoretical performance in 28 hours on an unseen chip architecture signals that AI could reshape the software economics of alternative hardware.

**Source links**: [OpenAI: 97% ceiling Kimi-K3 MLA kernel in 28 hours with Etched](https://x.com/OpenAI/status/2134053666172940345)
[Etched: Accelerating first-gen hardware inference with OpenAI](https://x.com/Etched/status/2134054038295675020)

[![OpenAI and Etched optimize a Kimi-K3 MLA kernel in 28 hours](/images/twitter-hots/2026-12-19/03-openai-etched-kernel.jpg)](https://x.com/OpenAI/status/2134053666172940345)

---

## 4. OpenAI four-part wave: Skydive on Windows, ChatGPT Intelligent UI profiled by Codex, GPT-Live-1.2, and Codex human-oversight research

OpenAI shipped a packed slate of developer updates and research findings. On the agent and multimodal side, OpenAI Developers announced Windows support for Skydive (computer), demoed by GPT-6.3 Astra, and released GPT-Live-1.2 in the API with live video input (camera feeds or shared screens) and 10 new voices. Meanwhile, Thibault Sottiaux polled developers on what would make their team instantly switch to GPT-6.3 Astra.

On the systems-engineering front, OpenAI broke down ChatGPT's "Intelligent UI," an MDX-like response format (Markdown + JSX layout primitives + JS state) with a streaming server-side compiler that supplies implicit closing tags so interactive UI renders as tokens arrive while keeping model-generated JS sandboxed. Putting the compiler, runtime, and renderer on every request's critical path initially more than doubled server CPU usage; Codex agents profiled different parts of the stack in parallel, helping engineers land dozens of optimizations in days and cut the incremental CPU cost down to a low single-digit percentage.

In parallel, OpenAI published early research on human oversight of AI-assisted research based on internal usage and interviews with researchers and program managers, candidly noting that even today it is not always easy for researchers to determine what choices Codex made on consequential design decisions.

**Why it matters**: Pairing a real production win—Codex profiling away a >2x CPU regression—with an explicit admission that researchers already struggle to audit Codex's decisions captures the defining tension of autonomous coding: massive velocity alongside a growing comprehension gap.

**Source links**: [OpenAI Developers: Skydive (computer) now supports Windows](https://x.com/OpenAIDevs/status/2134039628982423836)
[OpenAI Developers: How ChatGPT's Intelligent UI was built](https://x.com/OpenAIDevs/status/2133972228052074998)
[OpenAI Developers: Codex agents profiling ChatGPT's CPU regression](https://x.com/OpenAIDevs/status/2133972242383986873)
[OpenAI Developers: GPT-Live-1.2 with live video input in the API](https://x.com/OpenAIDevs/status/2133961438960185593)
[OpenAI: Early findings on human oversight of AI-assisted research](https://x.com/OpenAI/status/2134016302587035725)
[Thibault Sottiaux: What would make your team insta-switch to GPT-6.3 Astra?](https://x.com/thsottiaux/status/2134008577266188647)

[![OpenAI announces Windows support for Skydive](/images/twitter-hots/2026-12-19/04-openai-skydive-windows.jpg)](https://x.com/OpenAIDevs/status/2134039628982423836)

---

## 5. Anthropic open-sources 30x faster FlashProve for provable inference, while Rattle formal-verification language sparks community builds

Anthropic unveiled a major update to FlashProve, its open-source research prototype for provable inference (`anthropics/FlashProve` on GitHub). Designed to verify that a model provider is actually running the model it claims, the updated prototype is up to 30x more efficient, can prove that safeguards were applied, and keeps the underlying model architecture private.

In parallel, Anthropic's formal-verification language preview Rattle (`anthropics/rattle`, published on GitHub on Dec 17) continued dominating developer discussion over the past 24 hours. Built as a Rust-like language aimed at verifying programs with mathematical proofs all the way down to machine-code bytes, its README explicitly warns that it is unmaintained, unaudited, and not for production. Even so, builders rushed to experiment: Pietro Schirano remarked that Rattle may be the first AI-made programming language used at scale, and `@RattleClient` compiled the zero-dependency `rattle-svm` Rattle-to-Solana compiler into a 191 KB WebAssembly binary that verifies and compiles contracts right in the browser.

**Why it matters**: FlashProve tackles trust at the inference layer—proving which model and safeguards actually ran—while Rattle explores mathematical proof-checking as a guardrail for AI-generated systems code, pointing toward a future where verification scales alongside generation.

**Source links**: [Anthropic: 30x faster FlashProve for provable inference](https://x.com/AnthropicAI/status/2133985631860846733)
[Anthropic: FlashProve open-source prototype on GitHub](https://x.com/AnthropicAI/status/2133985633127514548)
[Pietro Schirano: Rattle as the first AI-made coding language used at scale](https://x.com/skirano/status/2134012150595117219)
[RattleClient: 191 KB WebAssembly Rattle-to-Solana browser compiler](https://x.com/RattleClient/status/2134092752543506769)
[Community discussion: Testing Anthropic's Rattle research preview](https://x.com/wy_ones/status/2134095472185000087)

[![Anthropic updates and open-sources FlashProve](/images/twitter-hots/2026-12-19/05-anthropic-flashprove.jpg)](https://x.com/AnthropicAI/status/2133985631860846733)

---

## 6. Vercel launches $5/month Token Pass on Hobby: up to $100 in ZDR tokens for any coding agent

Vercel opened its Token Pass to Hobby-tier developers starting at $5/month for up to $100 in tokens. The plan includes Zero Data Retention (ZDR) and works across any coding agent rather than locking users into a single IDE.

Vercel CEO Guillermo Rauch joked that "the legendary $5 Vercel plan of the prophecy is here." Building on Vercel's newly audited ZDR and AI Gateway routing, the move positions Vercel as a low-friction, compliance-ready token pool for individual developers juggling multiple CLI and editor agents.

**Why it matters**: As developers switch fluidly across multiple coding agents, paying separate per-tool subscriptions adds up quickly; offering $5-to-$100 portable, ZDR-backed token value is an aggressive play to own the default inference layer for solo builders.

**Source links**: [Vercel Developers: $5/month Token Pass now available on Hobby](https://x.com/vercel_dev/status/2134060885987471740)
[Guillermo Rauch: The legendary $5 Vercel plan](https://x.com/rauchg/status/2134063735912460781)

[![Vercel launches $5/month Token Pass on Hobby](/images/twitter-hots/2026-12-19/06-vercel-token-pass.jpg)](https://x.com/vercel_dev/status/2134060885987471740)

---

## 7. OpenCode v2.6.0 integrates LiteLLM Enterprise: company SSO auto-maps team models and spend

Fresh off its native Rust desktop rewrite, OpenCode pushed further into enterprise readiness: OpenCode v2.6.0 now integrates directly with LiteLLM Enterprise (v1.112.0+). Developers sign in with company SSO such as Okta—eliminating shared API keys—and LiteLLM automatically maps them to their user profile and team.

Platform teams get centralized model metadata (limits, tool/image support, pricing), Okta-group-scoped model visibility so developers only see approved team models, and per-user/per-team spend tracking from first sign-in. OpenCode core member Dax (@thdxr) emphasized that even though OpenCode runs its own gateway product, they still make OpenCode work seamlessly with whatever LiteLLM gateway a company already operates.

**Why it matters**: Enterprise adoption of open-source coding agents usually stalls on key hygiene, access control, and cost attribution rather than raw model quality; native Okta SSO + LiteLLM integration removes the primary blocker for platform engineering teams.

**Source links**: [LiteLLM: LiteLLM Enterprise now supported in OpenCode v2.6.0](https://x.com/LiteLLM/status/2133998718181659131)
[Dax: Making OpenCode connect seamlessly to teams' LiteLLM gateways](https://x.com/thdxr/status/2134001354909909157)

[![OpenCode v2.6.0 integrates LiteLLM Enterprise](/images/twitter-hots/2026-12-19/07-opencode-litellm.jpg)](https://x.com/LiteLLM/status/2133998718181659131)

---

## 8. Grok Bot 1.13.1 rolls out editable & rollbackable skill files, point-and-chat, and right-click read aloud

Eric Zakariasson announced that Grok Bot 1.13.1 is rolling out with a focused set of workflow upgrades: right-click read aloud and stop reading, skill files that users can directly open, edit, and roll back, and point-and-chat directly inside the composer.

**Why it matters**: As users accumulate reusable skills, treating them as inspectable, editable, version-rollbackable artifacts turns ad-hoc prompting into maintainable personal automation.

**Source links**: [Eric Zakariasson: Grok Bot 1.13.1 rollout highlights](https://x.com/ericzakariasson/status/2134017753946448033)

[![Grok Bot 1.13.1 rollout highlights](/images/twitter-hots/2026-12-19/08-grok-bot-1-13-1.jpg)](https://x.com/ericzakariasson/status/2134017753946448033)

---

## 9. Cua Driver Live launches as an open-source realtime computer-use alternative to Skydive

On the same day OpenAI brought Skydive (computer) to Windows, developer @injaneity—who previously built an open-source counterpart to Codex computer use—launched **Cua Driver Live** under the @trycua banner.

Positioned as a faster, cheaper open-source take on realtime computer use, Cua Driver Live is built specifically for duplex models, giving open-source builders a live desktop-control runtime to pair with next-generation multimodal agents.

**Why it matters**: As computer use shifts from slow screenshot-and-click loops to low-latency duplex interaction, open-source driver infrastructure helps prevent realtime desktop control from becoming a closed-ecosystem exclusive.

**Source links**: [injaneity: Introducing Cua Driver Live under @trycua](https://x.com/injaneity/status/2134034980720574974)

[![Cua Driver Live open-source realtime computer use](/images/twitter-hots/2026-12-19/09-cua-driver-live.jpg)](https://x.com/injaneity/status/2134034980720574974)

---

## 10. OpenClaw × CoreWeave: ClawHub adds Serverless Kimi/DeepSeek/Qwen inference and Agent Lens observability

OpenClaw announced that CoreWeave has joined ClawHub as an official publisher. OpenClaw agents can now run Kimi, DeepSeek, or Qwen on CoreWeave Serverless Inference without managing dedicated GPU clusters.

Alongside inference, CoreWeave Agent Lens provides run-level observability showing exactly which tools an agent called, how many tokens it consumed, and what each run cost.

**Why it matters**: Bundling serverless open-weight inference with per-run tool, token, and cost tracing directly inside an agent hub addresses one of the sharpest pain points for heavy multi-tool workflows: understanding where spend actually goes.

**Source links**: [OpenClaw: CoreWeave joins ClawHub with Serverless Inference and Agent Lens](https://x.com/openclaw/status/2134035581550362817)

[![OpenClaw and CoreWeave launch Serverless Inference and Agent Lens on ClawHub](/images/twitter-hots/2026-12-19/10-openclaw-coreweave.jpg)](https://x.com/openclaw/status/2134035581550362817)

---

## 11. DexTutor: coding agents teach dual five-fingered robots and beat human teleoperators in simulation

Chuang Gan's team introduced **DexTutor**, a new paradigm where coding agents—rather than human experts—teach robots with two five-fingered hands to perform dexterous manipulation. For each task, coding agents define success criteria and write executable programs to generate demonstrations, which then train a student policy using only camera images and robot proprioception.

The results stand out: DexTutor solved 150+ dexterous manipulation tasks in simulation, with coding agents outperforming human teleoperators at 58/66 tasks versus 40/66. Adding reinforcement learning boosted pilot-task success rates from 62% to 97%, cutting failures by over 10x.

**Why it matters**: Coding agents are increasingly spilling beyond software repositories—turning program synthesis and verifiable success criteria into a scalable data engine for physical-world robotics.

**Source links**: [Chuang Gan: Introducing DexTutor—coding agents teaching dexterous robots](https://x.com/gan_chuang/status/2134006689942704281)

[![DexTutor uses coding agents to teach dual five-fingered robots](/images/twitter-hots/2026-12-19/11-dextutor-coding-agents.jpg)](https://x.com/gan_chuang/status/2134006689942704281)
