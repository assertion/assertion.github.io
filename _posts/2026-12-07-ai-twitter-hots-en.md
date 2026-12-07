---
layout: post
title: "AI Twitter Hots · 2026-12-07"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, DHH, Gemini Ultra, Gemini Neon, Antigravity, Hugging Face, Nvidia, MiniMax, MFlashKV, Cognition, Devin, software factory, Linear, Vercel Board, fx, AI Systems Engineering
lang: en
permalink: /2026/12/07/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-07
issue: 84
item_count: 8
headline: "DHH says Gemini Ultra is worth a million dollars, Nvidia is buying Hugging Face, and MiniMax open-sources MFlashKV"
highlights:
  - label: "Gemini Ultra and Neon"
    text: "DHH said a USD 200-per-month Gemini Ultra subscription is, by his rough estimate, worth at least a million dollars. Until recently, he wrote, a million dollars would have paid for four or five programmers for a year; Neon is now unquestionably getting more done in a month. He still has not managed to max out the subscription, because a reset arrives whenever he gets close. The same day, Antigravity lead Varun Mohan said users can now turn on a visualization of context-window usage and quota in settings."
  - label: "Hugging Face and Nvidia"
    text: "On December 6, CBS Face the Nation interviewed Hugging Face CEO Clem Delangue. The show introduced Hugging Face as an AI company in the process of being acquired by Nvidia, and the host stated on air that Nvidia is acquiring the company for USD 13 billion. Delangue said he still trusts Nvidia and described the surrounding controversy as feeling like a smear campaign and a trial by headlines, not something grounded in facts. He said he wants to get back to building."
  - label: "MFlashKV"
    text: "MiniMax's Ryan Lee said the company is open-sourcing MFlashKV, an I/O engine that puts KV cache on NVMe SSDs. His estimated cost per gigabyte is USD 220 for HBM, USD 10 to USD 34 for DRAM, and USD 1.25 for SSD. In the company's own 768-session MiniMax-M4 replay, the SSD-backed setup matched all-HBM at 14.2 milliseconds median per output token. Those figures are the vendor's estimates and replay, not an independent benchmark."
products: [Gemini, Gemini Ultra, Neon, Antigravity, Hugging Face, Nvidia, MiniMax, MFlashKV, Cognition, Devin, Linear, Vercel Board, fx, Latent Space]
stats:
  - value: "USD 1 million"
    caption: "DHH's rough estimate of what a USD 200-per-month Gemini Ultra subscription is worth; he said Neon now gets more done in a month than four or five programmers once did in a year"
  - value: "USD 13 billion"
    caption: "The acquisition price for Nvidia's purchase of Hugging Face, as stated by the Face the Nation host; the show described the deal as still in process"
  - value: "USD 1.25"
    caption: "MiniMax's estimated cost per gigabyte of SSD, compared with USD 220 for HBM in the same post"
stat:
  value: "USD 1 million"
  caption: "DHH's rough estimate of what a USD 200-per-month Gemini Ultra subscription is worth; he said Neon now gets more done in a month than four or five programmers once did in a year"
---

Monday's timeline opened with DHH putting a price on Gemini Ultra. A $200-per-month subscription is, by his rough estimate, worth at least a million dollars, and Neon is now getting more done in a month than four or five programmers once did in a year. On the same product line, Antigravity added a visualization for context-window usage and quota. Elsewhere, Hugging Face CEO Clem Delangue appeared on CBS Face the Nation, where the host said Nvidia is acquiring the company for $13 billion. And MiniMax introduced MFlashKV, which puts KV cache on SSDs.

## Today's picks

## 1. DHH: a $200 Gemini Ultra plan is worth a million dollars, and Neon got Omarchy running on a tablet

DHH posted a string of notes about Gemini Ultra and Neon. He started with a blunt valuation: a $200-per-month subscription is, in his casual estimate, worth at least a million dollars. Until recently, he wrote, a million dollars would have paid for four or five programmers for a year; Neon is now unquestionably getting more done in a month. He later added that he still has not managed to max out the Gemini subscription once. Whenever he even gets remotely close, a reset arrives. Never before, he said, has $200 gone so far; it feels like a productivity glitch in the matrix. DeepMind CEO Demis Hassabis reposted the valuation.

The same thread included a more concrete example. Neon has been ripping through the work of getting Omarchy running natively on the Xiaomi Pad 9 Pro with the new XRING O3 processor, using a webcam for feedback. The work started the day before, and DHH said it is already fully usable. These are his own usage notes and estimates, not official benchmarks, and they are not a measure of paying users.

