---
layout: post
title: "AI Twitter Hots · 2026-12-06"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, OpenAI, Anthropic, cryptography, Antigravity, Gemini, Tinsel Alpha, OpenCode, OpenRouter, Vercel, Devin, Cognition, T3 Code, MiniMax Code, MiniMax, Advisor Mode, Forge, Amazon Ergo, Token Pass
lang: en
permalink: /2026/12/06/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-06
issue: 83
item_count: 8
headline: "OpenAI and Anthropic issue a joint cryptography statement, Antigravity hits 5 million weekly users, and Tinsel Alpha is free for now"
highlights:
  - label: "OpenAI and Anthropic"
    text: "On December 5 the two companies published a joint statement: while testing unreleased models, researchers at each lab separately found weaknesses in some of the cryptography that protects the internet. The statement says the weaknesses are in the underlying mathematics and have always existed, that they do not affect NIST's post-quantum standards, and that they are not an immediate threat to the public. Both companies are bringing their own migrations forward from several years out to the first half of 2027, with critical systems finishing earlier."
  - label: "Antigravity"
    text: "Antigravity lead Varun Mohan said the product has just hit 5 million weekly active users and that Gemini quota is being reset for everyone. DeepMind CEO Demis Hassabis reposted the note. The official account also unlocked a winter theme the same day, which is a visual update."
  - label: "Tinsel Alpha"
    text: "OpenRouter, OpenCode, and the Vercel Developers account all introduced a stealth model, Tinsel Alpha, inside this window. It is described as a small model for high-volume coding and tool-use tasks, with a 1-million-token context, and it is free for now. The maker has not been named. OpenRouter says it is not the developer, owner, or provider. The model is not open-weight and does not support Zero Data Retention."
products: [OpenAI, Anthropic, Antigravity, Gemini, Tinsel Alpha, OpenCode, OpenRouter, Vercel, Devin, Cognition, T3 Code, MiniMax Code, MiniMax, Advisor Mode, Forge, Amazon Ergo, Token Pass]
stats:
  - value: "5 million"
    caption: "Weekly active users for Antigravity, as announced by lead Varun Mohan, who also said Gemini quota is being reset for everyone"
  - value: "first half of 2027"
    caption: "The date OpenAI and Anthropic give in their joint statement for migrating their own systems to post-quantum cryptography, with critical systems finishing earlier"
  - value: "3x"
    caption: "T3 Code Mobile 2.5's claim: resuming the app after a dropped connection is now up to 3x faster"
stat:
  value: "5 million"
  caption: "Weekly active users for Antigravity, as announced by lead Varun Mohan, who also said Gemini quota is being reset for everyone"
---

Sunday's timeline opened with an unusual joint statement. OpenAI and Anthropic said that, while testing unreleased models, their researchers had separately found weaknesses in some of the cryptography that protects the internet, and that they are bringing their own move to post-quantum cryptography forward to the first half of 2027. On the coding-tools side, Antigravity announced 5 million weekly active users and a Gemini quota reset; a stealth model called Tinsel Alpha is free for now on OpenRouter, OpenCode, and Vercel AI Gateway; and Devin shipped /cloud-setup, a command that moves a local agent setup to the cloud.

## Today's picks

- **OpenAI and Anthropic**: A joint statement says unreleased models separately found mathematical weaknesses in some of the cryptography that protects the internet. The findings do not affect NIST's post-quantum standards and are not an immediate public threat. Both companies are bringing their own migrations forward to the first half of 2027.
- **Antigravity**: The product lead said weekly active users have reached 5 million, and Gemini quota is being reset for everyone.
- **Tinsel Alpha**: A stealth model aimed at high-volume coding and tool-use, with a 1-million-token context, is free for now on OpenRouter, OpenCode, and Vercel AI Gateway. The maker has not been named, and the weights are not open.

## 1. OpenAI and Anthropic issue a joint cryptography statement and bring their own migration forward to the first half of 2027

On December 5, Anthropic and OpenAI published essentially the same joint statement, minutes apart. In recent months, while testing unreleased models, researchers at the two labs separately found weaknesses in some of the cryptography that protects the internet. The weaknesses are in the underlying mathematics and have always existed. The statement says the findings do not affect NIST's post-quantum standards and are not an immediate threat to the public.

