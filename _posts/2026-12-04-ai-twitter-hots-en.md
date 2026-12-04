---
layout: post
title: "AI Twitter Hots · 2026-12-04"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, MiniMax M4, MiniMax Code, OpenCode, Cognition, Devin, Rex, Grok Build, Cursor, T3 Code, Gemini 4 Neon, Claude, Apple Watch, Anthropic, Terraform, MedGemma 2, Gemma 4, Google DeepMind, Antigravity
lang: en
permalink: /2026/12/04/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-04
issue: 81
item_count: 10
headline: "MiniMax launches M4, Cognition reaches a USD 78B valuation, and Rex is now publicly available"
highlights:
  - label: "MiniMax M4"
    text: "MiniMax released M4, a natively multimodal MoE model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window. The company said a new architecture reduces dependence on HBM. API pricing is listed at USD 0.80 per million input tokens and USD 3.10 per million output tokens. Open weights are promised after safety evaluations, and M4 is already available through MiniMax Code, OpenCode Go, and OpenRouter."
  - label: "Cognition"
    text: "Cognition, the company behind Devin, said it has raised over USD 3 billion at a USD 78 billion valuation. Since its September round, it said, daily merged Devin PRs are up 95%, and its revenue run-rate has grown from nearly USD 900 million to over USD 1.4 billion."
  - label: "Rex"
    text: "Mitchell Hashimoto announced that Rex is now publicly available, with the pitch \"Make any machine in the world feel like localhost.\" Clients are on macOS and iOS, with Windows and Linux clients still in testing; servers are available for Linux, FreeBSD, and Windows. Rex is from the Ghostty team, is built on libghostty, and gives agents and scripts commands such as rex run, wait, capture, send, and events."
products: [MiniMax M4, MiniMax Code, OpenCode, OpenRouter, Cognition, Devin, Rex, Grok Build, Cursor, T3 Code, Gemini 4 Neon, Claude, Apple Watch, Anthropic, Terraform, MedGemma 2, Gemma 4, Google DeepMind, Antigravity]
stats:
  - value: "2.74T / 66B"
    caption: "MiniMax's figures for M4's total parameters and active parameters per token"
  - value: "USD 78 billion"
    caption: "Cognition's valuation in this round; the company said it raised over USD 3 billion"
  - value: "86%"
    caption: "Theo's own experiment: the goal was to make T3 Code's mobile apps open threads 50% faster; Gemini 4 Neon ran for 12 hours and came back with this improvement. Not an official benchmark"
stat:
  value: "USD 78 billion"
  caption: "Cognition's valuation in this round; the company said it raised over USD 3 billion"
---

The past day's timeline was dominated by three product announcements. Shanghai-based MiniMax released M4, a natively multimodal MoE model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window. The company described it as pushing intelligence forward under compute constraints, and said a new architecture reduces dependence on HBM so the model can run across a wider range of chips. Around the same time, Cognition, the company behind Devin, said it had raised over $3 billion at a $78 billion valuation. Mitchell Hashimoto also announced that Rex is now publicly available: make any machine in the world feel like localhost.

## Today's highlights

- **MiniMax M4**: A natively multimodal model with 2.74 trillion total parameters, 66 billion active, and a 1 million token context. MiniMax said it reduces HBM dependence, will open-source the weights later, and has already brought M4 to MiniMax Code and OpenCode Go.
- **Cognition**: Raised over $3 billion at a $78 billion valuation. The company said daily merged Devin PRs are up 95% since September, and its revenue run-rate now exceeds $1.4 billion.
- **Rex**: Now publicly available, with the goal of making any machine feel like localhost. Clients are currently on macOS and iOS; Windows and Linux clients are still in testing.

## 1. MiniMax releases M4: 2.74 trillion parameters, with weights to follow

MiniMax introduced M4 as the most capable model it has trained under compute constraints: 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window. The post puts the emphasis on moving "beyond a single chip ecosystem," saying a new architecture reduces dependence on HBM and unlocks more compute across a wider range of hardware. The company said M4 is aimed at software engineering, professional knowledge work, AI self-improvement, chip design, finance, computer use, and creative workflows from 3D modeling and game development to video production.