On the product side, Antigravity lead Varun Mohan announced a small, highly requested feature: users can now go to settings and turn on a visualization of context-window usage and quota. He noted that a larger context window does not mean better quality and can simply increase quota usage; the team wanted more transparency in the app. This is a follow-on change on the same product line, not a repeat of the previous day's weekly-active-user figure or the across-the-board quota reset.

**Why it matters**: DHH's estimate puts a sharp number on whether a $200 plan is a bargain, and Hassabis's repost carried the discussion beyond the usual coding-tools circle. The more practical parts are the second half: Neon's progress on a new tablet, and Antigravity finally showing context and quota in the UI. Keep the categories straight: the million dollars is a personal estimate, the resets are what he has observed, and the visualization is the official new feature.

**Posts and sources**: [DHH: a $200 Gemini Ultra plan is worth at least a million dollars](https://x.com/dhh/status/2129494369015153107)
[DHH: he still has not maxed out the Gemini subscription](https://x.com/dhh/status/2129507404060746122)
[DHH: Neon got Omarchy running on the Xiaomi Pad 9 Pro](https://x.com/dhh/status/2129496247622901948)
[Varun Mohan: Antigravity can now visualize context and quota](https://x.com/_mohansolo/status/2129671417801441444)

[![DHH's photo of Neon getting Omarchy running on a Xiaomi Pad 9 Pro](/images/twitter-hots/2026-12-07/01-gemini-neon.jpg)](https://x.com/dhh/status/2129496247622901948)

---

## 2. Hugging Face is being acquired by Nvidia: Clem Delangue on Face the Nation

On December 6, CBS Face the Nation interviewed Hugging Face CEO Clem Delangue. The show's own post introduced him as the CEO of an artificial intelligence company in the process of being acquired by Nvidia. The host asked, given the controversy, whether he still trusts Nvidia with his company. Delangue said yes. The whole episode, he said, sounds like a smear campaign and a character assassination, a trial by headlines rather than something based on facts. He said he and others are excited to get back to work, back to building, and back to making AI safer.

In the published transcript, the host also stated the price: Nvidia is acquiring the company for $13 billion. Delangue did not contradict that figure in his answer. What needs to stay precise is the sourcing: the dollar amount and the "in the process of being acquired" framing come from the host and the show's introduction. This is not a fresh closing announcement. The same program also discussed investigations around Nvidia; that is a separate thread, and it is not evidence that the transaction has already closed.

The first part of the interview also asked about the OpenAI and Anthropic joint cryptography statement from the previous day. Delangue said he is quite concerned, that the information available so far is limited, and that more transparency is needed. He also argued that it is striking how much risk is concentrated in two frontier labs. The joint statement itself was the previous day's news; it appears here only as interview context.

**Why it matters**: This is the Hugging Face CEO answering, on national television, whether he still trusts the company that is buying his. The price and the "in process" description come from the host and the show, so they should be read against the [CBS transcript](https://www.cbsnews.com/news/clement-delangue-hugging-face-ceo-face-the-nation-transcript-12-06-2026/), not rewritten as a completed deal.

**Posts and sources**: [Face the Nation: the CEO of Hugging Face, a company being acquired by Nvidia, is interviewed](https://x.com/FaceTheNation/status/2129612668415701311)
[Face the Nation: Delangue on whether he still trusts Nvidia](https://x.com/FaceTheNation/status/2129622815192105429)
[CBS interview transcript](https://www.cbsnews.com/news/clement-delangue-hugging-face-ceo-face-the-nation-transcript-12-06-2026/)

[![A still from the CBS Face the Nation interview with Clem Delangue](/images/twitter-hots/2026-12-07/02-huggingface-nvidia.jpg)](https://x.com/FaceTheNation/status/2129622815192105429)

---

## 3. MiniMax open-sources MFlashKV, an engine that puts KV cache on SSDs

MiniMax's Ryan Lee announced in-window that the company is open-sourcing MFlashKV, a high-performance NVMe I/O engine for KV caching on SSDs. The estimated cost per gigabyte in his post is $220 for HBM, $10 to $34 for DRAM, and $1.25 for SSD. In the company's own 768-session MiniMax-M4 replay, the SSD-backed KV setup matched all-HBM at 14.2 milliseconds median per output token. The official MiniMax account later reposted the note. The code is at [MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV). The repository was created on December 5; the public write-up and the discussion landed inside today's window.

Public materials describe MFlashKV as an engine that lets accelerator kernels read and write 4 KiB blocks on an NVMe SSD, with paths for CUDA (SM90+) and Ascend 950, under an MIT license. The performance and cost numbers are MiniMax's own estimates and replay, not an independent benchmark, and a median is not a tail latency figure. It is better read as an open-source move on the question of whether long-context, multi-session KV can move from expensive HBM onto cheaper SSDs, not as proof that SSDs can generally replace HBM.

**Why it matters**: This is not another model drop. It is a concrete open-source release on the inference storage path. The numbers are striking, but they are the vendor's. If you care about the memory cost of long sessions and concurrent agents, the post and the repository are more useful than the slogan.

**Posts and sources**: [Ryan Lee: open-sourcing MFlashKV](https://x.com/RyanLeeMiniMax/status/2129608621751505135)
[Official MiniMax repost](https://x.com/MiniMax_AI/status/2129743082510033140)
[GitHub repository MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV)

[![Ryan Lee's graphic for MFlashKV, comparing the estimated cost per gigabyte of HBM, DRAM, and SSD](/images/twitter-hots/2026-12-07/03-mflashkv.jpg)](https://x.com/RyanLeeMiniMax/status/2129608621751505135)

---

## 4. David Senra talks with Scott Wu again, about the $78 billion valuation announced on December 3

Podcast host David Senra posted, inside the window, his second long conversation with Scott Wu, CEO of Cognition, the company behind Devin. Senra wrote that they recorded about an hour after Cognition announced the raise. The raise itself was on December 3. The official post, "Cognition at $78B," says the company has raised over $3 billion at a $78 billion valuation, led by Founders Fund, General Catalyst, Lightspeed, Khosla Ventures, and Avenir. What appeared in today's window is the interview and the discussion around it, not the first announcement of the valuation.

The same official post also gives business figures: since the previous round in September, daily merged Devin PRs are up 95%, and the revenue run-rate has grown from nearly $900 million to over $1.4 billion. The company also launched Devin Bots and Devin Security 2.0. In a follow-up post inside the window, Senra added a team detail: about 500 to 600 people work at Cognition, and more than 140 of them are former founders. Those are statements from the podcast host and the company blog. They should be checked against the originals, not treated as an independent audit.

**Why it matters**: If you follow Devin and Cognition, the interview puts the December 3 raise back on today's timeline and adds on-the-record color about the team and customers. The important split is the dates: the $78 billion valuation and the $1.4 billion run-rate were already published on December 3. Today is the interview that talks through them.

**Posts and sources**: [David Senra: a second conversation with Scott Wu](https://x.com/davidsenra/status/2129576599511032172)
[Senra: Cognition has about 500 to 600 people, and more than 140 are former founders](https://x.com/davidsenra/status/2129629455576686894)
[Cognition official blog (2026-12-03): Cognition at $78B](https://cognition.com/blog/cognition-at-78b)

[![Video cover for David Senra's second interview with Cognition CEO Scott Wu](/images/twitter-hots/2026-12-07/04-cognition-senra.jpg)](https://x.com/davidsenra/status/2129576599511032172)

---

## 5. The software-factory debate: shared team agent infrastructure, or a planned economy?

The argument over whether anyone should build a "software factory" continued in-window. Warp's Zach Lloyd pushed back on the idea of a factory as a machine that disintermediates people and decides what to build. In his view, factories versus not is the pets-versus-cattle debate, not capitalism versus socialism. Coding agents, he argued, should be treated as core infrastructure a team uses to produce and improve software, not as individual apps. He later sharpened the definition: when he says "software factory," he means shared team agent infrastructure, defined in code, running in the cloud, and easy to measure and improve, as opposed to every developer inventing an ad hoc, local, unmeasurable, and unshared way of working. He would bet that every team will eventually have an engineered agent system in the cloud, with common guardrails, reporting, and measurement, while ideas and guidance still come from people. The word "factory," he said, is what makes the idea sound more controversial than it is.

Linear CEO Kari Saarinen framed factories as automation. In his view, you should automate only what you understand well, what happens at high volume, and what you do not want to do, or where your own effort does not change the output: bug fixes, docs and assets, removing leftover feature flags, having an agent do QA, and ongoing performance work. The example from his own company is that bug reports are triaged into Linear, an agent starts an investigation, connects over MCP, and produces a fix. In another post, he wrote that at Linear, 90% of bug reports get auto-fixed. That is a claim from the product's CEO, not a third-party audit.

**Why it matters**: The value of the debate is not in picking a side, but in separating the term into different objects. Zach is talking about shared, measurable team infrastructure. Kari is talking about automating high-volume, low-creativity work, and he offered Linear's own 90% figure. The useful reading is the definitions, not the label.

**Posts and sources**: [Zach Lloyd: factories versus not is pets vs cattle, not a clash of ideologies](https://x.com/zachlloydtweets/status/2129583599775105146)
[Zach Lloyd: a factory is shared team agent infrastructure](https://x.com/zachlloydtweets/status/2129586479466689020)
[Kari Saarinen: only build factories for low-creativity, high-volume work](https://x.com/karrisaarinen/status/2129481373199343979)
[Kari Saarinen: call them automation, and 90% of Linear bug reports are auto-fixed](https://x.com/karrisaarinen/status/2129737435324260549)

[![A card based on Zach Lloyd's post: a software factory is cloud-hosted team agent infrastructure with guardrails and measurement](/images/twitter-hots/2026-12-07/05-software-factory.jpg)](https://x.com/zachlloydtweets/status/2129586479466689020)

---

## 6. Guillermo Rauch: local versus remote agents is a false dichotomy, and Vercel Board is for agents everywhere

Vercel CEO Guillermo Rauch wrote that local versus remote agents is a false dichotomy, and that the real picture is agents everywhere. He described Vercel Board as a way to help agents coordinate work across local, cloud, and hybrid setups, without being tied to one harness or model, and with bring-your-own subscriptions. His conclusion was that there will never be one agent, one model, or one factory, and that the right move is to ride the wave.

This is a product lead describing a coordination layer, not a versioned launch note, and the post does not give pricing or an availability window. It is also a different product from fx, which Rauch mentioned the same day: Board is about coordinating agents across environments, while fx is a concrete coding agent.

**Why it matters**: Once local CLIs, cloud sessions, and hybrid orchestration all exist at once, "pick one place for the agent to live" becomes a false choice. Rauch is putting Board on the coordination layer rather than offering another do-everything agent. That distinction is useful; what it can connect to, and how it is billed, still has to come from product docs rather than from this post alone.

**Posts and sources**: [Guillermo Rauch: agents everywhere and Vercel Board](https://x.com/rauchg/status/2129681590657888542)

[![A card based on Guillermo Rauch's post: Vercel Board coordinates agents across local, cloud, and hybrid environments](/images/twitter-hots/2026-12-07/06-vercel-board.jpg)](https://x.com/rauchg/status/2129681590657888542)

---

## 7. fx passes 20,000 core tests: a tiny open-source coding agent written in Zig

Rauch also wrote about [fx.sh](https://fx.sh) in-window: the project has passed 20,000 core tests, out of about 30,000 total verifications for each release. His argument is that the stronger the verification loop, the faster agents can land PRs, and the higher the quality of the product. The site describes fx as a tiny, open, native coding agent written in Zig. The current build is experimental v0.0.18, the binary is about 6.87 MiB, the license is Apache-2.0, and it is model-agnostic, with support for both local and cloud inference. The page is explicit that the project changes frequently and should be used at your own risk.

The 20,000 figure is the author's count of core tests, not an external benchmark score, and it does not mean fx is ready to be a default production tool. It reads more like a progress update for a small, embeddable coding harness.

**Why it matters**: Against the grain of large IDE agents, fx is a small native binary that can be embedded, and it is using test count to describe its verification loop. The number comes from the author, and the product is still marked experimental. The useful next step is to read the site and the testing claims, not to swap out an existing tool on the basis of the post alone.

**Posts and sources**: [Guillermo Rauch: fx has passed 20,000 core tests](https://x.com/rauchg/status/2129406860239520128)
[fx website](https://fx.sh)

[![Guillermo Rauch's graphic showing fx passing 20,000 core tests](/images/twitter-hots/2026-12-07/07-fx.jpg)](https://x.com/rauchg/status/2129406860239520128)

---

## 8. swyx: "The Case for AI Systems Engineering," presented at AI Engineer Sydney

Shawn Wang (swyx) published a new essay, "The Case for AI Systems Engineering," and said he was giving the keynote at AI Engineer Sydney. The piece pushes back on a set of familiar slogans: "Software is solved," "Taste is the bottleneck," "Ambition is the bottleneck," "Try my skill, it changes everything," and "Introducing NewModel, our most powerful model yet." Those lines can sound cool, he wrote, but they are fundamentally unserious. AI engineering, in his view, needs a systems approach with the kind of credibility ML engineering has built over time. Photos from the room show a packed house.

This is a methods essay and a conference talk, not a product release. It does not announce a new model or a new benchmark. It asks what engineering should still build when model drops and new skills have become everyday noise.

**Why it matters**: When the timeline is full of new models and claims that one skill changes everything, the essay pulls the discussion back toward systems engineering. It is better read as a correction to the recent narrative than as a product story.

**Posts and sources**: [swyx: The Case for AI Systems Engineering](https://x.com/swyx/status/2129719320594812968)
[The essay on Latent Space](https://latent.space/p/aisys/)

[![swyx's graphic listing familiar slogans that, in his view, should give way to systems engineering](/images/twitter-hots/2026-12-07/08-swyx-ai-systems.jpg)](https://x.com/swyx/status/2129719320594812968)
