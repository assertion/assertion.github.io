---
layout: post
title: "AI Twitter Hots · 2026-12-13"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, GPT-6.3 Astra, Codex, T3 Code, Theo, poteto, rageprompt, skill compression, Devin, badlogic, pi, Baku, Blender, OpenCode, open-weight models, thdxr, Interoperable Context, Manus, Ollama
lang: en
permalink: /2026/12/13/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-13
issue: 90
item_count: 10
headline: "The day after GPT-6.3 Astra launched: adoption grew so fast that speeds slipped, and Theo says OpenAI owns the Pareto line again; poteto posts rageprompt like a super overlord"
highlights:
  - label: "GPT-6.3 Astra"
    text: "Tibo Sottiaux said they had legit never seen adoption of a model grow this fast, that default and fast speeds on the plans were slightly degraded, and later that speeds were back within target. He also suggested steering the model with time-based constraints. Theo said OpenAI once again owns the Pareto line."
  - label: "T3 Code"
    text: "Theo posted that Codex usage in T3 Code doubled yesterday. The attached chart shows Codex's share of T3 Code usage rising from 15.5% on December 10 to 32.7% on December 11. The same day he introduced T3 Code 0.1.16."
  - label: "poteto"
    text: "poteto posted rageprompt like a super overlord, a list of command-style prompts for directing a swarm of agents to build a game, including making 5 versions in parallel and keeping the best, and using 10,000 headless bots to find clipping and crashes. He also quoted his October post to say we are seeing this happen in real time; that post introduced skill compression."
products: [GPT-6.3 Astra, Codex, T3 Code, Devin, pi, Baku, OpenCode, Manus, Ollama, Interoperable Context]
stats:
  - value: "32.7%"
    caption: "Codex's share of usage in T3 Code on December 11, up from 15.5% on December 10"
  - value: "10"
    caption: "Discussions covered in this issue"
  - value: "December 8"
    caption: "When the Baku GitHub repository was created, before the introduction post that day"
stat:
  value: "32.7%"
  caption: "Codex's share of usage in T3 Code on December 11, up from 15.5% on December 10"
---

On Sunday's timeline, discussion still centered on GPT-6.3 Astra the day after its launch, but the focus moved from the launch itself to what happened after people started using it. Tibo Sottiaux said they had legit never seen adoption of a model grow this fast; speeds on the plans slipped slightly for a while, and he later said they were back within target. He also suggested steering the model with time-based constraints such as "I need this in 2 mins" or "You can take 20 mins on this." Theo posted charts from slopalytics and said OpenAI once again owns the Pareto line.

On the product and practice side, Theo said Codex usage in T3 Code doubled yesterday and introduced T3 Code 0.1.16. poteto posted rageprompt like a super overlord, listing command-style prompts for directing a swarm of agents to build a game; he also quoted his October post that introduced skill compression and said we are seeing this happen in real time. dabit3 said Devin is by now more of an operating system for AI Engineering, with an attached screenshot where you can pick Ubuntu, macOS, or Windows machines and several outposts.

On the opinion and ecosystem side, badlogic said he had never had to make so many system design decisions in his life as in the past two months, and argued that the designs frontier models offer are terrible for anything more than a CRUD app. jerryjliu0 called Codex the best app among the 3 frontier labs because of how it handles remote machines. thdxr quoted the Baku introduction video and called it one of the craziest videos he had seen someone make with the help of AI; he also posted twice about open-weight models. Manus and Ollama voiced support for Interoperable Context, which argues that users' documents and skills should move with them when they switch tools.

## Today's picks

## 1. GPT-6.3 Astra: the day after launch, adoption speed, time constraints, and the Pareto line

Tibo Sottiaux posted: GPT-6.3 Astra answers well to time-based constraints. He suggested trying to tell it "Quick, I need this in 2 mins" or "You can take 20 mins on this, no problem it's not urgent and I prefer it to be very polished".

Later he said they had legit never seen adoption of a model grow this fast, and that where traffic normally peaks it just keeps growing. Speeds of GPT-6.3 Astra were slightly degraded on both default and fast speed on the plans, and they were shuffling a lot of compute quickly to fix it; there were no issues on the API. A few hours later he updated: speeds are back within target. Go wild.

Theo posted: OpenAI once again owns the Pareto line. Opus 5.5 had an incredible run, but it has finally been trumped. The attached image is the Cost vs intelligence chart from slopalytics, with the Pareto line drawn in. He then quoted his own post to say the time chart is even wilder; that image is Time per task vs intelligence.

