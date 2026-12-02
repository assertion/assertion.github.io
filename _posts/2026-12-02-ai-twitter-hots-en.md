---
layout: post
title: "AI Twitter Hots · 2026-12-02"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Amazon Ergo, AWS, Bedrock, GPT-6.2 Cyber, OpenAI, Codex, Grok Bot, Gemini 4 Neon, Antigravity, T3 Code, NVIDIA, OpenClaw
lang: en
permalink: /2026/12/02/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-02
issue: 79
item_count: 8
headline: "Amazon open-weights Ergo, Grok Bot acts on events, and OpenAI launches GPT-6.2 Cyber"
highlights:
  - label: "Amazon Ergo"
    text: "Jeff Bezos announced Ergo, Amazon's open-weights mixture-of-experts model: 1.1 trillion parameters, 55 billion active per token, aimed at software engineering and agents. Official figures put throughput at about 400 tok/s on Bedrock, or 2,200 tok/s in a Turbo preview."
  - label: "Grok Bot"
    text: "The official account said Grok Bot now starts work as soon as an event happens, instead of polling apps on a schedule. Grok Build CEO Michael Truell added that it can listen to push notifications, just like a person."
  - label: "GPT-6.2 Cyber"
    text: "OpenAI introduced GPT-6.2 Cyber, a cybersecurity-focused model, and is funding up to USD 25 million in AWS credits for eligible essential-services customers. Early access is described as coming through the API, Codex, and Bedrock."
products: [Amazon Ergo, AWS, Amazon Bedrock, Trainium, GPT-6.2 Cyber, GPT-6 Astra, OpenAI, Codex, Grok Bot, Gemini 4 Neon, Antigravity, T3 Code, NVIDIA, OpenClaw, Spawn]
stats:
  - value: "2,200 tok/s"
    caption: "The Turbo output speed Bezos and AWS quote for Ergo on Trainium3 with the SRAM decoding chip; the standard Bedrock figure is 400 tok/s"
  - value: "74.2%"
    caption: "Official DeepSWE pass@1 for Ergo, first among U.S. open-weights models in Amazon's comparison and behind Kimi K3.1 Pro at 77.9% overall"
  - value: "USD 25 million"
    caption: "The cap on OpenAI-funded AWS credits for eligible essential-services customers; each eligible customer can receive USD 50,000, expiring March 31, 2027"
stat:
  value: "2,200 tok/s"
  caption: "The Turbo output speed Bezos and AWS quote for Ergo on Trainium3 with the SRAM decoding chip; the standard Bedrock figure is 400 tok/s"
---

Wednesday's timeline was dominated by an open-weights release. Jeff Bezos posted that Amazon is introducing Ergo: a 1.1-trillion-parameter mixture-of-experts model with 55 billion parameters active per token. Official materials position it for software engineering and agent workflows. It can be fine-tuned, modified, and built into commercial products, and it can run on your own hardware or on Amazon Bedrock. The same day, the Grok Bot account said the product can now start work as soon as an event happens, instead of polling apps on a schedule, and OpenAI introduced GPT-6.2 Cyber, a cybersecurity model, with AWS credits for eligible customers.

## Today's highlights

- **Amazon Ergo**: Bezos announced Amazon's 1.1T MoE open-weights model for coding and agents. Official figures are about 400 tok/s on Bedrock, or 2,200 tok/s in a Turbo preview.
- **Grok Bot**: The official account said it now starts work as soon as an event happens, rather than polling apps on a schedule.
- **GPT-6.2 Cyber**: OpenAI launched a cybersecurity-focused model and is offering up to $25 million in AWS credits to eligible essential-services customers.

## 1. Amazon open-weights Ergo

Jeff Bezos posted a four-part thread introducing Ergo as Amazon's new open model: a 1.1-trillion-parameter mixture-of-experts model with 55 billion parameters active per token. You can fine-tune it, modify it, and build it into commercial products, he wrote, and you can run it on your own hardware or on Bedrock.

