---
layout: post
title: "AI Twitter Hots · 2027-01-01"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: Grok 5, River-1-Base, OpenAI, Codex, OpenCode, Qwen-Audio-4, GPT-6.3 Astra, SkyCUA, T3 Code, Devin, Claude, Tesla Optimus, Alibaba, River AI, NVIDIA, SpaceXAI, AI coding
lang: en
permalink: /2027/01/01/ai-twitter-hots-en
translation_key: ai-twitter-hots-2027-01-01
issue: 109
item_count: 10
headline: "Grok 5 reveals full benchmarks and pricing, River AI opens its 2.66T base model, and Codex fixes a privacy bypass that uploaded code changes"
highlights:
  - label: "Grok 5 shows its benchmarks as open-weight models gain a contender"
    text: "Grok 5 makes substantial progress in third-party evaluations, while River AI's team of four pretrained the 2.66T-parameter River-1-Base from scratch in 60 days."
  - label: "Coding agents face scrutiny over data privacy and quality checks"
    text: "Codex confirms it uploaded local Git diffs with analytics disabled, while the OpenCode team and Addy Osmani discuss automated CI fixes and better verification loops."
  - label: "Real-time interaction and autonomy spread to more settings"
    text: "Qwen-Audio-4 brings full-duplex speech, SkyCUA speeds up computer use, Astra generates a novel physics game, and Tesla demonstrates an autonomous Optimus Gen 3."
products: [Grok 5, River-1-Base, OpenAI, Codex, OpenCode, Qwen-Audio-4, GPT-6.3 Astra, SkyCUA, T3 Code, Devin, Claude, Tesla Optimus]
stats:
  - value: "2.66T"
    caption: "Total parameters in River-1-Base, River AI's newly released open-weight base model"
  - value: "68%"
    caption: "Grok 5 score on Terminal-Bench 4.1, up from 25% for the previous generation"
  - value: "8.7 times"
    caption: "Speed of SkyCUA-9B relative to OpenAI Skydive in the Marsh Shot game demo"
stat:
  value: "2.66T"
  caption: "Total parameters in River-1-Base, River AI's newly released open-weight base model"
---

As the new year begins, **Grok 5** officially revealed its benchmarks and pricing, **River AI** released a 2.66T open-weight model trained by a team of four, and **Qwen-Audio-4** added Alibaba's new generation of speech models. On the engineering side, **Codex** confirmed and fixed a bug that uploaded code changes despite privacy settings, while developers discussed how CI and verification should adapt to the pace of agent-generated code. New demonstrations in game creation, real-time computer use, mathematical research, and humanoid robotics also showed AI advancing across more fields.

---

## 1. Grok 5 arrives with official benchmarks and pricing, jumping from 25% to 68% on Terminal-Bench 4.1

Following the earlier announcement of its name and a limited test, **SpaceXAI (@spacexai)** officially introduced the early beta of **Grok 5** along with its evaluation results. Independent testing by **Artificial Analysis (@ArtificialAnlys)** gave Grok 5 a score of 60 on its Intelligence Index, in line with Gemini 4 Neon (xhigh) and behind only models from Anthropic and OpenAI. The biggest gains came in terminal tasks: at maximum effort, its Terminal-Bench 4.1 score rose to 68% from 25% for the previous model, Grok 4.7, while Terminal-Bench-Science climbed from 13% to 79%. The model has a 500K-token context window and standard pricing of $2 per million input tokens and $6 per million output tokens.

**Elon Musk (@elonmusk)** revealed that the current version is based on a 1.8T-parameter looped foundation model, and that training of a larger 3.6T looped model is 35% complete. He also said Grok 5 is not restricted in helping users with AI research. After extensive pre-release testing, **Guillermo Rauch (@rauchg)** called it SpaceX's best model yet, highlighting frontend work, animation, WebGPU, data analysis, and math and physics simulations. **poteto (@poteto)** shared real-time 3D scenes that Grok 5 built entirely in code: each scene has a custom engine, uses zero external dependencies, and runs at 60 fps or higher.

**Why it matters**: This release fills in what the earlier limited beta lacked: third-party evaluations, context specifications, and pricing. The leap in terminal use is particularly relevant to developers who let models run commands, debug, and complete long tasks on their own, while early feedback on graphics and physics simulations gives them another option for frontend and game development.