Earlier, Theo had also said: Anthropic is now in 3rd place. Wild.

**Why it matters**: Yesterday's discussion focused on the launch itself. Today's moved to what followed: speed pressure from fast adoption, steering the model with time rather than reasoning levels, and where third-party charts place it on cost and capability. All of this is new information that only appeared after the launch.

**Posts and sources**: [Tibo Sottiaux: time-based constraints](https://x.com/thsottiaux/status/2131634402371518654)
[Tibo Sottiaux: adoption growth and slower speeds](https://x.com/thsottiaux/status/2131814510151516209)
[Tibo Sottiaux: speeds back within target](https://x.com/thsottiaux/status/2131869234397696476)
[Theo: OpenAI owns the Pareto line again](https://x.com/theo/status/2131896578692776210)
[Theo: the time chart is even wilder](https://x.com/theo/status/2131896894200979546)
[Theo: Anthropic is now in 3rd place](https://x.com/theo/status/2131578895006892119)

[![slopalytics Cost vs intelligence chart: cost per task on the horizontal axis, Intelligence index on the vertical axis, a dashed Pareto line, with Fable 5.2 and GPT-6.3 Astra in the legend](/images/twitter-hots/2026-12-13/01-astra-pareto.jpg)](https://x.com/theo/status/2131896578692776210)

---

## 2. T3 Code: Codex usage doubles, and 0.1.16 ships

Theo posted: Codex usage in T3 Code doubled yesterday. I wonder why? The attached chart is titled Codex came within 0.24 points of its October high, and the subtitle says Codex regained 98.6% of the share it lost from Oct 24 to the day before rollout. The chart marks Oct 24 at 32.90%, Dec 8 down at 14.3%, and Dec 11 back at 32.66%. The table below shows Codex share at 15.5% on Dec 10 and 32.7% on Dec 11, with Codex turns rising from 2.24M to 4.20M.

The same day, Theo introduced T3 Code 0.1.16. He said the release contains 1,306 changes in 4 days, thanked all 143 contributors, and said GPT-6.3 Astra thought the release notes "undersold" it, so he listed everything that changed. Big new features include thread groups (beta), pop-out windows (beta), a subagents panel, background compaction (beta) for Codex, Claude, Pi, and OpenCode, custom frontends, and GPT-6.3 Astra as the default Codex model; linked environments graduated from Labs. The release page in the attached image reads 1360 changes from 143 contributors.

**Why it matters**: T3 Code connects coding agents from several providers, so shifts in usage inside it can be read as one view of developers moving between models. The doubling in usage and 0.1.16 making GPT-6.3 Astra the default Codex model happened in the same period.

**Posts and sources**: [Theo: Codex usage in T3 Code doubled](https://x.com/theo/status/2131897821595131938)
[Theo: T3 Code 0.1.16](https://x.com/theo/status/2131866365023965508)

[![Chart of Codex's share of usage in T3 Code: down to 14.3% on Dec 8 and back to 32.66% on Dec 11; the table below shows 32.7% share and 4.20M turns on Dec 11](/images/twitter-hots/2026-12-13/02-t3-code-codex-usage.jpg)](https://x.com/theo/status/2131897821595131938)

---

## 3. poteto: rageprompt like a super overlord

poteto posted: rageprompt like a super overlord. Below it is a list of prompts written as commands:

- Spawn a ton of agents to make 5 different versions of the game in parallel, keep the best and delete the others.
- Swarm 10,000 headless bots to grief the map until they clip through walls, dupe loot, or crash the server; save every crash as a replay seed and don't stop until all 10,000 pass.
- Have bots play 1,000 matches like the most disgusting rats imaginable, find every degenerate strategy, and patch out the boring ones.
- Find every implicit invariant in the loot and extraction loop (no dupes, no softlocks, no clipping out of bounds), and prove them or hand over a counterexample.
- Turn every scuffed bug into a permanent property test so the next swarm can never reintroduce it.
- Spawn 200 exploding cars downtown, profile until it holds 120fps, then delete half the codebase without breaking anything.
- Stop telling me "it works." I buy tokens for you to know what the problem is. Boot the game and verify it empirically.

The post ends with a list of words to yell at the swarm, including game design terms such as favor the shooter, bullet magnetism, coyote time, input buffering, pity timer, rubber banding, and AI director. poteto later replied: we should rename prompts to "op spells".

Before that, poteto had posted just updated my bio, with a video showing xQc's stream, where poteto's bio reads generational prompter.

**Why it matters**: This prompt writes parallel generation, bot swarm testing, property testing, and profiling as commands to agents, and it asks the agent to boot the game and verify for itself rather than report "it works." It shows one way of handing both testing and verification to a swarm of agents.

**Posts and sources**: [poteto: rageprompt like a super overlord](https://x.com/poteto/status/2131783153215766591)
[poteto: rename prompts to op spells](https://x.com/poteto/status/2131849254553747496)
[poteto: just updated my bio](https://x.com/poteto/status/2131567788917473286)

[![Card based on poteto's post: rageprompt like a super overlord, with the prompts to make 5 versions in parallel, swarm 10,000 headless bots, and stop saying it works](/images/twitter-hots/2026-12-13/03-poteto-rageprompt.jpg)](https://x.com/poteto/status/2131783153215766591)

---

## 4. poteto: skill compression, happening in real time

poteto posted: we are seeing this happen in real time. He was quoting his own post from October 9.

That post said there had been some chatter recently about software engineering skills. He was a bit torn: on one hand he felt software engineering principles and patterns are still important, and on the other he wondered whether there would come a point when they just won't matter anymore. Not that they are no longer useful, but that your own intuition can fill in the gaps as you use agents intuitively, rather than knowing explicitly what they are doing.

His analogy was the first iPhone: 20 years ago you had to be a professional with expensive equipment to film, and now just a phone and some creativity can produce content that is compelling to a new audience. He didn't know if there was a term for this, but wanted to call it skill compression: what used to be gatekept and prohibitive to experts becomes accessible to a new audience of creators with a whole new meta. The details fade away, and the craft is no longer in knowing the equipment and how to use it, but in how you use it creatively. The post ended by saying we are going to see a whole new generation of builders who've never seen or written a line of code build incredible things.

**Why it matters**: poteto didn't explain what he was seeing today; he only said it is happening in real time, and brought back a judgment he made two months earlier. The post ties the question of who gets to build things with agents to the concrete discussion of engineering skills.

**Posts and sources**: [poteto: we are seeing this happen in real time](https://x.com/poteto/status/2131814953074192871)
[poteto: the October 9 post on skill compression](https://x.com/poteto/status/2108697834581340358)

[![Card based on poteto's post: we are seeing this happen in real time, with the October 9 post's explanation of skill compression](/images/twitter-hots/2026-12-13/04-skill-compression.jpg)](https://x.com/poteto/status/2131814953074192871)

---

## 5. Devin: dabit3 says it is more of an operating system for AI Engineering

dabit3 posted: Some people still think Devin is a coding agent, but at this point it's more of an operating system for AI Engineering.

The attached image is Devin's new session screen. The machine options include Ubuntu, macOS, and Windows, with sizes from 2 vCPU and 8 GB up to 32 vCPU and 128 GB, disks from 128 GB to 512 GB, and options for an NVIDIA T4 and nested virtualization. The Outposts section lists EC2, Hetzner, NVIDIA Jetson Orin, and Steam Deck, with a note below that machine availability is configured by the selected environment in settings.

This discussion follows the previous day's news that Devin Bots can set up an outpost on machines you own.

**Why it matters**: Yesterday's discussion was about which machines Devin Bots can run on. Today's post widens Devin's positioning from a coding agent to the environment that runs those agents. The screenshot puts cloud machine sizes and outposts on your own devices in the same picker.

**Posts and sources**: [dabit3: Devin is more of an operating system for AI Engineering](https://x.com/dabit3/status/2131889856976695535)

[![Devin new session screen: machine options include Ubuntu, macOS, and Windows, with choices for CPU, memory, disk, and NVIDIA T4; the Outposts section lists EC2, Hetzner, NVIDIA Jetson Orin, and Steam Deck](/images/twitter-hots/2026-12-13/05-devin-operating-system.jpg)](https://x.com/dabit3/status/2131889856976695535)

---

## 6. badlogic: system design decisions, and the designs frontier models offer

badlogic posted: i've never had to make so many system design decisions in my life as i had to in the past 2 months.

He continued that frontier models (sota) still lure you in with designs that look ok at first glance on paper, and you have to resist. They are all terrible for anything that's more than a CRUD app. You might think it doesn't matter because the models will deal with anything, but it still does: they will happily build hundreds of thousands of lines of intermingled spaghetti modules, patch locally because context is limited, and mess things up globally, forming a self-reinforcing, ever growing ball of spaghetti. The only way he found to rein this in somewhat is providing strong guard rails by putting tons of thought into the system primitives, and forcing the model to use them. It's still spaghetti, but artisan spaghetti.

He summed up: human engineering is alive and well, and if you think you can relegate it all to frontier models, you and your agents are going to have a very bad time down the line. That doesn't mean frontier models aren't monsters when it comes to implementing complicated things with a high quality level, but they still need to know what to build and how on a very low level.

He also said hyper waterfall, meaning planning everything out ahead of time with a pile of design docs, PRDs, and the like, is also a bad idea, because none of that survives contact with the real world; iterate fast, fail, redesign. His last point: all abstractions and designs suck in their own ways, but you better understand your system's deficiencies, and frontier model agents are not a replacement for that.

**Why it matters**: The author of pi writes from his own practice, and the question he raises is not whether models can write code, but who decides how a system is designed. His answer is that people should design the system primitives and use them to constrain the model.

**Posts and sources**: [badlogic: system design decisions over the past two months](https://x.com/badlogicgames/status/2131828873130279236)
[badlogic: the designs frontier models offer](https://x.com/badlogicgames/status/2131829794702516336)
[badlogic: human engineering is alive and well](https://x.com/badlogicgames/status/2131830459738804480)
[badlogic: hyper waterfall is also a bad idea](https://x.com/badlogicgames/status/2131831553504198694)
[badlogic: understand your system's deficiencies](https://x.com/badlogicgames/status/2131832182612078767)

[![Card based on badlogic's posts: frontier models lure you in with designs that look ok on paper; the way to rein this in is putting thought into system primitives and guard rails; human engineering is alive and well](/images/twitter-hots/2026-12-13/06-badlogic-system-design.jpg)](https://x.com/badlogicgames/status/2131829794702516336)

---

## 7. Baku: a warm, headless Blender for agents

thdxr quoted a video and posted: this is one of the craziest videos i've seen someone make with the help of ai.

The quoted post is from kmdrfx: Meet Baku — warm, headless Blender for agents, with snapshots and exact rollback. Made this video with it. Agents write Psychoscript. The post adds that they are about to fully remove all Python from Blender with great performance gains.

The GitHub repository anomalyco/baku describes itself as agent-first headless Blender: a warm daemon, CLI + MCP, and the bpy API in JavaScript (Psychoscript, no Python). The README says there is no add-on and no arbitrary Python: agents get a confined language, exact rollback and snapshots in a headless Blender that stays warm, running on Linux x86_64 and macOS on Apple silicon. The repository was created on December 8, 2026, before this introduction post.

In the replies to thdxr, trq212 jokingly listed names such as "Opencode launches Baku," and thdxr replied that these names aren't remotely violent enough.

**Why it matters**: Letting agents operate Blender usually means running Python scripts. Baku switches to a confined language and provides snapshots and exact rollback, one way of reshaping a 3D tool so agents can try things repeatedly. The repository was created a few days before this discussion.

**Posts and sources**: [thdxr: one of the craziest videos made with the help of AI](https://x.com/thdxr/status/2131826189434069089)
[kmdrfx: Meet Baku](https://x.com/kmdrfx/status/2131825649447043423)
[anomalyco/baku](https://github.com/anomalyco/baku)

[![Frame from the Baku introduction video: a Blender viewport with the default cube on a grid floor and the object properties panel on the right](/images/twitter-hots/2026-12-13/07-baku-blender.jpg)](https://x.com/kmdrfx/status/2131825649447043423)

---

## 8. Codex: the switching costs created by remote machines

jerryjliu0 posted: imo Codex is the best app among the 3 frontier labs. He said it has legitimately introduced switching costs when new models came out in the past month (fable 5.2, Neon).

Specifically, it has the best remote machine handling. The bulk of his workloads run remotely on his Mac mini, but he can launch sessions from his computer or phone with no issue. If he shuts his laptop, nothing breaks, and he can continue on his phone. If he tries to set this up on Claude, he has to do it in two ways, both with tradeoffs: Claude through SSH breaks if his laptop is off for an extended period, and remote control can only be accessed via the web, and can only control that session.

He later added a correction: 6.3 Astra, not 6.2 Astra, and said 6.2 was a struggle.

jerryjliu0 was quoted by marcelosomers, who said this is underrated: Codex had remote machine support early on, he has it running on a Mac mini and a Linux NUC in the closet and it's genuinely magical, and he's shocked they've supported it this well for so long.

**Why it matters**: Beyond comparisons between models, this discussion puts the reason for staying at the app level: which machine the work runs on, and whether a session breaks when you switch devices. It is also one reason users don't necessarily switch tools when model rankings change.

**Posts and sources**: [jerryjliu0: Codex is the best app among the 3 frontier labs](https://x.com/jerryjliu0/status/2131618737291776108)
[jerryjliu0: correction to 6.3 Astra](https://x.com/jerryjliu0/status/2131822852295016518)
[marcelosomers: Codex remote machine support is underrated](https://x.com/marcelosomers/status/2131882948810928448)

[![Card based on posts by jerryjliu0 and marcelosomers: Codex is the best app among the 3 frontier labs, with the best remote machine handling, and most of his workloads run remotely on his Mac mini](/images/twitter-hots/2026-12-13/08-codex-remote-machines.jpg)](https://x.com/jerryjliu0/status/2131618737291776108)

---

## 9. Open-weight models: thdxr on the gap between closed and open

thdxr posted: people who are pro open-weight models have no issue with closed ones existing. He said the discrimination only goes in the other direction, and maybe we shouldn't be ok with closed models.

Later he posted: the gap between closed models and open weight models is the biggest it's ever been after yesterday. He then asked: why are we even talking about limiting access to open weight models.

ClementDelangue reposted the first one.

**Why it matters**: Read together, one post says people who support open weights don't object to closed models existing, and the other says that after yesterday the gap between closed and open-weight models is the biggest it has ever been. He treats that gap as a reason against limiting open-weight models.

**Posts and sources**: [thdxr: open-weight supporters don't object to closed models](https://x.com/thdxr/status/2131614816716410978)
[thdxr: the gap between closed and open-weight models](https://x.com/thdxr/status/2131792185213493552)

[![Card based on thdxr's posts: people who are pro open-weight models have no issue with closed ones existing; after yesterday the gap between closed and open-weight models is the biggest it's ever been](/images/twitter-hots/2026-12-13/09-open-weight-gap.jpg)](https://x.com/thdxr/status/2131792185213493552)

---

## 10. Interoperable Context: Manus and Ollama voice support

Manus posted: Your data belongs to you, whichever AI tool you pick next. They said they were thrilled to join Interoperable Context: agents work best when your documents and skills move with you, and that's the only way the future of agents generates greater value.

Replying to its own earlier post, Ollama said it decided to support this letter because you should be able to download your data and context from anywhere and keep it local. Its goal is to unlock more data and bring it local, just like how adding compatibility for the Anthropic and OpenAI model APIs helped run more models locally and privately. Your data should never go to any product or service without your permission, including those listed on the letter.

The Interoperable Context website says it was last updated on December 7, 2026. It says interoperable context gives customers the freedom to share their information across the AI tools they choose. Examples include a knowledge base shared across many agents; plugins, skills, and instructions reused from a single source in any agent; and documents and other artifacts that one agent creates and another can use. The site lists MCP, AGENTS.md, Agent Skills, and Agent Plugins as widely adopted foundations. In Manus's image, the Collaborators are OpenAI, Notion, Microsoft, and NVIDIA, and the Supporters include Manus, Ollama, OpenClaw Foundation, Dropbox, and others.

**Why it matters**: Coding agents increasingly rely on files such as AGENTS.md and skills. The letter argues that this context should be portable across tools, and Manus and Ollama joining shows the supporters now extend beyond the first few companies. The letter itself was published on December 7; today's new posts are two companies voicing support.

**Posts and sources**: [Manus: joining Interoperable Context](https://x.com/ManusAI/status/2131604318973460667)
[Ollama: supporting Interoperable Context](https://x.com/ollama/status/2131840599280300444)
[Interoperable Context website](https://interoperable-context.org)

[![Interoperable Context image: Collaborators are OpenAI, Notion, Microsoft, and NVIDIA; Supporters include Manus, Ollama, OpenClaw Foundation, Dropbox, Canva, and others](/images/twitter-hots/2026-12-13/10-interoperable-context.jpg)](https://x.com/ManusAI/status/2131604318973460667)