Pricing is in the same long post: MiniMax said the model can run at 100 TPS, at $0.8 per million input tokens and $3.1 per million output tokens. The official blog and technical repository give the more complete rate card: $0.80 per million input tokens, $3.10 per million output tokens, and $0.05 per million cached input tokens. The model is available through the API, M Plan, and MiniMax Code. On open source, the company was explicit: "Open weights to follow." The blog adds that after internal and third-party safety evaluations, MiniMax will continue to open-source the weights and hopes to finish that in the next few weeks. A MiniMax-M4 repository also appeared on GitHub the same day, with the note "We will release the weights soon." M4 should not be described as already open-weight.

The blog also spells out the architecture. All 68 of M4's attention layers use a new sparse attention mechanism, MSA2 (MiniMax Sparse Attention 2), together with MFlashKV, which offloads most of the KV cache to SSDs and keeps only hot blocks and indices in HBM. MiniMax said this cuts per-token KV cache requirements by 4x versus the previous version, and raises prefilling and decoding throughput by 4.48x and 8x. At an output speed of 100 TPS, it said, M4 on Huawei's 950DT delivers 3x the throughput of Kimi K3.1 on NVIDIA's GB300 (with the Kimi comparison cited from SemiAnalysis), even though the 950DT has only 50% of the GB300's HBM capacity and 13% of its compute. Those figures come from MiniMax's own technical blog.

In the hours after launch, MiniMax also confirmed that M4 is available in more places, including OpenCode Go, OpenRouter with video input, and the Vercel AI Gateway. On OpenRouter, it said the vision encoder uses cross-frame attention over up to eight sampled frames at a time. On the Gateway, it gave an example: at 1 million tokens, M4's sparse attention selects 128 of 65,536 KV blocks per query, or about 0.2% of the context. Community testers also posted early comparisons with models such as Gemini 4 Neon and Opus 5.5, often on front-end or scene-generation prompts. Those are third-party first looks, not a substitute for official evals. MiniMax's own charts place M4 at the frontier of Chinese and open-source models, not as a claim that it has overtaken every proprietary flagship.

**Why it matters**: Among Chinese and open-weight models, M4 is a clear step up in scale, and the company is explicit about running across more chips, using less HBM, shipping an API first, and opening the weights later. If you care about coding and agent workloads, the official blog and repository are the place to start. Treat community bake-offs as early impressions, not as proof that the model is already open, or that it already beats Neon or Opus.