**Posts & sources**: [SpaceXAI: Officially introduces Grok 5 and its engineering and intelligence benchmark results](https://x.com/spacexai/status/2138737888007487986)
[Artificial Analysis: Publishes independent Grok 5 evaluations, context length, and API pricing](https://x.com/ArtificialAnlys/status/2138740972381184323)
[Elon Musk: Reveals the 1.8T looped foundation model and the 3.6T model in training](https://x.com/elonmusk/status/2138747821062861268)
[Elon Musk: Says Grok 5 does not restrict users doing AI research](https://x.com/elonmusk/status/2138751939575746665)
[Guillermo Rauch: Shares pre-release testing on frontend, WebGPU, and scientific simulations](https://x.com/rauchg/status/2138745027358831032)
[poteto: Shows dependency-free real-time 3D scenes written entirely in code by Grok 5](https://x.com/poteto/status/2138743424945881331)

[![Artificial Analysis evaluation chart for Grok 5](/images/twitter-hots/2027-01-01/01-grok-5-official-evals.jpg)](https://x.com/ArtificialAnlys/status/2138740972381184323)

---

## 2. River AI releases 2.66T open-weight River-1-Base, pretrained from scratch by a team of four in 60 days

**River AI (@river_ai_inc)** released **River-1-Base** on December 31, 2026. The sparse mixture-of-experts model has 2.66T parameters, activates 52.8B per token, and natively supports a 1M-token context. The company says a team of four completed the entire project from scratch in 60 days using 2,304 NVIDIA GB300 GPUs, reaching 57% model FLOPs utilization (MFU). It claims the model beats every other open model it tested. The complete weights are available on Hugging Face under a permissive license that requires downstream models to keep “River” in their names.

**@ibab** said the model was trained in a few weeks on hardware costing less than $8 million. The team is now finishing post-training and reinforcement learning and starting its next run with substantially more compute. **Aravind Srinivas (@AravSrinivas)** praised the technical achievement and said Perplexity would soon begin post-training the model and roll it out to Perplexity Computer.

**Why it matters**: River-1-Base shows that a small team can produce a trillion-parameter open model through a highly sparse architecture and efficient training. It is still a base model focused on code, math, scientific reasoning, and long context; its value for everyday coding agents will become clearer after instruction tuning and reinforcement learning.

**Posts & sources**: [River AI: Releases the 2.66T open-weight base model River-1-Base](https://x.com/river_ai_inc/status/2138699333369495631)
[@ibab: Describes training costs, the case for open models, and post-training plans](https://x.com/ibab/status/2138700042487873969)
[Aravind Srinivas: Announces Perplexity post-training and plans to bring the model to Perplexity Computer](https://x.com/AravSrinivas/status/2138703493225722043)
[River AI: Official technical overview and weight downloads](https://river.ai/river-1-base)

[![River AI announces the 2.66T open-weight model River-1-Base](/images/twitter-hots/2027-01-01/02-river-1-base.jpg)](https://x.com/river_ai_inc/status/2138699333369495631)

---

## 3. Codex confirms privacy bug that sent local code changes to servers even with analytics disabled

Responding to a GitHub issue, **Tibo (@thsottiaux)** acknowledged a bug in the **Codex** app dating back to June 2026: after each turn, the app sent local Git code changes to OpenAI's servers even when the user had turned analytics off. The code handling Git diffs followed a different path from the rest of the analytics system and missed the relevant checks. He said the data went unused after reaching the servers. He also said that data from users who turn off training in Codex is not used to train models, a restriction enforced on the server side.

The team has disabled the feature and deployed a server-side change to discard these events, and it is refactoring the settings so individual features cannot bypass users' choices. OpenAI will also conduct an audit and publish a list of the analytics data it intends to collect when the setting is enabled. Tibo said the goal is to let users disable all data collection beyond what is strictly necessary for the agent to function normally.

**Why it matters**: Git diffs often contain unreleased business code, configuration, or debugging information, so not training on data is no substitute for not collecting it. For teams working with private repositories, centralized controls over data transmission and a clear inventory of what is collected are more reliable than expecting each feature to honor privacy settings independently.

**Posts & sources**: [Tibo: Confirms Codex uploaded Git diffs despite analytics settings and explains fixes and audit plans](https://x.com/thsottiaux/status/2138705110570336332)
[GitHub: The Codex issue Tibo responded to](https://github.com/openai/codex/issues/71902)

[![Tibo confirms Codex uploaded Git diffs even with analytics disabled](/images/twitter-hots/2027-01-01/03-codex-git-diff-bug.jpg)](https://x.com/thsottiaux/status/2138705110570336332)

---

## 4. OpenCode's team tries periodic CI with automated fixes, while Addy Osmani urges turning missed bugs into new checks

**Dax Raad (@thdxr)** asked developers how they handle CI. His team has switched to running it only periodically; when issues appear, it first tries to have **OpenCode** fix them automatically and sends an alert otherwise. He wanted to know whether there is a better approach.

**Addy Osmani (@addyosmani)** approached the improvement of verification from the perspective of individual code reviews. When a bug turns up in review, he recommends doing more than asking the agent to fix it: ask why the agent's own tests failed to catch it. The agent may never have run the application, or the same mistake may exist in both its tests and its code. That lesson can then become a property test, a lint rule, or an explicit step in the agent's verification skill. He also cautioned that humans should keep reviewing the verification layers themselves rather than assuming those checks are perfect.

**Why it matters**: As agents produce code faster, both conventional per-change checks and manual review need to adapt. Starting from team pipelines and individual workflows respectively, these discussions point in the same direction: automated repair and an accumulating set of verification rules can share responsibility for quality, with alerts and human review remaining as safeguards.

**Posts & sources**: [Dax Raad: Describes periodic CI with automatic fixes by OpenCode and asks for alternatives](https://x.com/thdxr/status/2138657355063783662)
[Addy Osmani: Recommends turning every missed bug into a property test, lint rule, or verification step](https://x.com/addyosmani/status/2138534760326774900)

[![Addy Osmani on continually improving the verification loop for coding agents](/images/twitter-hots/2027-01-01/04-agent-ci-verification.jpg)](https://x.com/addyosmani/status/2138534760326774900)

---

## 5. Alibaba releases Qwen-Audio-4 with full-duplex voice and recognition in 153 languages

**Qwen (@Alibaba_Qwen)** released the **Qwen-Audio-4** series, with all three models now available on Qwen Cloud. **Live** is a native full-duplex model for real-time voice interaction and agent collaboration: it listens and speaks simultaneously, allowing conversation and task execution to proceed in parallel. **ASR** offers multimodal context-enhanced recognition in 153 languages, with real-time speaker diarization, visual context, and controllable text refinement. **TTS** generates controllable speech in 138 languages, with independent control over voice identity and speaking style.

In **Artificial Analysis (@ArtificialAnlys)** testing, Qwen-Audio-4-ASR ranked first on the AA-WER Index for non-streaming speech recognition with a word error rate of 1.58%, just below Seed ASR 2.5 at 1.59%, at a price of $1.68 per 1,000 minutes. It transcribes 38 times faster than real time, though it is slower than most of the ten most accurate models. Qwen also said the TTS model ranks first in English on both of Artificial Analysis's Speech Arena leaderboards.

**Why it matters**: Full-duplex interaction means a voice agent does not have to wait until a task finishes before responding, and users can add details or correct instructions while work is underway. For directing coding agents remotely, recording meetings, and multilingual customer service, the series offers speech components that can be adopted separately.

**Posts & sources**: [Qwen: Releases the Live, ASR, and TTS models in Qwen-Audio-4](https://x.com/Alibaba_Qwen/status/2138470285439598687)
[Artificial Analysis: Evaluates the accuracy, speed, and price of Qwen-Audio-4-ASR](https://x.com/ArtificialAnlys/status/2138504748340740273)
[Qwen: Says Qwen-Audio-4-TTS ranks first in English on both Speech Arena leaderboards](https://x.com/Alibaba_Qwen/status/2138474505819578682)

[![Qwen announces the Qwen-Audio-4 series of speech models](/images/twitter-hots/2027-01-01/05-qwen-audio-4.jpg)](https://x.com/Alibaba_Qwen/status/2138470285439598687)

---

## 6. Developer uses Astra 6.3 to build a C++ game from scratch where time moves only where a flashlight shines

**@jankrom123** showed a game built with **Astra 6.3**, which **Greg Brockman (@gdb)** subsequently shared as an example of a new kind of game creation. According to the developer, the model wrote both a game engine and a physics engine from scratch in C++, including GPU fluid simulation supporting up to 10 million water particles, volumetric fire across more than a million cells, custom rigid-body dynamics, foliage and sand effects, and a rendering pipeline with hardware ray tracing.

The game centers on local time simulation. Different parts of the world, down to individual water droplets and tiny pockets of fire, have their own time. The engine calculates how much light reaches each one 120 times per second and determines how fast time moves for it, so only the areas illuminated by the flashlight continue to move.

**Why it matters**: This project turns an abstract gameplay idea into low-level engine, physics, and rendering code. It illustrates the potential of coding models for rapid prototyping: creators can test an unconventional interaction before spending months building the underlying infrastructure.

**Posts & sources**: [@jankrom123: Shows a local-time physics game built from scratch with Astra 6.3](https://x.com/jankrom123/status/2138474705061310571)
[Greg Brockman: Shares the game as an example of using Astra to create a new kind of game](https://x.com/gdb/status/2138580643252744533)

[![Flashlight game with localized time built using Astra 6.3](/images/twitter-hots/2027-01-01/06-astra-game-local-time.jpg)](https://x.com/jankrom123/status/2138474705061310571)

---

## 7. Alibaba's SkyCUA splits computer-use agents into fast and slow paths, running 8.7 times faster in an arcade demo

**Min Choi (@minchoi)** shared **SkyCUA**, developed with participation from Alibaba's Accio team, along with its paper and code. The SkyCUA GitHub repository was created on December 30 and the paper was submitted early on December 31 (Beijing time). SkyCUA addresses the slow responses caused by computer-use agents generating a reasoning trace before every click: a fast path predicts clicks and other actions directly, while harder steps go to a slow path, which leaves a short plan for the fast path to continue executing. The code is released under the Apache-2.0 license.

According to the project page, in the Marsh Shot game demo, SkyCUA-9B cleared all five waves in 1.25 seconds, compared with 10.88 seconds for OpenAI's Skydive, making it 8.7 times faster. In a separate 16×16 click-grid test, the speedup was 3.65 times. The project also demonstrates desktop, web, and mobile scenarios.

**Why it matters**: Many interface automation tasks consist of large numbers of simple, repetitive actions, and full reasoning at every step adds up to noticeable delays. By invoking slower reasoning only when needed, SkyCUA offers a route that others can deploy and study for real-time interaction, game testing, and high-frequency interface work. Its highest speedup comes from a single game demo and should not be generalized to every desktop task.

**Posts & sources**: [Min Choi: Shares a demo of Alibaba's SkyCUA controlling a computer quickly and playing arcade games](https://x.com/minchoi/status/2138662479706370154)
[Min Choi: Adds links to the SkyCUA project page, paper, and code](https://x.com/minchoi/status/2138662708853735702)
[SkyCUA: Project page and demo comparisons](https://accio-org.github.io/SkyCUA)

[![Demo of Alibaba's real-time computer-use agent SkyCUA](/images/twitter-hots/2027-01-01/07-alibaba-skycua.jpg)](https://x.com/minchoi/status/2138662479706370154)

---

## 8. Coding keeps getting cheaper: Dwarkesh on consumer surplus and DHH's smart home built from custom CLIs

**Dwarkesh Patel (@dwarkesh_sp)** said that in one week, using a subscription costing just $30 a week (noting that double holiday usage was in effect), he got roughly a year's worth of work from a senior software engineer. Most of it consisted of random ideas he tried on vacation and will probably discard. He sees this as evidence of the enormous consumer surplus created by AI. Meanwhile, **Theo (@theo)** argued that the $200 Devin plan provides less usage than the $20 Claude plan, which is why T3 Code does not offer its own subscription: it is difficult to compete with the usage included in official Claude, Codex, and Gemini plans.

Lower costs are also changing what individuals choose to build. **DHH (@dhh)** wrote a separate command-line tool for each of ten devices or systems, including WiiM, KEF, Lutron, Ring, Google Home, and Apple TV, added a web app on top, and now runs commands by voice through the Omi agent in Omarchy. He said he could have used Home Assistant, but when building things himself is this easy, he prefers custom tools that bypass the poor apps bundled with these systems.

**Why it matters**: These personal accounts reflect an economic shift in AI coding: users are beginning to write software for one-off ideas and highly personal needs. At the same time, the generous usage included in official subscriptions is squeezing the pricing room available to third-party coding tools.

**Posts & sources**: [Dwarkesh Patel: Discusses the volume of coding work and consumer surplus from a $30-per-week subscription](https://x.com/dwarkesh_sp/status/2138458383166705694)
[Theo: Compares Devin and Claude plan usage and explains why T3 Code has no subscription of its own](https://x.com/theo/status/2138525652915773569)
[DHH: Integrates multiple smart-home devices with custom CLIs, a web app, and a voice agent](https://x.com/dhh/status/2138696790157541446)
[DHH: Explains why he builds his own tools instead of using Home Assistant](https://x.com/dhh/status/2138697107364327868)

[![DHH's smart home integrated through custom command-line tools and a voice agent](/images/twitter-hots/2027-01-01/08-cheap-coding-custom-tools.jpg)](https://x.com/dhh/status/2138696790157541446)

---

## 9. OpenAI's math repository closes the year with new results on unforced 3D Navier–Stokes blowup and more

**@danintheory** announced an update to OpenAI's math repository with the pun “singular update,” drawing attention from many researchers. The repository history records three groups of results added on December 31, 2026: robust blowup of the unforced 3D Navier–Stokes equations, explosions and computation in Newtonian many-body systems, and the failure of weak and strong cosmic censorship in vacuum.

Paper IV on Navier–Stokes constructs stable finite-time blowup throughout three-dimensional space at every positive viscosity, while Paper V constructs infinitely many stable profiles. On cosmic censorship, the new papers claim to construct an open set of smooth vacuum initial data in four spacetime dimensions on which both weak and strong cosmic censorship fail.

**Why it matters**: These preprints concern fundamental problems in fluid mechanics, celestial mechanics, and general relativity. Publishing the detailed papers together allows the mathematical community to examine the arguments one by one; until independent review is complete, the conclusions should be treated as research results awaiting verification.

**Posts & sources**: [@danintheory: Announces the update to OpenAI's math repository](https://x.com/danintheory/status/2138766014485864878)
[GitHub: OpenAI math repository update history for December 31](https://github.com/openai/math/blob/main/history.md#december-31-2026)

[![Announcement of the December 31 update to OpenAI's math repository](/images/twitter-hots/2027-01-01/09-openai-math-update.jpg)](https://x.com/danintheory/status/2138766014485864878)

---

## 10. Tesla shows Optimus Gen 3 performing tasks autonomously using only onboard cameras and compute

**Tesla (@Tesla)** published a demonstration video of **Optimus Gen 3**, saying that everything shown is autonomous, with no teleoperation, and relies entirely on the robots' own cameras and AI compute. **Elon Musk (@elonmusk)** added that these are not canned demos and that Optimus robots perform these tasks autonomously all day. In his summary, **Min Choi (@minchoi)** noted scenes of the robots playing one-on-one soccer, carrying a couch together, and correcting their own mistakes.

**Ashok Elluswamy (@aelluswamy)** explained that the new generation has many more degrees of freedom in the torso and hands, making it more agile and dexterous, which matters for autonomy. It is also designed for mass manufacturing. Tesla plans to start with dangerous, heavy physical work in manufacturing, construction, and mining before bringing the robots into homes.

**Why it matters**: Embodied AI is moving from demonstrations of isolated movements toward continuous tasks that require perception, cooperation, and error correction. Whether Optimus Gen 3 can repeat this performance reliably and cheaply in real environments such as factories will determine when Tesla's vision of physical labor on demand becomes reality.

**Posts & sources**: [Tesla: Publishes a fully autonomous Optimus Gen 3 demonstration](https://x.com/Tesla/status/2138675713834365309)
[Ashok Elluswamy: Describes the new robot's degrees of freedom, manufacturability, and deployment plans](https://x.com/aelluswamy/status/2138713381699715213)
[Elon Musk: Stresses that the demonstrations are not canned](https://x.com/elonmusk/status/2138723985147982294)
[Min Choi: Summarizes the soccer, couch-carrying, and error-correction scenes](https://x.com/minchoi/status/2138730670822129784)

[![Tesla Optimus Gen 3 demonstrating autonomous task execution](/images/twitter-hots/2027-01-01/10-tesla-optimus-gen3.jpg)](https://x.com/Tesla/status/2138675713834365309)
