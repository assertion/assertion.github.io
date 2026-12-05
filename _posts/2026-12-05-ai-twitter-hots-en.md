---
layout: post
title: "AI Twitter Hots · 2026-12-05"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Qwen4, Qwen, Hugging Face, Ollama, Omarchy, Juice-1, MagicPath, Claude Code, Grok Bot, Grok for Builders, Grok Build, Copilot Fusion, GitHub Copilot, Antigravity, Cognition, Devin, Anthropic
lang: en
permalink: /2026/12/05/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-05
issue: 82
item_count: 10
headline: "Qwen open-sources Qwen4-35B, Claude Code's desktop app gets a refresh, and Juice-1 bets on design taste"
highlights:
  - label: "Qwen4-35B-A3B"
    text: "The Qwen team announced that Qwen4-35B-A3B is open-weight under Apache 2.0. It is a natively multimodal MoE model. The official post lists 35 billion total parameters, 3 billion active parameters per token, and a 1-million-token native context window. A Hugging Face blog gives a more detailed accounting, and says day-0 support shipped in transformers, llama.cpp, vLLM, SGLang, MLX, and other entry points. Quantized, it can run on a single GPU."
  - label: "Claude Code"
    text: "The Claude Code account collected a set of recent desktop-app improvements: Claude can draft CLAUDE.md, and you can edit it in the app along with memory and settings.json; a card explains why a /goal is unmet, and you can message a running subagent to steer it; the Changes pane can compare image before-and-after states. Some of these features are limited to paid plans in local sessions."
  - label: "Juice-1"
    text: "MagicPath's Pietro Schirano launched Juice-1, which he calls a \"design taste model,\" at 27 billion parameters. It is available in a research preview app and via API, and can also be used as a plugin for coding agents. On MagicPath's own Slop Off benchmark, the company says Juice outperforms Opus, Fable, Astra, and Gemini 4. That is a vendor benchmark, not an independent evaluation."
products: [Qwen4, Qwen, Hugging Face, Ollama, Omarchy, Juice-1, MagicPath, Claude Code, Grok Bot, Grok for Builders, Grok Build, Copilot Fusion, GitHub Copilot, Antigravity, Cognition, Devin, Anthropic]
stats:
  - value: "35B / 3B"
    caption: "The Qwen official post's figures for Qwen4-35B-A3B's total parameters and active parameters per token. The Hugging Face blog cites about 3.8B active parameters, plus about 20.5B PLE parameters"
  - value: "60"
    caption: "Copilot Fusion (max) in the GitHub Copilot CLI on Artificial Analysis Coding Agent Index v2.1"
  - value: "USD 4.13"
    caption: "Copilot Fusion's cost per task on the same index, below USD 6.86 for Gemini 4 Neon and USD 12.61 for Opus 5.5 in Claude Code"
stat:
  value: "35B / 3B"
  caption: "The Qwen official post's figures for Qwen4-35B-A3B's total parameters and active parameters per token. The Hugging Face blog cites about 3.8B active parameters, plus about 20.5B PLE parameters"
---

Saturday's timeline opened with an open-weight release. The Qwen team announced that Qwen4-35B-A3B is available under Apache 2.0: a natively multimodal mixture-of-experts model that the official post describes as 35 billion total parameters, 3 billion active per token, and a 1-million-token context window. Later in the same window, Claude Code collected a batch of practical desktop-app improvements, and MagicPath introduced Juice-1, a model it calls a design-taste model, also offered as a plugin for coding agents. Grok Bot, Grok Build, and GitHub Copilot Fusion each had news of their own.

## Today's picks

- **Qwen4-35B-A3B**: An Apache 2.0 open-weight multimodal MoE. The official post cites 35 billion total parameters, 3 billion active, and a 1-million-token context. Quantized, it can run on a single GPU, and it is already in Hugging Face, Ollama, llama.cpp, and other entry points.
- **Claude Code**: The desktop app can now draft and edit CLAUDE.md in place, message a running subagent, and compare image changes. Some of these features are limited to paid plans in local sessions.
- **Juice-1**: A 27-billion-parameter design model, available as a research preview, an API, or a coding-agent plugin. MagicPath's own benchmark claims it beats several frontier models; treat those scores as a vendor result.

## 1. Qwen open-sources Qwen4-35B-A3B, a 35-billion-parameter model that can run on one GPU