The companies say they promptly reported the weaknesses to the US government and have consulted closely on what to disclose and when. The government referred to these discoveries in its December 2 announcement. They support speeding up the move to post-quantum cryptography, because the new standards rely on different math and do not share the same weaknesses. The statement also says these weaknesses are unrelated to Anthropic's recent papers on lattice cryptography.

On their own systems, both companies say they are aggressively bringing the migration forward from several years out to the first half of 2027, with critical systems finishing earlier. They are not publishing methods or exact discovery timelines, have restricted access to the findings, and have tightened security around their most capable models. They are also increasing safeguards on commercial and internal models to keep them from being used to develop new attacks on widely used cryptography. The statement cites a piece published this week by Turing Award winner Shafi Goldwasser: slowing legitimate research will not prevent adversaries from making similar discoveries. Reuters later covered the same statement.

**Why it matters**: This is not another product update. It is the first time two frontier labs have jointly said that unreleased models found weaknesses in cryptography already used on the internet. It sits on the same news line as the NSA's December 2 call to move to post-quantum cryptography, and as yesterday's digest item on Grok Build's migration template, but the specific weaknesses, methods, and timelines remain unpublished. The joint statement is the document to read, and it should not be conflated with Anthropic's earlier public research on lattices.

**Posts and sources**: [Anthropic: the joint statement](https://x.com/AnthropicAI/status/2129264898932899987)
[OpenAI: the joint statement](https://x.com/OpenAI/status/2129265016436334731)
[Anthropic's statement](https://www.anthropic.com/news/joint-statement-cryptography)
[OpenAI's statement](https://openai.com/index/joint-statement-recent-advances-cryptography/)
[NSA announcement, December 2](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
[Shafi Goldwasser in Fortune](https://fortune.com/2026/12/04/ai-quantum-computing-cryptography-goldwasser-anthropic-lattice/)
[Reuters report](https://www.reuters.com/technology/openai-anthropic-speed-up-efforts-prevent-cryptography-attacks-2026-12-05/)

[![Official artwork for the OpenAI and Anthropic joint statement](/images/twitter-hots/2026-12-06/01-joint-statement.jpg)](https://x.com/AnthropicAI/status/2129264898932899987)

---

## 2. Antigravity hits 5 million weekly active users and resets Gemini quota for everyone

Antigravity lead Varun Mohan posted that the product is growing quickly, has just hit 5 million weekly active users, and is "resetting Gemini quota for everyone." He thanked users for feedback and said more is on the way. DeepMind CEO Demis Hassabis reposted the note.

A little earlier the same day, the Antigravity account announced that a winter theme had been unlocked, with a short video. That is a visual update, not the same news as the 5 million weekly users or the quota reset. Yesterday's digest already covered the weekend work to align the remote and local experience, along with Chrome DevTools and related updates. What is new today is the weekly-user figure and the across-the-board quota reset.

**Why it matters**: Five million weekly active users is an official usage figure, not a third-party estimate, and it comes with a quota reset that matters to people already close to their Gemini limit. The number is weekly active users. It should not be read as daily active users or as paying subscribers.

**Posts and sources**: [Varun Mohan: 5 million weekly users and a quota reset](https://x.com/_mohansolo/status/2129336314948681895)
[Demis Hassabis's repost](https://x.com/demishassabis/status/2129355455936037050)
[Antigravity: winter theme](https://x.com/antigravity/status/2129274607651692890)

[![Varun Mohan's post announcing 5 million weekly Antigravity users and a Gemini quota reset](/images/twitter-hots/2026-12-06/02-antigravity-5m.jpg)](https://x.com/_mohansolo/status/2129336314948681895)

---

## 3. Tinsel Alpha: a stealth model for coding agents, free for a limited time

The OpenRouter account announced a stealth model, `stealth/tinsel-alpha`, just after this window opened. It describes a small model for high-volume coding and tool-use tasks, free to use, with a 1-million-token context, meant for focused code edits, tool calls, and pulling key details from documents. The model page lists a 1,048,576-token context, text, image, video, file, and audio inputs, text output, and support for tool calling and structured outputs. The listed release date is December 4, 2026. OpenRouter also says it only routes requests and is not the developer, owner, or provider. The model is a stealth preview offered free to gather feedback. Prompts and completions may be retained by the provider but are not used for training; other use is governed by the Stealth Model Terms.

The Vercel Developers account and the OpenCode account posted in the same window. Vercel says Tinsel Alpha is available as a free stealth preview on AI Gateway, aimed at scalable coding and agent workflows, especially repeated coding subtasks and tool calling. In a multi-model workflow, a larger reasoning model can plan and handle complex work, while Tinsel Alpha takes focused edits, tool calls, and checks. The changelog is dated December 4 and states that the model does not support Zero Data Retention. The model name is `stealth/tinsel-alpha`, and it can be called through the AI SDK, compatible APIs, or a coding agent connected to AI Gateway.

OpenCode said Tinsel Alpha is free for the next few days, with a 1-million-token context, multimodal support, and no training on data, for high-volume coding and tool-use tasks, and that it is available only in limited regions. Third-party catalogs list it as `opencode/tinsel-alpha-free`, with a maximum output of 524,288 tokens, which does not exactly match the maximum-output figure on the OpenRouter page. No end date for the free period has been published. Later in the day OpenCode posted a short video titled "mr deepseeks," and OpenCode's thdxr quoted it, saying the team has been getting a lot of mileage from DeepSeek puns. That is a joke, not an official identification of the model. The maker is still unnamed.

**Why it matters**: This is a free stealth model clearly aimed at coding-agent subtasks, and it showed up on three paths people already use: OpenRouter, OpenCode, and Vercel. A few things should stay distinct: the weights are not open; the maker is unnamed; Zero Data Retention is not supported; and the free window is described only as "the next few days" or "the stealth period." It is reasonable to try on repetitive edits and tool calls, and unwise to send sensitive code.

**Posts and sources**: [OpenRouter: stealth/tinsel-alpha](https://x.com/OpenRouter/status/2129023077044670466)
[Vercel Developers: stealth preview on AI Gateway](https://x.com/vercel_dev/status/2129056611050070019)
[OpenCode: free for the next few days](https://x.com/opencode/status/2129061559817076877)
[OpenRouter model page](https://openrouter.ai/stealth/tinsel-alpha)
[Vercel changelog](https://vercel.com/changelog/tinsel-alpha-is-now-available-in-stealth-for-free-on-ai-gateway)

[![Vercel official graphic: Tinsel Alpha is available as a free stealth preview on AI Gateway](/images/twitter-hots/2026-12-06/03-tinsel-alpha.jpg)](https://x.com/vercel_dev/status/2129056611050070019)

---

## 4. Devin introduces /cloud-setup: one command to bring a local environment to the cloud

The Devin Developers account introduced `/cloud-setup`, one command to bring a local environment to the cloud. The official post lists skills, rules, and subagents; MCPs and plugins; secrets and environment variables; memory; and a draft environment blueprint. It also imports from other coding agents. The named list is Claude Code, Codex, Copilot, Antigravity, Gemini CLI, and Grok Build (Cursor and CLI). Nader Dabit later repeated the same list. The full documentation is at [docs.devin.ai](https://docs.devin.ai/work-with-devin/cloud-setup).

The docs are specific about how it works and what it will not do. You open the project in a local session in Devin Desktop, send `/cloud-setup`, and select what to send on each card. The scan is read-only: it does not run project code or installers, and it does not change, move, or delete project files. File contents stay on your computer until you click send. For secrets, the scan records only the name and the file that holds it; a value goes to Devin Cloud only when you select that secret and send it. In an Enterprise organization the Secrets card is hidden unless you send `/cloud-setup secrets`. The feature is on by default for self-serve plans, and for some Enterprise organizations; if it is missing, the docs say to contact the Cognition account team.

**Why it matters**: This connects a local agent setup to Devin Cloud, and the official import list covers several of the local tools people already use. The useful detail is in the docs: nothing is uploaded until you choose it, and secrets have to be selected one by one. If you already keep skills and rules in Claude Code or Codex and want the same setup in a cloud session, this is the command to try against the official documentation.

**Posts and sources**: [Devin Developers: introducing /cloud-setup](https://x.com/devindevelopers/status/2129055548788117924)
[Nader Dabit: the list of supported agents](https://x.com/dabit3/status/2129067820885426512)
[Official docs](https://docs.devin.ai/work-with-devin/cloud-setup)

[![Video thumbnail from Devin: typing /cloud-setup in a local session to send the setup to Devin Cloud](/images/twitter-hots/2026-12-06/04-devin-cloud-setup.jpg)](https://x.com/devindevelopers/status/2129055548788117924)

---

## 5. T3 Code 0.1.14: move an unfinished job to another machine, and resume on mobile up to 3x faster

Julius, of the T3 Code team, released version 0.1.14. If an agent is still running on your laptop and you need to leave, you can tell it to move the work elsewhere, or pick "Continue on another machine." The official description is that the conversation, the branch, and your uncommitted changes come along, and the agent picks up where it left off.

The same release also restores Antigravity usage-limit display. Julius later added: "Antigravity usage limits are back," and thanked DeepMind for an officially supported probe. That is the follow-through on the earlier note that T3 Code would bring Antigravity usage information back, not another unfulfilled plan.

Before getting on a plane he also shipped T3 Code Mobile 2.5: configurable fonts, the same thread-row customizations as on desktop, and a small upgrade to the model picker. The post says that resuming the app after a dropped connection is now up to 3x faster. Theo quoted the updates and called this the start of a Neon performance overhaul for mobile. He also said the team had pretty much entirely rewritten the Antigravity bindings since the last release, and that they "should be way more stable now." That last claim is his own assessment, not an independent evaluation.

**Why it matters**: Moving an in-progress agent session, including local changes, to another machine is a concrete workflow problem. Visible usage limits also remove a common frustration for Antigravity users. The "up to 3x faster" figure is about resuming after a dropped connection, not about every action in the app.

**Posts and sources**: [Julius: T3 Code 0.1.14, continue on another machine](https://x.com/jullerino/status/2129312986062094424)
[Julius: Antigravity usage limits are back](https://x.com/jullerino/status/2129353716734267722)
[Julius: T3 Code Mobile 2.5](https://x.com/jullerino/status/2129346016906465749)
[Theo: the start of a Neon performance overhaul for mobile](https://x.com/theo/status/2129348596642525664)
[Theo: the Antigravity bindings have been rewritten](https://x.com/theo/status/2129348795649704357)

[![Julius introducing T3 Code 0.1.14, which can move an in-progress job, including the branch and uncommitted changes, to another machine](/images/twitter-hots/2026-12-06/05-t3-code.jpg)](https://x.com/jullerino/status/2129312986062094424)

---

## 6. Advisor Mode in MiniMax Code: Flash does the work, the flagship only steers

The MiniMax Code account introduced Advisor Mode, in which two models share one task. The faster, cheaper M3.1-Flash runs the task end to end and has all the tools. The flagship M4 never touches a tool; at key moments it reads a snapshot of the conversation and offers brief course corrections. The official post's figures are the company's own tests: on hard tasks such as low-resource language retrieval, the success rate rises from 33.3% with M3.1-Flash alone to 49.5%, closing 79% of the gap to M4. M4 is called just 3.6 times per task on average, a drop of more than 95% in flagship output. Each task costs only 15% more than M3.1-Flash alone and 27% less than M4 alone, the lowest cost per solved task of the three setups.

A longer write-up by MiniMax's Jiachen fills in the prices and the limits. At public API rates (per million tokens, input / output / cache reads) M4 is $0.80 / $3.10 / $0.05 and M3.1-Flash is $0.15 / $0.60 / $0.015. On those prices, Advisor Mode costs about $1.29 per task, against about $1.12 for Flash alone and $1.78 for M4 alone, or $2.61 per solved task, 22% below either single-model setup ($3.36 and $3.34). The command example is `mcode --model minimax/MiniMax-M3.1-Flash --advisor minimax/MiniMax-M4`. The article also describes when the mode helps: tasks with many constraints, cross-file edits, or long debugging chains see a large payoff; short tasks, or highly obscure lookups whose sources never entered the context, are a poor fit for a read-only advisor. These are vendor results. Full benchmark numbers are promised in an upcoming MiniMax Code technical report.

**Why it matters**: This is not another larger model. It is a product mode that lets a cheap model run the loop while the flagship looks in occasionally. If you already use MiniMax Code, the official figures and the failure cases in the long article — large differences in step count and cost with and without the advisor — are worth checking. They are not an independent benchmark.

**Posts and sources**: [MiniMax Code: Advisor Mode](https://x.com/MiniMax_Code/status/2129132865522933774)
[Jiachen: the full write-up and evaluation](https://x.com/yujiachen_y/status/2129119869828579500)

[![Official MiniMax Code post introducing Advisor Mode and the company's evaluation figures](/images/twitter-hots/2026-12-06/06-minimax-advisor.jpg)](https://x.com/MiniMax_Code/status/2129132865522933774)

---

## 7. MiniMax shares Forge V2.0, the cluster-scale agentic RL system behind M4

MiniMax's Ryan Lee posted "What we changed in RL," pointing to a Hugging Face blog, "Forge V2.0: Cluster-Scale Agentic RL Systems and Algorithms Behind MiniMax M4." The MiniMax official account later reposted it. The blog is dated December 4, the day M4 was announced. What appeared in today's window is the technical write-up being shared and discussed. In the same thread, a slightly earlier post — December 5, 00:39 UTC, just before this window — said "MiniMax M4 is only the start," that the team had found the right path for scaling RL, and that M4.1 was on the way, with the caveat "I won't promise it outperforms Opus 5.5, but the gap will keep closing." That teaser itself is outside this window and is included only as context for the same discussion.

The blog looks back at Forge V1.0, which asked whether end-to-end RL could be made to work across black-box and white-box agents. V2.0 pushes the scale to about 3 trillion parameters, a 1-million-token context, and a cluster of 10,000 accelerators. During M4 development, dozens of Domain-Expert RL and Multi-Teacher On-Policy Distillation (MOPD) runs ran in parallel each day. The post describes predictive rollout scheduling, Encode–Prefill–Decode disaggregation, a low-latency Fast MegaEngine, an independent harness framework called AFlow, a unified Checkpoint Service, and a standby node pool. This is the company's account of its training system, not a new independent evaluation of M4.

**Why it matters**: M4's launch has already been covered. This post fills in the training infrastructure, and it is most useful to readers who care how agentic reinforcement learning is kept stable at cluster scale. The date matters: the blog is from December 4, and today's news is that the "what we changed in RL" write-up was pushed to the front. M4.1 remains a teaser.

**Posts and sources**: [Ryan Lee: What we changed in RL](https://x.com/RyanLeeMiniMax/status/2129046726778687931)
[MiniMax official repost](https://x.com/MiniMax_AI/status/2129376855816056867)
[Hugging Face blog: Forge V2.0](https://huggingface.co/blog/MiniMaxAI/forge-v2)

[![Architecture diagram from the MiniMax Forge V2.0 blog, showing the cluster-scale agentic RL system behind M4](/images/twitter-hots/2026-12-06/07-minimax-forge.jpg)](https://x.com/RyanLeeMiniMax/status/2129046726778687931)

---

## 8. Amazon Ergo 1.0 is now in Vercel Token Pass

The Vercel Developers account said Amazon Ergo 1.0 is now in Vercel Token Pass. The post describes it as trained for agentic coding, with a 1-million-token context and Zero Data Retention, and gives Token Pass pricing as $150 of tokens for $30 a month. The matching changelog is dated December 4; the post on X appeared inside today's window.

The changelog calls Ergo 1.0 Amazon's open-weight model for agentic coding, with a 1-million-token context, tool calling, and Zero Data Retention. Token Pass is an Early Access subscription for Pro teams: $30 per team per month for $150 in credit, usable in coding agents or apps connected to AI Gateway, including fx, Claude Code, Codex, Cline, and OpenCode, as well as apps built with the AI SDK. Usage is charged at the model's list price. Vercel says the same $30 buys five times as many Ergo tokens as it would at the provider's own rate. That is Vercel's statement about the subscription conversion, not an evaluation of the model. The model name is `amazon/ergo-1.0`. This is not the first release of Ergo 1.0; it is the model's addition to Token Pass as a featured option.

**Why it matters**: If you already use Vercel AI Gateway or Token Pass, this adds an open-weight coding model you can pick in tools such as Claude Code and Codex, with official Zero Data Retention. It should not be read as a new open-weight launch today. The weights were already available before this window.

**Posts and sources**: [Vercel Developers: Ergo 1.0 in Token Pass](https://x.com/vercel_dev/status/2129048065734574207)
[Vercel changelog](https://vercel.com/changelog/amazon-ergo-1-0-is-now-available-in-token-pass)

[![Vercel official graphic: Amazon Ergo 1.0 is now in Token Pass](/images/twitter-hots/2026-12-06/08-ergo-token-pass.jpg)](https://x.com/vercel_dev/status/2129048065734574207)