The second post added the performance framing: as a U.S. open-weights model, it ranks first or second against all open models on the benchmarks Amazon cites. On Trainium3 plus a new SRAM-based decoding chip, Trainium3SR, Ergo can deliver 2,200 output tokens per second. The third post turned to chips: Trainium4 is on track for 10x the compute, 5x the memory bandwidth, and 2x the memory capacity of Trainium3. The fourth post pointed to the official write-up.

Amazon's article, dated December 1, 2026, describes Ergo as a fast, cost-effective frontier open-weights model for software engineering and agentic workflows. The AWS product page quotes 400 output tokens per second on Amazon Bedrock, and 2,200 tokens per second in Turbo mode, which is in limited preview. Pricing is $1 per million input tokens, $3 per million output tokens, and $0.03 per million cached input tokens. The same page lists a 1-million-token context window.

The benchmark numbers to use are the official ones. On DeepSWE, Amazon reports 74.2% pass@1 for Ergo, second in the list they show behind Kimi K3.1 Pro at 77.9%, and ahead of Claude Opus 5.5 at 71.3% and GPT-6 Astra at 71.2%. Amazon calls this first among U.S. open-weights models. On AutomationBench-AA, Ergo scores 70.0%, again behind Kimi K3.1 Pro at 73.3%. The gap is wider on Terminal-Bench Science 0.1: GPT-6 Astra 67.9%, Opus 5.5 61.2%, Kimi K3.1 Pro 35.7%, and Ergo 21.3%. On the internal FMR-Bench AI SWE number, Ergo leads the open-weights models they report at 65.4%, but still trails today's closed models, Opus 5.5 at 85.3% and GPT-6 Astra at 80.8%. These are Amazon's own runs, or scores they mark as coming from an independently run public leaderboard, not an independent reproduction here.

The AWS account also posted an intro video, calling Ergo a frontier open-weight model for coding and agents. Theo quoted Bezos and asked whether anyone had tried it yet, and how it felt.

**Why it matters**: A major U.S. cloud company is releasing its own large model with open weights, and it is aimed squarely at coding and agents. Speed and price are the headline, but Amazon's own tables also show a clear gap versus current closed models on some long-horizon science-coding benchmarks. Whether it is useful depends on whether you care more about throughput and self-hosting, or about the ceiling on long tasks.