The Qwen team's official account announced Qwen4-35B-A3B as an Apache 2.0 open-weight, natively multimodal MoE model: 35 billion total parameters, 3 billion active per token, and a native 1-million-token context. The post says it outperforms dense Qwen3.8-27B and matches Qwen3.8-Flash-Next at about one-third the size. Enhanced agentic capabilities are aimed at long-document analysis, enterprise knowledge bases, and edge deployment, and a quantized build can run on a single GPU. Download links point to Hugging Face and ModelScope.

A Hugging Face blog dated December 4 gives a more detailed accounting: about 35 billion main parameters, about 3.8 billion active per token, plus about 20.5 billion Per-Layer N-gram Embedding (PLE) parameters, for roughly 56 billion in total. It supports native text, image, and video inputs, with text as the output. The post says Hugging Face worked with the Qwen team to ship day-0 support across transformers, llama.cpp, the Llama app, vLLM, SGLang, MLX, and Inference Providers and Endpoints, with BF16, FP8, OMLX, and GGUF quantized checkpoints. Repository metadata shows the model card was created on December 3 and updated on December 4. It is reasonable to treat this as the formal open-weight launch on the 4th, not as a repository that appeared only that day.

The ecosystem moved quickly. Ollama said you can run `ollama run qwen4`, or attach it to Claude Code with `ollama launch claude --model qwen4`, or launch it with Hermes Agent. Unsloth, vLLM, and SGLang also posted day-0 support. DHH first said he wanted to try it on Omarchy, then posted that Qwen4 35B finished his fastest Pong so far in five minutes, at around 100 tokens per second on an AMD machine; the screenshot was from Game Vibes Studio in the newly released Omarchy 4.6. Those are early hands-on notes, not a substitute for official evaluations.

**Why it matters**: This is an open-weight model clearly aimed at local and on-device use. It is not huge, but both the official post and the Hugging Face blog describe a 1-million-token context with multimodal and agentic work in mind. If you care about a local coding assistant, the official repos, the Hugging Face blog, and Ollama's launch commands are the easiest claims to check.