**Posts and sources**: [MiniMax: introducing M4](https://x.com/MiniMax_AI/status/2128508504067436763)
[MiniMax: M4 is now available in OpenCode Go](https://x.com/MiniMax_AI/status/2128580311869214983)
[MiniMax: M4 is live on OpenRouter with video input](https://x.com/MiniMax_AI/status/2128587377556013236)
[MiniMax: M4 is live on the Vercel AI Gateway](https://x.com/MiniMax_AI/status/2128599744457167252)
[Official technical blog: MiniMax M4](https://www.minimax.io/blog/m4)
[GitHub: MiniMax-M4 (weights not yet released)](https://github.com/MiniMax-AI/MiniMax-M4)
[API pricing](https://platform.minimax.io/docs/pricing/overview)
[MiniMax Code](https://code.minimax.io/about)

[![Official MiniMax charts: M4 on agentic benchmarks, and serving throughput on Huawei's 950DT](/images/twitter-hots/2026-12-04/01-minimax-m4.jpg)](https://x.com/MiniMax_AI/status/2128508504067436763)

---

## 2. Cognition is valued at $78 billion after raising more than $3 billion

Cognition said it has raised over $3 billion at a $78 billion valuation, in a round led by Founders Fund, General Catalyst, Lightspeed, Khosla Ventures, and Avenir. The post also included two operating figures of its own: since the September round, daily merged Devin PRs are up 95%, and revenue run-rate has grown from $900 million to over $1.4 billion.

A fuller account is in the company's same-day blog post, "Cognition at $78B: Building and Securing the World's Software." The blog describes the September run-rate as "nearly $900M," and adds that Cognition launched Devin Bots and Devin Security 2.0, while making all Devin sessions up to 40% more cost-efficient. The new capital, it said, will go toward two priorities: agents that can work as a team of coworkers, not just assistants that take one task at a time; and securing software. The company said about 20% of Devin sessions now involve security work, and that Devin Security scans have grown 5x in the past two months.

The blog also names customers including NVIDIA, Elevance Health, Fireworks, GE Aerospace, Mercedes-Benz, Goldman Sachs, Citi, NASA, and the US Navy, and offers several results in the company's own words, such as Gap deploying Devin less than three months ago and Citi rolling it out to 14,000 engineers. Those claims are Cognition's. Reuters later reported the round with the same figures, and noted that $78 billion is more than 60% higher than the $48 billion valuation Cognition reached in September.

**Why it matters**: This is another sharp jump in valuation for a company built around an autonomous coding agent, coming just three months after the last round. The numbers all come from the company and contemporaneous reporting, and should be read as its own operating disclosures, not as audited financials. If you follow the business of coding agents, the blog frames the next stage around teammate-style agents and software security.

**Posts and sources**: [Cognition: over $3 billion raised at a $78 billion valuation](https://x.com/cognition/status/2128555235354292489)
[Cognition's official blog](https://cognition.com/blog/cognition-at-78b)
[Reuters report](https://reut.rs/4A5IrCx)

[![Official Cognition graphic: the funding announcement at a $78 billion valuation](/images/twitter-hots/2026-12-04/02-cognition-78b.jpg)](https://x.com/cognition/status/2128555235354292489)

---

## 3. Rex is now publicly available: make any machine feel like localhost

Mitchell Hashimoto announced: "Meet Rex, now publicly available. Make any machine in the world feel like localhost. Clients on macOS/iOS (Windows/Linux still in testing), servers for Linux, FreeBSD, and Windows." Client availability should be read from that post: macOS and iOS are available now, Windows and Linux clients are still in testing, and servers are offered for Linux, FreeBSD, and Windows.

This is not a follow-on collage from issue 80. That issue covered Hashimoto's account of how Rex's architecture differs from traditional terminal multiplexers, and his claim that it already had more than 100,000 daily active testers. Today's news is that the product is now publicly available.

The product site fills in the positioning: make any machine in the world feel like localhost. Sessions run on a Rex Server on a local or remote machine, so they keep going when you disconnect, and another device can pick them up. It also gives agents and scripts commands such as `rex run`, `rex wait`, `rex capture`, `rex send`, and `rex events`, to start a command on any host, block until it ends, read back a pane, type into a pane, and stream server events. Hashimoto's team is the group behind Ghostty, and Rex is built directly on libghostty. The site also says "Native apps for Mac, iPhone and iPad, and Windows," which does not fully match his post's "Windows/Linux still in testing." This write-up follows the post.

**Why it matters**: Rex has moved from a tester program to a public launch, with a clear goal: make a remote machine feel like localhost, and let coding agents drive the terminal with a set of commands, rather than offering one more prettier multiplexer. If you are about to install a client, use Hashimoto's availability note from the announcement, not just the platform list on the homepage.

**Posts and sources**: [Mitchell Hashimoto: Rex is now publicly available](https://x.com/mitchellh/status/2128542537535365125)
[Rex product site](https://www.superlogical.com/rex)

[![Video still from Mitchell Hashimoto's announcement that Rex is now publicly available](/images/twitter-hots/2026-12-04/03-rex.jpg)](https://x.com/mitchellh/status/2128542537535365125)

---

## 4. Third-party models in a Grok Build subscription require prepaid credit

Theo wrote that non-Grok models are no longer included in Cursor (aka Grok Build) subscriptions, and that OpenAI, Claude, and Gemini models require paying for credit to use. He attached a product screenshot in which the selected model is flagged as outside the weekly included usage, with a prompt to buy credits or switch to a Grok model. This is not just Theo's word for it. Official pricing and overage docs confirm the change, and the distinctions are more precise than a blanket "you can no longer use these models."

Grok Build is now part of The X Subscription, one plan covering Grok, Grok Build, and X. Every paid plan includes a weekly pool of usage. The docs say that pool covers Grok Build's own models: Grok 4.7, Grok 4.6, Grok 4.5, and Composer 2.5. Third-party models, such as Claude and Gemini in the official examples, are not part of that included usage. They are available on Premium and above, billed at API list price from prepaid credit. Plus does not include third-party models, Auto, Cloud Agents, or several other features.

Legacy Grok Build plans are different. Those plans still include two monthly usage pools, "Grok Build Models" and "Other Models," and existing subscribers can keep them until they switch or cancel. The docs say switching to The X Subscription is optional.

**Why it matters**: This is an important supplement to issue 80's report that OpenAI models were back in Grok Build. Availability is not the same as being included in the subscription quota. On the new plans, third-party models are billed from prepaid credit; people still on a legacy plan may still have a separate Other Models allowance. The official pricing and usage-based charges pages are the source of record.

**Posts and sources**: [Theo: non-Grok models are no longer included in Grok Build subscriptions](https://x.com/theo/status/2128310795385840058)
[Official docs: Pricing and plans](https://grok.com/help/account-and-billing/pricing)
[Official docs: Usage-based charges](https://docs.grok.com/build/agents-window/help/account-and-billing/overages)

[![Theo's screenshot: Grok Build saying the selected model is not included in weekly usage and prompting a credit purchase](/images/twitter-hots/2026-12-04/04-grok-build-credits.jpg)](https://x.com/theo/status/2128310795385840058)

---

## 5. Theo's T3 Code experiment: Neon reached an 86% improvement

Theo said he wanted to make T3 Code's mobile apps open threads 50% faster. He gave the same job to different models. Opus tapped out at an 8% improvement. Fable got to about 20%; after he told it to be bolder and try crazier things, it reached 30% and said more improvement was not feasible. Gemini 4 Neon ran for 12 hours and came back with an 86% improvement. His words: "Holy shit. Neon is so good." This is the author's own experiment, not an official benchmark.

The same day, he also announced a change in T3 Code's priorities. The product is built for using frontier models on code work, and going forward it will not prioritize work that primarily benefits models weaker than Sonnet 5.5.

**Why it matters**: This is not a leaderboard. It is one product author's comparison, on one project, against a single goal of opening threads 50% faster. The figures come from Theo's own account and should be read as an experiment log, not a lab benchmark. His note on T3 Code's future priorities also makes clear which models the product will be optimized for.

**Posts and sources**: [Theo: asking different models to speed up T3 Code thread opening](https://x.com/theo/status/2128344768203927826)
[Theo: T3 Code will no longer prioritize work that mainly helps models weaker than Sonnet 5.5](https://x.com/theo/status/2128330380684218480)

[![Theo's chart: experimental results for a T3 Code mobile thread-opening optimization](/images/twitter-hots/2026-12-04/05-theo-neon.jpg)](https://x.com/theo/status/2128344768203927826)

---

## 6. lauren shares a prompt: turn agent-facing prose into executable checks

lauren (@poteto), from the Grok Bot team, posted a widely bookmarked prompt that begins, "here's a prompt you can try." It asks a model to audit unstructured agent-facing text in a repository (AGENTS.md, skills, cursor rules, and architecture or spec markdown), replace as much of it as possible with executable code, types, lints, and tests, and then prove empirically which text actually earns its context window.

The full procedure is in the original post, in four parts. Inventory: list every doc, rule, and skill file and its size, and classify each claim as restating code or types (delete), mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose), or an irreducible judgment call (a candidate to keep, only if concise). Prune and enforce: move enforceable rules into CI, lints, and tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch. Then, before keeping any remaining instructions or skills, run a blinded ablation: pick one or two representative real tasks from the repo with an objective rubric and stress tests; pre-register a prune rule before running (for example, drop the larger text set unless its median beats the smaller set by at least 2 points); run three fresh, isolated replicates per condition on clean commits that differ only in the text under test — A is the full current instructions and skills, B is domain-only instructions, and C is minimal root instructions only (zero skills or extra docs); audit transcripts for which files were actually opened, and grade blinded diffs and built artifacts only, using a separate judge model plus automated probe tests. Finally, report the scorecard, note which docs or skills were never opened and where extra text helped or hurt, and delete everything that fails the pre-registered prune rule. Turn recurring failure modes into tests or lints, not new prose.

This is a prompt you can try. It is not a write-up of an experiment lauren has already finished in a specific repository, with conclusions in hand.

**Why it matters**: AGENTS.md files, rules, and skills written for coding agents keep getting longer, but few teams run a controlled test of whether that text is worth the context it occupies. The prompt pairs "if it can be code, don't leave it as prose" with "pre-register a prune rule, then run a blinded eval," which makes it useful as a reproducible audit procedure, not as a completed research result.

**Posts and sources**: [lauren: a prompt for auditing agent-facing text](https://x.com/poteto/status/2128595523787431957)

[![Tweet card made from lauren's post: a prompt for auditing agent-facing instructions](/images/twitter-hots/2026-12-04/06-lauren-prompt.jpg)](https://x.com/poteto/status/2128595523787431957)

---

## 7. Claude arrives on Apple Watch, with voice conversations from the wrist

Claude announced that it is now on Apple Watch. You can start a voice conversation from your wrist, or continue a recent one. It is available on all plans. Update the Claude app on your iPhone to get started.

This is an official product launch, and it drew a lot of attention on the timeline. It is a consumer client, not a coding-tool update.

**Why it matters**: If you already use the Claude iPhone app, this extends the same conversations to the wrist. It does not change the API, the models, or programming workflows, and should not be read as a developer-tool release.

**Posts and sources**: [Claude: now on Apple Watch](https://x.com/claudeai/status/2128507514912407674)

[![Official Claude video still: a voice conversation on Apple Watch](/images/twitter-hots/2026-12-04/07-claude-watch.jpg)](https://x.com/claudeai/status/2128507514912407674)

---

## 8. Anthropic's Terraform provider enters public beta

ClaudeDevs said the Anthropic Terraform provider is now in public beta. You can define Claude Managed Agents, workspaces, and members as code, version them with the rest of your infrastructure, and review each change with `terraform plan`. To try it, set the provider source to `anthropics/anthropic`.

Claude's platform release notes from the same day are more complete. The provider can manage organization resources such as workspaces, service accounts, and Workload Identity Federation issuers and rules, as well as Claude Managed Agents resources such as agents, environments, vaults, and skills. On Anthropic-managed Claude models on Google Cloud, and on Claude Platform on AWS, many of these resources can be managed; on Claude Managed Agents on Amazon Bedrock, it can manage agents, memory stores, and memories. The official docs warn that this is still beta, so resource types and arguments can change, and they stress that `anthropics/anthropic` is the only official source address.

**Why it matters**: Treating Claude agents and workspaces as infrastructure means a change to a system prompt or a tool configuration can go through the same plan-and-apply review as a database or a network policy. For teams already using Claude Managed Agents, this is a concrete release, not a concept demo.

**Posts and sources**: [ClaudeDevs: Anthropic Terraform provider in public beta](https://x.com/ClaudeDevs/status/2128621163396088106)
[Claude platform docs: Terraform provider](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform)
[Terraform Registry: anthropics/anthropic](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs)

[![Official ClaudeDevs video still: introducing the Anthropic Terraform provider](/images/twitter-hots/2026-12-04/08-terraform.jpg)](https://x.com/ClaudeDevs/status/2128621163396088106)

---

## 9. Google releases MedGemma 2, an open model for health AI developers

Google CEO Sundar Pichai and Google DeepMind announced MedGemma 2 together. DeepMind called it the company's most advanced multimodal open model for health AI developers, built on Gemma 4, and said it helps teams create applications with clinical oversight that let providers pull from authorized patient records and cite care guidelines they can verify. Pichai wrote that it moves beyond question-answering to help developers build real-world applications for clinicians, and followed up to say MedGemma 2 is available on Hugging Face, LiteRT-LM, Ollama, and the Google Cloud Gemini platform.

Google's official blog the same day is more specific about the sizes. MedGemma 2 comes in a 26-billion-parameter MoE version that activates 4 billion parameters at inference, intended for servers and local hosting, and an E4B version optimized for phones, tablets, and laptops, including offline use. The blog is clear that this is a developer foundation, not a clinical-grade diagnostic tool, and that applications need validation and clinician oversight. Officially described capabilities include querying electronic health records with FHIR, generating code that developers can run in a secure environment to evaluate clinical scores, and retrieving and citing passages from institutional guidelines or literature so a clinician can check the source.

**Why it matters**: This was Google's most complete model release of the day: open, runnable locally or on-device, and aimed at clinical workflows rather than general chat. For developers building health applications or on-prem deployments, the official blog and Pichai's availability note are the first-hand sources. It is not a coding agent, but it fits the same pattern of putting a model into an environment the developer controls. The company is also explicit that it is not a clinical-grade diagnostic tool.

**Posts and sources**: [Sundar Pichai: introducing MedGemma 2](https://x.com/sundarpichai/status/2128536733155479702)
[Sundar Pichai: available on Hugging Face, LiteRT-LM, Ollama, and the Gemini platform](https://x.com/sundarpichai/status/2128536736003481743)
[Google DeepMind: MedGemma 2](https://x.com/GoogleDeepMind/status/2128536778009108496)
[Google blog: Introducing MedGemma 2](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)
[Google Research technical post](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)

[![Official Google DeepMind graphic introducing MedGemma 2, built on Gemma 4](/images/twitter-hots/2026-12-04/09-medgemma-2.jpg)](https://x.com/GoogleDeepMind/status/2128536778009108496)

---

## 10. Antigravity's Scientific Literature plugin adds verifiable curation and citation checks

Google Antigravity said a Google DeepMind team built new tools in the Scientific Literature plugin for Antigravity to turn messy PDFs, figures, and Excel supplements into tables you can verify. Every cell links back to its exact source, and citations are checked against available full texts to confirm they support the claim. The post said dataset curation was evaluated across 1,036 papers without LLM auto-raters. At The Sainsbury Laboratory, it said, the tools helped expand a plant immunity database by 85% in under a week; the original database took a year to build by hand.

A fuller description is in a Google DeepMind blog post. The date on that post is December 1, 2026; the official Antigravity account posted the summary above later. The blog names the two new capabilities Dataset Curator and Citation Checker, and describes a Paper Finder skill for retrieving open-access PDFs, XMLs, figures, and supplements. On the Sainsbury Laboratory figures, the blog quotes Professor Sophien Kamoun: RefPlantNLR, published in 2021, contained 481 experimentally validated plant immune receptors and took a year to compile by hand; with Dataset Curator, he added 410 receptors in less than a week, an 85% expansion that brought the total to 891. The 1,036 papers correspond to 12 manually curated benchmarks used to evaluate how well the system reproduces expert-curated datasets without LLM auto-raters.

On the same timeline, @tualatrix pointed to the official FAQ and said Antigravity's available regions include Hong Kong and others. The Asia list in the [Google Antigravity FAQ](https://antigravity.google/docs/faq/) currently includes Hong Kong, Macau, Taiwan, and other territories. This is not a separate same-day announcement from Google that the product had just opened in Hong Kong; it is simply that those places are on the list now, and a user called attention to it.

**Why it matters**: This is not a generic "read my papers" feature. Provenance and verification are written into the product. The DeepMind blog is dated December 1, and the official X post came later, so the two dates should be kept distinct. If you use Antigravity for literature or dataset work, the Scientific Literature plugin is in the marketplace, and the official blog is the source for what Dataset Curator and Citation Checker actually do.

**Posts and sources**: [Google Antigravity: new tools in the Scientific Literature plugin](https://x.com/antigravity/status/2128651542769115552)
[Google DeepMind blog (dated 2026-12-01)](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)
[tualatrix: official FAQ lists Hong Kong among available regions](https://x.com/tualatrix/status/2128358938873909726)
[Google Antigravity FAQ: geographical availability](https://antigravity.google/docs/faq/)

[![Google DeepMind blog graphic: scientific data curation and citation verification with Google Antigravity](/images/twitter-hots/2026-12-04/10-antigravity-lit.jpg)](https://x.com/antigravity/status/2128651542769115552)