**Posts and sources**: [Jeff Bezos: announcing Ergo (1 of 4)](https://x.com/JeffBezos/status/2127828099622695164) · [Jeff Bezos: rankings and 2,200 tok/s (2 of 4)](https://x.com/JeffBezos/status/2127828101250134067) · [Jeff Bezos: Trainium4 plans (3 of 4)](https://x.com/JeffBezos/status/2127828102856470601) · [Jeff Bezos: link to the official article (4 of 4)](https://x.com/JeffBezos/status/2127828104798457888) · [AWS: an open-weight model for coding and agents](https://x.com/awscloud/status/2127853202699661765) · [Theo: has anyone tried it](https://x.com/theo/status/2127866133227450755) · [Official article: Introducing Amazon Ergo](https://www.aboutamazon.com/amazon-ergo) · [AWS product page: Amazon Ergo](https://aws.amazon.com/products/ergo/)

[![Official Amazon artwork introducing the open-weights model Ergo](/images/twitter-hots/2026-12-02/01-ergo.jpg)](https://x.com/JeffBezos/status/2127828099622695164)

---

## 2. OpenAI launches GPT-6.2 Cyber and expands its AWS partnership

OpenAI's official account said GPT-6.2 Cyber is its new model, with "unprecedented cybersecurity capabilities" and more efficient token use. To help security teams put that to work, OpenAI is funding up to $25 million in AWS credits for cyber use cases in essential-services sectors, as part of an expanded partnership with AWS. The two teams will also work directly with customers through a joint forward-deployed engineering offering. Eligible customers will get early access to GPT-6.2 Cyber through the OpenAI API, Codex, and Amazon Bedrock. The post added that eligible AWS customers on Bedrock can already use GPT-6 Cyber through Daybreak Red, and GPT-6 Sol and GPT-6 Luna through Daybreak Blue.

The same day's official blog is more precise about timing: GPT-6.2 Cyber is coming soon to Bedrock; Daybreak currently leads with GPT-6 Cyber, Sol, and Luna. On the credits, the blog says the $25 million cap is OpenAI-funded, for eligible AWS customers in essential-services industries. Each eligible customer can receive $50,000 toward qualifying Daybreak models on Bedrock, and the credits expire on March 31, 2027. The post and the blog both note that, in less than six months on Bedrock, OpenAI models have grown faster than any other provider. The blog also says Amazon Bedrock Managed Agents for OpenAI is in public preview.

The same day, the UK's AI Security Institute said GPT-6 Astra and GPT-6.2 Astra have now solved Zero Energy, AISI's hardest cyber range to date. OpenAI's Greg Brockman amplified that post.

**Why it matters**: This is not a routine coding-model launch. OpenAI is packaging cybersecurity capability, cloud distribution, and credits for essential-services customers. If you already use Codex, or OpenAI models on Bedrock, the practical questions are whether you are in the early-access set and whether the credit program's industry and amount limits apply to you. Astra solving Zero Energy is an external evaluation signal in the same direction.

**Posts and sources**: [OpenAI: GPT-6.2 Cyber and AWS credits](https://x.com/OpenAI/status/2127923202923860274) · [Greg Brockman: expanding the AWS partnership](https://x.com/gdb/status/2127922680372633952) · [AISI: GPT-6 Astra and GPT-6.2 Astra solve Zero Energy](https://x.com/AISecurityInst/status/2127795033344819297) · [Greg Brockman: Astra for hard cyber tasks](https://x.com/gdb/status/2127818103748968594) · [Official blog: OpenAI and AWS expand their partnership at re:Invent](https://openai.com/index/openai-aws-reinvent-2026)

[![Official OpenAI artwork for the expanded AWS partnership at re:Invent](/images/twitter-hots/2026-12-02/02-openai-cyber.jpg)](https://x.com/OpenAI/status/2127923202923860274)

---

## 3. Grok Bot starts work as soon as an event happens

The Grok Bot account said the product now acts as soon as an event happens. If a prospect replies, an invoice is paid, or a teammate pings you in Slack, the Bot starts work right away instead of checking those apps on a schedule. The post included a short demo.

Grok Build CEO Michael Truell quoted the official post and wrote that Grok Bot can now listen to push notifications, just like a person.

The public changelog dated December 1 lists Grok Bot 1.6.0, focused on steadier routines and voice calls, and says it includes 1.5.0. The event-driven behavior — start work when something happens, rather than polling on a timer — is what the product account chose to highlight today. The 1.6.0 notes themselves cover things like what a routine does when it cannot read mail, plus call and settings fixes, so "listens to push notifications" should not be written up as the 1.6.0 feature headline.

**Why it matters**: If Grok Bot automations still depended on a schedule, they would always be a step behind. Starting as soon as an event arrives is closer to using the Bot as a coworker. Which apps it can actually listen to, and which permissions that takes, still depends on the triggers the product exposes.

**Posts and sources**: [Grok Bot: it now starts work when an event happens](https://x.com/bot/status/2127825509849743636) · [Michael Truell: it can listen to push notifications like a person](https://x.com/mntruell/status/2127871789552501168) · [Changelog: Grok Bot](https://grok.com/product/bot/changelog)

[![Official Grok Bot demo: starting work as soon as an event happens](/images/twitter-hots/2026-12-02/03-grok-bot.jpg)](https://x.com/bot/status/2127825509849743636)

---

## 4. Tobi publishes an inference server written by Neon and autoresearch

Shopify CEO Tobi Lütke posted that the code is up at [tobi/dgx-station-autoresearch](https://github.com/tobi/dgx-station-autoresearch). He said it was written from scratch by Neon and autoresearch, for about $500 of tokens. On his numbers, it is about 50% or more faster than an expert-tuned vLLM setup, starts 50x faster, and produces about 500 output tokens per second.

The GitHub repository was created at 22:26 UTC on December 1, 2026, almost the same moment he posted the link, so the public release is from today. The repo description calls it an autoresearched Rust plus SM103 CUDA LLM inference engine for an NVIDIA DGX Station GB300. After it went public, the repository continued to receive lint-and-docs cleanup commits.

A separate, earlier claim needs to stay dated: on November 30 he had already reported a first result — a pure Rust inference server, also written with Neon and autoresearch, that took DeepSeek 4.1-flash from 90 TPS on an NVIDIA-optimized vLLM setup to 425 TPS. That post was not in yesterday's digest. What is new today is the public repository, plus the additional figures he attached: more than 50% faster than expert-tuned vLLM, 50x faster startup, about 500 tok/s, and about $500 in tokens. Those numbers are the author's own, not a third-party benchmark.

**Why it matters**: This is a inspectable example of using a frontier model to write systems software. The model is Gemini 4 Neon, the method is autoresearch, and the artifact is an inference server for his own DGX Station. The numbers are striking, but they are still results from the author's hardware. Anyone who wants to check them can read the code published today.

**Posts and sources**: [Tobi Lütke: the public repo and added figures](https://x.com/tobi/status/2127894467030253948) · [Tobi Lütke: the November 30 result (DeepSeek 4.1-flash at 425 TPS)](https://x.com/tobi/status/2127474727698448777) · [GitHub: tobi/dgx-station-autoresearch](https://github.com/tobi/dgx-station-autoresearch)

[![Tobi Lütke sharing an inference server written with Neon and autoresearch, and the repository link](/images/twitter-hots/2026-12-02/04-tobi.jpg)](https://x.com/tobi/status/2127894467030253948)

---

## 5. Antigravity: updated terms, plus a first-anniversary Mission Report

Discussion of Google account bans tied to Antigravity is still going. On November 28, a developer publicly said their Google account had been banned; that incident itself is not from the past day. On the evening of November 30, Pacific time, 9to5Google and others reported that Google had updated Antigravity's terms of service: they spell out acceptable use more clearly, and they adjust the language around Google account bans so that a violation should be limited to Antigravity access, not the entire Google account. On December 1, Theo posted a video about those Google account bans and how they affect T3 Code.

The same day, the Antigravity account published Mission Report Episode 10, a first-anniversary recap that it called its biggest shipping sprint yet. The thread also links to earlier material, including the UI redesign, Gemini 4 Hydrogen for code maintenance, and bug triage with Hydrogen and Carbon. Most of that is recap, and should not be treated as if all of it shipped today.

**Why it matters**: If you still use Antigravity, or reach it through something like T3 Code, the terms change and the risk of a ban spilling into Gmail or a full Google account are more urgent than an anniversary video. The reported update is a response to recent alarm; the live terms and your own usage are what actually apply.

**Posts and sources**: [Theo: Google account bans tied to Antigravity, and the effect on T3 Code](https://x.com/theo/status/2127889004981096866) · [Antigravity: Mission Report Episode 10](https://x.com/antigravity/status/2127893291878293581) · [9to5Google: Google updates Antigravity terms to avoid account bans](https://9to5google.com/2026/11/30/google-antigravity-terms-account-bans/)

[![Thumbnail from Theo's video on Google account bans related to Antigravity, and how they affect T3 Code](/images/twitter-hots/2026-12-02/05-antigravity.jpg)](https://x.com/theo/status/2127889004981096866)

---

## 6. The SVG & 3D Design plugin in Codex

OpenAI's developer account, OpenAIDevs, posted a demo of Craig Dennis using the SVG & 3D Design plugin in Codex to create editable illustrations, interactive graphics, and 3D models. The hook is: what if you have never made an SVG or opened Blender? The post drew a large number of bookmarks, which suggests developers are treating it as something they can try immediately, not as another concept video.

The same account also posted a second video: the City Farmers team describes using Codex to help train a robot that picks up and stacks cubes, and to design a more delicate gripper. The model that moves the arm runs on a Raspberry Pi. Codex helped label and clean the training data, and helped train the model.

**Why it matters**: Codex is not being sold today on a new model score. It is being shown as a plugin that can emit editable graphics and 3D assets, and as a tool in a robot-data pipeline. If you already use Codex, this is something you can look for in the plugin list, not a roadmap slide.

**Posts and sources**: [OpenAIDevs: the SVG & 3D Design plugin in Codex](https://x.com/OpenAIDevs/status/2127908766104621540) · [OpenAIDevs: using Codex to help train a picking robot](https://x.com/OpenAIDevs/status/2127920075009302701)

[![OpenAIDevs demo: creating editable graphics and 3D models with the SVG & 3D Design plugin in Codex](/images/twitter-hots/2026-12-02/06-codex-svg.jpg)](https://x.com/OpenAIDevs/status/2127908766104621540)

---

## 7. NVIDIA ships verified agent skills, and OpenClaw says they are live

NVIDIA's newsroom, at GTC in Washington, D.C., announced NVIDIA-verified agent skills that teach agents to use specialized tools such as the CUDA-X libraries. The official wording is that this helps agents perform tasks with 60% more accuracy. The release also covers a new Vera RTX PRO Server and OpenShell, which is aimed at safer agent runtimes, and it lists adopters including CrowdStrike, Databricks, Palantir, and Perplexity.

The agent product OpenClaw quoted that announcement and said NVIDIA-verified CUDA-X skills are now live on OpenClaw, repeating the "60% more accuracy" figure. That figure comes from NVIDIA's news release; it is not an independent evaluation here.

**Why it matters**: When a coding agent needs to call a specialized library such as CUDA, teams have usually written their own skills or prompts. NVIDIA is now wrapping that in officially verified skills and putting them into runtimes such as OpenClaw. The accuracy claim is NVIDIA's. In practice, it still has to be checked on your own tasks.

**Posts and sources**: [NVIDIA Newsroom: making agents faster and safer](https://x.com/nvidianewsroom/status/2127710345762337195) · [OpenClaw: NVIDIA-verified CUDA-X skills are live](https://x.com/openclaw/status/2127875048057028968) · [Press release: NVIDIA and U.S. technology leaders make agents faster and safer](https://nvidianews.nvidia.com/news/nvidia-and-us-technology-leaders-make-agents-faster-and-safer)

[![Artwork from NVIDIA's announcement of verified agent skills and related infrastructure](/images/twitter-hots/2026-12-02/07-nvidia.jpg)](https://x.com/nvidianewsroom/status/2127710345762337195)

---

## 8. Spawn: a 10-person team with no human code review

a16z posted an interview clip in which Jacob Sansbury of Spawn says his 10-person team runs a game engine as complex as an operating system, and that they do not do human code review. He also said the thing they ship is untrusted code running in players' browsers, and that as a team they ship about a third of what Anthropic ships, with 10 people.

This is not a product launch. It is a team that has already taken human review out of the loop, talking about how they work. For teams that are handing more authority to coding agents, it is a useful extreme example, not a playbook to copy.

**Why it matters**: Once models can write and land large amounts of code, "do humans still review it?" becomes a process question. Spawn's answer is aggressive, and they are explicit about the risk: untrusted code in the browser. It is better treated as a discussion sample than as a release policy to clone.

**Posts and sources**: [a16z: Jacob Sansbury on Spawn's 10-person team and how they ship](https://x.com/a16z/status/2127870497828512199)

[![a16z interview still: Jacob Sansbury of Spawn on a 10-person team with no human code review](/images/twitter-hots/2026-12-02/08-spawn.jpg)](https://x.com/a16z/status/2127870497828512199)