**Posts and sources**: [Qwen official: announcing Qwen4-35B-A3B](https://x.com/Alibaba_Qwen/status/2128672205282435077)
[Hugging Face: day-0 support and blog](https://x.com/huggingface/status/2128682577812914188)
[Ollama: local runs, including a hook into Claude Code](https://x.com/ollama/status/2128693037203419444)
[DHH: Qwen4 finishes Pong on Omarchy](https://x.com/dhh/status/2128974813524078615)
[Hugging Face model page](https://huggingface.co/Qwen/Qwen4-35B-A3B)
[Hugging Face blog](https://huggingface.co/blog/qwen4)
[ModelScope model page](https://modelscope.cn/models/Qwen/Qwen4-35B-A3B)

[![Qwen official graphic introducing Qwen4-35B-A3B's specs and capabilities](/images/twitter-hots/2026-12-05/01-qwen4.jpg)](https://x.com/Alibaba_Qwen/status/2128672205282435077)

---

## 2. Juice-1: MagicPath launches a "design taste model" that can plug into coding agents

Pietro Schirano of MagicPath introduced Juice-1, which he calls the first "design taste model." Unlike traditional LLMs, he said, Juice was trained to reason and work like a designer. On the company's own benchmark, the launch post says Juice consistently outperforms Opus, Fable, Astra, and Gemini 4. It is available today in a research preview app and via the API, and it can also be used as a plugin for coding agents — Schirano's favorite way to use it — including with apps such as ChatGPT and Claude. The site is [tryjuice.ai](https://tryjuice.ai).

He describes Juice as a small 27-billion-parameter model that "can fit on your computer and still beat Opus on our design benchmark." Those two claims should be kept apart: the sentence is about size and a vendor benchmark, and the launch materials do not offer a weights download. The public paths today are the research preview, the API, MCP, and the plugin, with the same credits working across those surfaces.

For evaluation, the company describes a test called Slop Off. It built a judge model that, it says, agrees with expert designers 82% of the time when telling strong pages from weak ones. Officially, 92% of Juice's pages came out free of slop, and the next-best model scored 67%. Details are at [tryjuice.ai/slop-off](https://tryjuice.ai/slop-off). This is a vendor comparison that uses a house-built judge and a house-chosen prompt set, not an independent benchmark.

**Why it matters**: Juice is not trying to be another general chat model. It is meant to sit under a coding agent as a design pass. If you use Claude Code, Codex, or a similar tool for front-end work, the official docs on installing it as a skill and MCP server are worth a look. The claim that it beats Opus, Astra, and Gemini 4 still rests on MagicPath's own evaluation page.

**Posts and sources**: [Pietro Schirano: introducing Juice-1](https://x.com/skirano/status/2128907172826288167)
[Research preview, API, and coding-agent plugin](https://x.com/skirano/status/2128907175087022383)
[Official evaluation write-up, Slop Off](https://x.com/skirano/status/2128907189079457881)
[tryjuice.ai](https://tryjuice.ai/)
[Platform and docs](https://tryjuice.ai/platform)
[Slop Off page](https://tryjuice.ai/slop-off)

[![Video thumbnail from the Juice-1 launch](/images/twitter-hots/2026-12-05/02-juice-1.jpg)](https://x.com/skirano/status/2128907172826288167)

---

## 3. Claude Code's desktop app can edit CLAUDE.md in place and message a running subagent

The Claude Code account collected a set of recent desktop-app improvements. The first, and the one that drew the most attention: Claude can now draft your CLAUDE.md, and you can edit it right in the app, along with memory and settings.json. The post says this is on paid plans, for local folders.

The same thread lists several more concrete changes. If you set a `/goal`, a card now tells you why it is not met yet. You can also message a subagent while it is running, to steer it mid-flight. Both of those are on paid plans in local sessions. Cmd+Shift+J (Ctrl+Shift+J on Windows) jumps to the next session that needs you. When an image changes in a local session, the Changes pane can show before and after — swipe, fade, or highlight the pixels that changed — and you can drop screenshots and files into a side chat to ask about them there. Most keyboard shortcuts can now be remapped; press Cmd+/ (Ctrl+/ on Windows) to see them. The browser, terminal, and side chats can shrink to a mini view in the corner.

The last post in the thread says you no longer need a folder or repo to get started. Sessions without a folder now preview the pages, images, and PDFs Claude makes, and cloud sessions can start without a repo. Worktrees are about 35% faster to create on Windows. The official close is: update the app to try it all.

**Why it matters**: These changes land on the everyday friction of agent work — how project instructions get written, how you stop a subtask that has gone sideways, and how you check visual diffs. The posts are also explicit about where paid plans and local sessions apply, which is worth reading before you update.

**Posts and sources**: [Claude Code: draft and edit CLAUDE.md in the desktop app](https://x.com/ClaudeDevs/status/2128934718662172914)
[/goal cards and mid-run messages to subagents](https://x.com/ClaudeDevs/status/2128934720297992587)
[Changes pane compares image before and after](https://x.com/ClaudeDevs/status/2128934721996681334)
[Remappable shortcuts and mini views](https://x.com/ClaudeDevs/status/2128934723670233490)
[Start without a folder; cloud sessions can start without a repo](https://x.com/ClaudeDevs/status/2128934725549224160)

[![Claude Code official video thumbnail: drafting and editing CLAUDE.md in the desktop app](/images/twitter-hots/2026-12-05/03-claude-code-desktop.jpg)](https://x.com/ClaudeDevs/status/2128934718662172914)

---

## 4. Grok Bot can place calls from your own phone number, and on iOS it can connect to Apple Health

The Grok Bot account posted a set of quality-of-life updates. The most visible: Grok Bot can now make calls from your own phone number. It also said the iOS app can connect to Apple Health, to track workouts, sync data from other apps, and answer questions about your health. Grok Build CEO Michael Truell added more detail: you can adjust speaking speed, the usage breakdown is clearer, and you can gesture directly on images. He wrote that little moments of delight matter in a tool you use every day, and asked what to ship next — and what currently annoys people.

In the same window, swyx published a long interview about Grok Bot 1.0, with Lauren (@poteto) and Matt showing a bot that goes to a coworker's bot in Slack, figures out a change, and comes back with a PR. That is a deeper look at the product shape, not a same-day changelog, but next to this round of polish it shows the team still wants Bot to feel like another colleague.

**Why it matters**: Phone calls and health data are concrete system permissions, and they show Grok Bot still moving toward doing real tasks on your behalf. If you already use it for work, speaking speed, usage, and image gestures may be the changes you actually feel.

**Posts and sources**: [Grok Bot official: calls from your own number](https://x.com/bot/status/2128928386970255681)
[Grok Bot official: Apple Health on iOS](https://x.com/bot/status/2128962106926243931)
[Michael Truell: speaking speed, usage, and image gestures](https://x.com/mntruell/status/2128955813611864110)
[swyx: a deep dive on Grok Bot 1.0](https://x.com/swyx/status/2128724609763877013)

[![Grok Bot official video thumbnail: placing a call from your own phone number](/images/twitter-hots/2026-12-05/04-grok-bot.jpg)](https://x.com/bot/status/2128928386970255681)

---

## 5. Grok for Builders: a program for developers and open-source maintainers

Eric Zakariasson announced Grok for Builders, a program for builders, developers, and open-source maintainers who want to build with Grok. His post says members get tokens, early access, and a direct line to the team building Grok. Applications go to [grok.com/builders](https://grok.com/builders).

The official page is more specific about the benefits: early access to new models and features, with a chance to shape them through feedback; everyone in the program gets Ultra; and you can take questions and feedback straight to the people building Grok. The page also says Ultra puts Grok Build, the Grok API, Grok, Grok Bot, and benefits on X under one account with one shared usage pool. The "tokens" in the launch post correspond, on the official page, to that Ultra allowance, not to a separately stated grant of a fixed token amount.

**Why it matters**: This is a formal path for xAI to bundle its coding tool, API, and Bot for developers. If you already build on Grok Build or the Grok API, the official page is a clearer inventory than the launch post.

**Posts and sources**: [Eric Zakariasson: launching Grok for Builders](https://x.com/ericzakariasson/status/2128904992685973913)
[Official application page](https://grok.com/builders)

[![Video thumbnail from the Grok for Builders launch](/images/twitter-hots/2026-12-05/05-grok-for-builders.jpg)](https://x.com/ericzakariasson/status/2128904992685973913)

---

## 6. Grok Build: a Project template to help migrate to post-quantum cryptography

The Grok Build account said the NSA has told organizations to migrate to post-quantum cryptography immediately. The team built a custom Project to help: it orchestrates agents to audit a codebase against the NSA's six actions and open PRs for the fixes. The post also offers USD 1,000 in credits for eligible teams. The fuller write-up is in the [official news post](https://grok.com/news/post-quantum-migration-with-grok-build).

That article is dated December 4 and says the NSA's appeal was issued on December 2. On credits, the page is more precise than the post: existing paid Teams and Enterprise organizations that start a project from the new Post-Quantum Upgrade Project template receive a one-time USD 1,000 credit grant per organization, applied against Grok model usage within that project. It is not an automatic grant for every user. The same article says Security Review now flags PRs that weaken post-quantum protections, and Vulnerability Remediation scans full repositories and proposes patches. Teams can also use a forward-deployed engineering fast-track to connect cloud environments, run initial audits, and kick off a migration.

**Why it matters**: A security advisory to "migrate now" is turned into a project template inside a coding tool, with a clearly scoped credit. If your team is facing TLS, certificate, and dependency upgrades, the six-step list in the official article is more useful than the slogan.

**Posts and sources**: [Grok Build official: the post-quantum migration Project](https://x.com/build/status/2129007832523792545)
[Official news post](https://grok.com/news/post-quantum-migration-with-grok-build)

[![Cover image from Grok Build's post-quantum migration write-up](/images/twitter-hots/2026-12-05/06-grok-build-pqc.jpg)](https://x.com/build/status/2129007832523792545)

---

## 7. Copilot Fusion takes first place on the Artificial Analysis coding-agent index

Microsoft CEO Satya Nadella amplified the result, saying Copilot Fusion is now number one on the Artificial Analysis Agent Index, delivering the highest quality of any coding agent tested, at up to 67% lower cost per task. The underlying figures come from [Artificial Analysis's post](https://x.com/ArtificialAnlys/status/2128897423720202341).

The benchmarkers write that Copilot Fusion orchestrates requests across multiple model families, including models from Anthropic and OpenAI. In the GitHub Copilot CLI, Copilot Fusion (max) scores 60 on Coding Agent Index v2.1, one point ahead of Gemini 4 Neon in the Antigravity CLI (xhigh, 59), and two points ahead of Claude Fable 5.2 in Claude Code (xhigh, 58) and Devin Fusion (Claude Opus 5.5 max plus GPT-6 Luna high, 58). On cost per task, Copilot Fusion is at USD 4.13, on the index's cost Pareto frontier, compared with USD 6.86 for Gemini 4 Neon (xhigh), USD 8.75 for Devin Fusion, and USD 12.61 for Opus 5.5 in Claude Code (max). It leads Terminal-Bench 4.1 at 71%, ahead of Opus 5.5 in Claude Code (max, 65%) and Gemini 4 Neon (65%). On SWE-Atlas-QnA-AA it scores 63%, behind Devin Fusion (68%) and Opus 5.5 in Claude Code (66%). On FrontierCode 2.0 it scores 46%, behind Claude Fable 5.2 at 49%. On tokens, Copilot Fusion uses about 7.7 million per task, roughly half of Opus 5.5 in Claude Code (max, 15.9 million).

Every one of those numbers comes from Artificial Analysis's own index and official post, and the comparisons are for specific configurations. They are not a claim that Copilot Fusion is first in every setting.

**Why it matters**: The gap at the top is only one or two points, but cost per task and token use differ by more than 2x. If you are choosing a coding agent, the more useful part of this index is the cost and the per-benchmark scores, not the headline rank.

**Posts and sources**: [Satya Nadella: Copilot Fusion takes the top spot](https://x.com/satyanadella/status/2128913324612219128)
[Artificial Analysis: Coding Agent Index v2.1 results](https://x.com/ArtificialAnlys/status/2128897423720202341)

[![Artificial Analysis graphic: Copilot Fusion's score and cost on the Coding Agent Index](/images/twitter-hots/2026-12-05/07-copilot-fusion.jpg)](https://x.com/ArtificialAnlys/status/2128897423720202341)

---

## 8. Antigravity brings remote agents closer to the local experience, and can watch Core Web Vitals in Chrome

Antigravity said that whether agents work locally or remotely, it is bringing them closer to the same experience. The weekend release lists: Terminal, source control / Git integration, setup scripts scoped to a repo or project, 80+ new plugins, bring-your-own credentials, browser use, uploads of your own skills, scheduled automations, and `/swarm`. DeepMind's Mohan called it a large release: remote agents now have browser use, scheduled actions, and `/swarm`.

The official thread spells out each item. Terminal drops you into an interactive shell inside the running cloud sandbox. Git integration lets you review diffs, stage changes, write commit messages, and push to GitHub without leaving the product. Setup scripts install runtimes and dependencies when a new cloud environment boots. New plugins include Canva, Firebase, Vercel, Notion, Supabase, Cloudflare, Netlify, Flutter, Linear, CodeRabbit, and Stripe, with one-click marketplace install and OAuth. Credentials are passed as environment variables or network secrets, kept out of the sandbox, and injected by the proxy only for requests to allowed hosts. Browser use lets agents open web apps, click through flows, inspect logs, and visually verify UI changes inside the cloud sandbox. Personal skill folders can be uploaded so they follow you into every cloud session. Scheduled automations can run hourly, daily, or weekly in the background, even when the laptop is closed. `/swarm` spins up a coordinated team of parallel cloud agents on a shared board, splitting coding, testing, and verification across isolated workers.

Earlier the same day, the official account also posted about Chrome DevTools for agents and Modern Web Guidance: an agent can trace a live site in Chrome, diagnose bottlenecks, change the code, and re-test until all Core Web Vitals pass.

**Why it matters**: This is not a new-model announcement. It is a push to make remote agents feel like a fuller development environment. If you already run cloud tasks in Antigravity, browser use, Git, schedules, and `/swarm` will change how you work.

**Posts and sources**: [Antigravity official: aligning remote and local](https://x.com/antigravity/status/2129018695574077667)
[Mohan: the weekend release](https://x.com/_mohansolo/status/2129020812846125450)
[Antigravity official: Chrome DevTools for Core Web Vitals](https://x.com/antigravity/status/2128950191965266342)

[![Mohan's graphic introducing Antigravity's weekend remote-agent release](/images/twitter-hots/2026-12-05/08-antigravity.jpg)](https://x.com/_mohansolo/status/2129020812846125450)

---

## 9. Cognition introduces Security Bot and ships an Xbox development plugin

Cognition, the company behind Devin, introduced Security Bot, aimed at helping security teams clear a backlog of open findings. Officially, it creates a remediation plan that clusters related findings and prioritizes them by severity and complexity; the bot pings code owners in Slack and follows up until each fix is merged; it keeps fixes merge-ready by resolving conflicts and closing duplicate work; and it remembers your feedback and applies it to future PRs. The entry point is [devin.ai/security](http://devin.ai/security).

The same day, the Devin developers account published an Xbox Development Plugin. Officially, Devin can set up the Xbox CLI, Visual Studio, and the GDK, and it already knows common setup traps. It can build the game, launch it, test controller input, and report only what it actually tested on PC, a controller, or a console. It can also playtest on Devin's Windows computer with an NVIDIA T4 GPU. The post says Devin can walk you through an ID@Xbox application, and that it can cut share-ready trailers and clips for X, TikTok, and YouTube. The company says you can earn up to USD 65,000 in credits when you start developing for Xbox with Devin. The entry point is [devin.ai/gaming](http://devin.ai/gaming).

Both are new product surfaces from Cognition in this window: one for security remediation, one for getting a game onto the Xbox toolchain.

**Why it matters**: The day after a funding announcement, Cognition did not stay only on valuation talk. It shipped two tryable entry points. Security Bot's pitch is end-to-end — cluster, nudge, and merge — and the Xbox plugin puts toolchain setup and playtesting in the product copy. Real projects will decide whether that holds, but the official pages already define the scope.

**Posts and sources**: [Cognition official: introducing Security Bot](https://x.com/cognition/status/2128964649962156146)
[Devin: Xbox Development Plugin](https://x.com/devindevelopers/status/2128894325475918218)
[devin.ai/security](http://devin.ai/security)
[devin.ai/gaming](http://devin.ai/gaming)

[![Cognition official video thumbnail introducing Security Bot](/images/twitter-hots/2026-12-05/09-cognition-security-bot.jpg)](https://x.com/cognition/status/2128964649962156146)

---

## 10. Anthropic publishes its pretraining-loss curve, and discusses how to pace the frontier

Anthropic said that OpenAI's Jakub Pachocki (tagged as @merettm in the post) recently shared the pretraining-loss trend for OpenAI's models, and that Anthropic's chief science officer, Jared Kaplan, is now sharing theirs. He also discusses the advantages and drawbacks of using loss as a measure for pacing the frontier. The article, dated December 4, is [Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier).

In the piece, Kaplan writes that Pachocki published OpenAI's pretraining-loss trend back to GPT-3.5, and proposed that labs could adopt "common limits" based on loss and other measurements, committing not to cross each limit until their ability to understand and monitor AI behavior had reached a matching milestone. Labs rarely share this kind of data. Kaplan says he is eager to collaborate on shared measures for pacing, and is responding in kind by publishing Anthropic's curve. He also notes that loss (often expressed as perplexity) measures how well a raw pretrained model compresses text, and does not depend on the second stage of training, reinforcement learning. The RL stage is what teaches models to solve problems, write code, and act as helpful, honest, and harmless assistants. Using loss as a cap, he argues, has three drawbacks: it misses a lot of what makes models capable — large-scale RL produced large gains on measures such as the Epoch Capabilities Index, with almost no change in loss; it is easy to Goodhart, because a lab can make its loss look worse without making the resulting model weaker; and a limit on pretraining loss alone would incentivize labs to scale RL instead, which may be a more dangerous path. Even so, he argues that loss is still a far better metric than total training compute, because algorithmic progress has been swift, and public discussion has often overestimated Anthropic's training compute.

The chart's caption is also careful: the datasets and units differ between Anthropic and OpenAI, so heights are not directly comparable. The lowest-loss internal Anthropic model on the plot is the most capable model the company has deployed internally. Some Claude losses were measured on a near-final checkpoint; models are dated at internal release, except Claude 1 and Claude 2, which are dated at public release.

**Why it matters**: This is not a product release. It is a rare, like-for-like data share between two frontier labs. It is also a reminder that a falling pretraining loss does not automatically mean better coding or agent performance. A lot of the gap that practitioners feel is created after pretraining, in RL.

**Posts and sources**: [Anthropic official: Kaplan shares the pretraining-loss curve](https://x.com/AnthropicAI/status/2128932614069444731)
[Research article: Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)

[![Anthropic official chart of pretraining-loss trends for Anthropic and OpenAI models; datasets and units differ, so heights are not directly comparable](/images/twitter-hots/2026-12-05/10-anthropic-loss.jpg)](https://x.com/AnthropicAI/status/2128932614069444731)
