---
layout: post
title: "AI Twitter Hots · 2026-12-01"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Grok Build, Cursor, Claude Security, Claude Projects, Claude Sonnet 4.5, OpenCode, Inkling-2-Mini, Pi, Anthropic
lang: en
permalink: /2026/12/01/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-01
issue: 78
item_count: 6
headline: "Cursor is renamed Grok Build, Claude Security reviews PRs in GitHub Actions, and Sonnet 4.5 leaves the API"
highlights:
  - label: "Grok Build"
    text: "The Cursor desktop app is now officially Grok Build. The company is keeping the Cursor logo and says the IDE, cloud agents, and third-party models still work as before. It also says the Agents Window has been rewritten and is 3x more responsive."
  - label: "Claude Security"
    text: "The Claude Security plugin for Claude Code can now run as a GitHub Action: it reviews pull requests for vulnerabilities, suggests fixes you can commit, and can block the merge. The plugin is still in beta, and the Action does not support subscription sign-in."
  - label: "Sonnet 4.5"
    text: "Claude Sonnet 4.5 has been retired from the Claude API on schedule. Requests to it now fail. Anthropic recommends migrating to Sonnet 5.5; other cloud platforms may follow a different timetable."
products: [Grok Build, Cursor, Claude Security, Claude Code, Claude Projects, Anthropic, Claude Sonnet 4.5, OpenCode, Inkling-2-Mini, Pi, Hugging Face]
stats:
  - value: "3x"
    caption: "The official Grok Build article says the rewritten Agents Window is 3x more responsive"
  - value: "70.8%"
    caption: "Terminal-Bench 2.1 pass@3 for Inkling-2-Mini-pi-adapted under a one-hour budget; the base model scored 56.2% under the same evaluation setup"
  - value: "125T"
    caption: "Token usage OpenCode reported for Hy4 flash in its first two weeks, across 164.8K users"
stat:
  value: "3x"
  caption: "The official Grok Build article says the rewritten Agents Window is 3x more responsive"
---

Tuesday's timeline was dominated by a rename. Cursor's product is now being brought under the Grok Build name, and the company says the Agents Window has been rewritten to respond faster and use less memory. The same day, Anthropic made Claude Security available as a GitHub Action that can review pull requests, and opened the new Projects experience to Team and Enterprise plans. Claude Sonnet 4.5 also left the Claude API on schedule.

## Today's highlights

- **Grok Build**: The Cursor desktop app is officially renamed. The company is keeping the Cursor logo and says the IDE, cloud agents, and third-party models still work as before.

- **Claude Security**: The security plugin for Claude Code can now run as a GitHub Action. It reviews PRs, suggests fixes you can commit, and can block a merge.

- **Sonnet 4.5**: It has been retired from the Claude API on schedule. Requests to it now fail; Anthropic recommends moving to Sonnet 5.5.

## 1. Cursor is now Grok Build

The official Grok Build account, under SpaceX, posted a short announcement: today, Cursor becomes Grok Build. The company also said the product had been "rewritten from scratch," that it is "3-10x faster and uses less memory," and attached a launch video.

In the follow-up posts, it drew the boundaries more carefully. The two brands are being unified under the Grok Build name, but the Cursor logo stays. The Cursor desktop app is now Grok Build. In the terminal, the Grok Build TUI runs Cursor's agent harness. The company emphasized that the IDE, cloud agents, and third-party models all work as they did before. The place to read more is the official blog post.

That post, published on grok.com, fills in the background. In August, SpaceX completed its acquisition of Cursor and brought the SpaceXSI and Cursor teams together. The company is now lining the products up under the Grok family name: Grok is the general chat assistant, Grok Build is the coding app for developers and enterprise teams, and the lineup also includes Grok Bot, the Grok API, and Grok Origin, described as an agent-first code repository.

The rewrite described in the article is the Agents Window, the main interface for working with coding agents in Grok Build. The new version loads faster, uses less memory, and is 3x more responsive. Switching between long agent chats, which used to take up to a few seconds, now "feels instant," the company says. To get there, it moved heavy work into separate worker threads and wrote that the Agents Window is no longer built on top of the IDE's VS Code internals. It was redesigned to manage dozens or hundreds of agents in parallel. Grok Build on the web now runs on the same foundation as the new Agents Window, so cloud agents and Projects work in the browser as well. The company also said the rewrite itself was done with Grok Build Projects, and took weeks instead of the months originally planned. The new Agents Window is in open beta today and will be rolled out more broadly in the coming weeks.

The article also lists capabilities added in recent weeks, including Projects rebuilt for multiplayer work, Apps that deploy what you build as a hosted URL, an Agents SDK, and computer use on a local machine or in the cloud. Agents running over SSH can keep working after you close your laptop. On the TUI side, the company says it kept the original interface while switching the underlying engine to an improved version of Cursor's agent harness, and added third-party model support, breaking large tasks across many agents in parallel, dynamic memory, and direct messaging between subagents. These are product claims from the official post, not a guarantee that every install already shows every feature.

The rename met a lot of resistance on the developer timeline. Peter Steinberger called the move from Cursor to Grok Build puzzling, because the Grok brand, to him, reads as "low-guardrails, unhinged NSFW anime Annie," not a serious enterprise product. Gergely Orosz was blunter: SpaceX has officially thrown away the Cursor brand. He had always thought it was a matter of time, and still did not understand why they did it, given that Grok has a much more negative reputation among developers than Cursor. Santiago Valdarrama put the two associations side by side: Cursor is cool, ahead of the curve, and has positive vibes; Grok is outdated, biased, and not cool — "worst rebranding ever." Armin Ronacher, replying to Orosz, said Musk really loves to light established brands on fire.

One distinction is worth keeping. The acquisition happened in August and is not news that broke today. What landed today is the brand unification, the desktop rename, and the company's account of the Agents Window rewrite and the surrounding product work. The company also said third-party model choice remains.

**Why it matters**: This is more than a coat of paint. Cursor has been one of the most recognizable names in AI coding tools over the past two years, and today it is being folded into the Grok family. For people still using the editor, what you can confirm today is that the name has changed, the logo remains, and the company says the IDE, sessions, and third-party models still work. Figures such as "3-10x faster" should be read as the company's own claim. The brand backlash is concentrated enough that it may affect both enterprise buying and whether developers stay, and it is worth looking at on its own.

**Posts and sources**: [Grok Build: Cursor becomes Grok Build](https://x.com/build/status/2127470300136964424) · [Grok Build: the logo stays, third-party models still work](https://x.com/build/status/2127470306210312323) · [Official post: Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build) · [Peter Steinberger: the brand association is puzzling](https://x.com/steipete/status/2127518604203864384) · [Gergely Orosz: they threw away the Cursor brand](https://x.com/GergelyOrosz/status/2127483428991914294) · [Santiago Valdarrama: worst rebranding ever](https://x.com/svpino/status/2127545637495288069) · [Armin Ronacher: lighting established brands on fire](https://x.com/mitsuhiko/status/2127516850598686728)

[![Official Grok Build announcement: today, Cursor becomes Grok Build](/images/twitter-hots/2026-12-01/01-grok-build.jpg)](https://x.com/build/status/2127470300136964424)

---

## 2. Claude Security can now review PRs in GitHub Actions

The official Claude developer account announced that the Claude Security plugin for Claude Code can now run as a GitHub Action. It reviews pull requests for vulnerabilities, suggests fixes you can commit, and can block the merge. The company also said you can use it to triage scanner findings, reduce your attack surface, and watch scans live.

A follow-up post spelled out the scope and the limits. The plugin is in beta on paid plans, the Claude API, and cloud providers. Scans can use a lot of tokens, and the GitHub Action does not support subscription sign-in. The install command is `/plugin install claude-security@claude-plugins-official`. The documentation is on the official Claude Code docs site.

**Why it matters**: As AI-written code speeds up, the volume of pull requests rises with it, and security review that still depends on people watching every change can become the bottleneck. Turning an existing security plugin into something that runs in CI, and can actually block a merge, is a concrete product move. It is still in beta, the Action cannot use a subscription login, and scans may be expensive in tokens, so the cost and permission boundaries are worth checking before you turn it on.

**Posts and sources**: [ClaudeDevs: Claude Security can run as a GitHub Action](https://x.com/ClaudeDevs/status/2127487260300079139) · [ClaudeDevs: beta scope and limits](https://x.com/ClaudeDevs/status/2127487264725094540) · [Docs: Claude Security](https://code.claude.com/docs/en/claude-security)

[![Claude Security showing a security review and suggested fixes on a GitHub pull request](/images/twitter-hots/2026-12-01/02-claude-security.jpg)](https://x.com/ClaudeDevs/status/2127487260300079139)

---

## 3. Claude Projects reaches Team and Enterprise

Anthropic's official Claude account said Projects is now in beta on Team and Enterprise plans. You can give it a large job, such as answering an RFP or running a code migration, and it splits the work into threads and runs them in parallel. Admins decide whether it is on for their organization. The company also published a write-up on claude.com.

The Claude developer account put the same change in more operational terms: the Claude Code Projects public beta has been expanded to Team and Enterprise. To turn it on, an Owner has to enable Project coordinator under Organization settings, in the Projects section.

The official article fills in how the product shape has changed. Older projects were closer to a folder that grouped chats, files, and instructions, and you started each chat yourself. A new project has a main conversation, called the coordinator, where you describe the work and Claude helps break it into threads and drive them to completion. You can follow progress in that main chat or open a thread to direct the details. New threads start with the project's instructions; cloud threads also draw on its memory, and they can keep running after you close your laptop. Each new project can be opened from both the Chat and Code tabs, and is not shared with other members of the organization by default. Existing projects are now called classic projects and keep working as they do today. Upgrading is optional and can only be done by the person who created the project; some shared projects, and organizations with custom data retention, cannot be upgraded at launch.

The docs also say Projects is rolling out gradually on Pro, Max, and Ultra, and that you can join a waitlist if you do not see it yet. On Team and Enterprise, if it is missing, an Owner needs to turn it on.

**Why it matters**: This takes "one large job, many parallel cloud threads" from early users and higher-tier individual plans into team and company accounts. For organizations already using Claude Code, the question today is not another model score. It is whether an admin should turn on Project coordinator, and whether a classic project should be upgraded.

**Posts and sources**: [Claude: Projects is in beta on Team and Enterprise](https://x.com/claudeai/status/2127510153205608636) · [Claude: admins decide whether it is on](https://x.com/claudeai/status/2127510156435169708) · [ClaudeDevs: how to turn on Project coordinator](https://x.com/ClaudeDevs/status/2127508383783903626) · [Official article: Claude projects now in beta on Team and Enterprise plans](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise) · [Docs: coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)

[![Anthropic's article announcing that Claude projects is in beta on Team and Enterprise plans](/images/twitter-hots/2026-12-01/03-claude-projects.jpg)](https://x.com/claudeai/status/2127510153205608636)

---

## 4. Claude Sonnet 4.5 leaves the Claude API

Anthropic's platform docs, in a November 30 update, say Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929` and the alias `claude-sonnet-4-5`) has been retired from the Claude API. Requests to this model now fail, and the company recommends migrating to Claude Sonnet 5.5.

This is not a decision that was announced today. On September 30, Anthropic already marked the model as deprecated and scheduled it to retire from the Claude API on November 30. The model deprecations page confirms that the retirement date on Anthropic-operated platforms is November 30, 2026. On Claude Models on Google Cloud (Google managed) and Amazon Bedrock (bedrock-runtime), it remains available as a deprecated model. Other cloud platforms may follow a different timetable. On the Claude API, Messages requests to a retired model return a 404 `not_found_error`.

Sonnet 4.5 was released on September 29, 2025, about 427 days ago. On the timeline, some people called it one of the most representative coding models of 2025, and reminded others that if a pipeline still has the old model ID hard-coded, this is the day to change it and rerun your checks.

**Why it matters**: The retirement date has been in the docs for two months, but "requests start failing today" can take automation down immediately. Anyone who still has `claude-sonnet-4-5` hard-coded in a script, an agent, or a gateway should first confirm which platform they are calling, then follow the official migration guide to Sonnet 5.5.

**Posts and sources**: [TekonBurns: Sonnet 4.5 has been retired from the Claude API](https://x.com/TekonBurns/status/2127492750270726266) · [Docs: Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) · [Docs: Migrating from Claude Sonnet 4.5 or earlier](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide)

[![A documentation screenshot showing that Claude Sonnet 4.5 has been retired from the Claude API](/images/twitter-hots/2026-12-01/04-sonnet-45-retire.jpg)](https://x.com/TekonBurns/status/2127492750270726266)

---

## 5. OpenCode: HungerG is revealed as Step 5, Hy4 flash posts usage, and a mobile video

The official OpenCode account posted several product updates in a row. One said HungerG is in fact Step 5 from StepFun; it did 9T tokens across 31.4K users in its first week, and is now available in OpenCode Go. Another said Hy4 flash did 125T tokens across 164.8K users in its first two weeks. You can keep using it for free in OpenCode, or get $100 of usage for $10 with OpenCode Go. The official graphic also identifies Hy4 flash as a Tencent model, released on November 16.

HungerG had been circulating as a stealth model, and the November 29 digest still noted that its free window was open. Today the company put a name and a usage figure on it, and placed it in OpenCode Go. Those usage numbers come from the official posts and were not accompanied by a more detailed description of how they were counted.

The same day, the company posted a video titled "OPENCODE IPHONE ANDROID" and pointed to opencode.ai/mobile. According to the product page, OpenCode Mobile is a remote for OpenCode running on your computer, not a full coding agent that lives on the phone. You can open sessions on your phone, pick up where you left off, and call a session to talk to the agent out loud. To connect, you run `opencode pair --remote` on the computer and pair the phone with a one-time link or QR code. In the November 28 discussion, the team was still saying the iOS app had been stuck in App Store review for more than a month after being miscategorized. Today the official account put the iPhone and Android apps in front of people with a video, and pointed to the store links on the product page.

**Why it matters**: OpenCode spent the day talking about both model supply and a phone remote. HungerG is no longer just an unnamed free window: it has been identified as StepFun's Step 5 and added to Go, while Hy4 flash now has a two-week usage figure. The mobile app's job is also clear. It steers sessions that already run on your own computer, which is useful when you have left your desk and still want to check progress or add a follow-up, not when you want a complete development environment in your pocket.

**Posts and sources**: [OpenCode: HungerG is Step 5 from StepFun](https://x.com/opencode/status/2127435851017916564) · [OpenCode: Hy4 flash two-week usage](https://x.com/opencode/status/2127442432409399313) · [OpenCode: iPhone and Android](https://x.com/opencode/status/2127483593572139374) · [Product page: OpenCode Mobile](https://opencode.ai/mobile)

[![OpenCode's graphic for Hy4 flash usage in its first two weeks: 125T tokens across 164.8K users](/images/twitter-hots/2026-12-01/05-opencode-hy4.jpg)](https://x.com/opencode/status/2127442432409399313)

---

## 6. An Inkling-2-Mini adapter built for Pi is formally released

Hugging Face's Clément Delangue announced the release of Inkling-2-Mini-pi-adapted, along with a GGUF build, the training recipe, evaluation traces, and data. It takes Thinking Machines' Inkling-2-Mini and adapts it specifically for the Pi coding-agent environment.

The official numbers are as follows. On Terminal-Bench 2.1, the adapted model reaches the base model's score in 25 minutes instead of 60. With the same one-hour budget, pass@3 rises from 56.2% to 70.8%. On tasks both models solve, Terminal-Bench 2.1 uses 38% fewer output tokens and 22% fewer tool calls; on the hard subset of SWE-bench Pro, it uses 40% fewer output tokens and 33% fewer tool calls. The team trained it with reinforcement learning, rewarding successful solutions while encouraging more efficient tool use and fewer unnecessary tokens. An interesting finding, they wrote, is that with a much larger time and context budget, both versions solve about as many Terminal-Bench tasks, but the adapted model cuts the median time to a solution from 12 minutes to 8. The release also includes UltraTerminals, a new dataset of 2,597 reinforcement-learning environments.

This is not the first attempt in this direction. The November 28 digest already covered a preview of an Inkling adapter for Pi. The model card also notes that this release is for reasoning effort set to high; for effort none, you should look at the earlier preview. The evaluation was run under settings that include pi 1.7.0 and HF Sandboxes, so scores on the base model card are not directly comparable. The base model and the adapter should be compared only within this card.

Pratik Wadher ran his own comparison on a Mac mini. He used the same Inkling-2-Mini model, the same eight coding tasks, the same Pi setup, and 8-bit MLX, with the only difference being whether the Pi-tuned LoRA was applied. He reported that the median number of working apps rose from 3 of 8 to 5 of 8, that behavior tests passed rose from 28 of 67 to 42, and that time and tokens per working app also came down. That is one person's experiment, not a reproduction of the official leaderboard.

The same day, DHH showed a different kind of local use. With Inkling2 Mini and Omarchy's game-building skill, he built a game in about 20 minutes on an RTX Spark laptop, and said there were "no mistakes, all just working." He immediately added that it is not Fable, of course, but that it was mind-blowing to him that this was all running locally on a laptop. That demo uses the base model plus a local skill; it does not necessarily use today's adapter.

**Why it matters**: After an open model is reinforcement-learned for the harness it actually runs in, the official evaluation mainly shows that it finishes more work in the same time, and uses fewer tokens and tool calls when it succeeds — not that it suddenly solves many more tasks when the budget is unbounded. For people already using Pi, or who want to run Inkling locally, what you can download today is a full release, not only the preview from a few days ago.

**Posts and sources**: [Clément Delangue: releasing Inkling-2-Mini-pi-adapted](https://x.com/ClementDelangue/status/2127438618348146891) · [Model card: harness-hub/Inkling-2-Mini-pi-adapted](https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted) · [Pratik Wadher: a Mac mini comparison](https://x.com/pratikg/status/2127554538953756783) · [DHH: building a game locally with Inkling2 Mini](https://x.com/dhh/status/2127369044760359006)

[![Hugging Face's graphic for the Inkling-2-Mini-pi-adapted release](/images/twitter-hots/2026-12-01/06-inkling-pi.jpg)](https://x.com/ClementDelangue/status/2127438618348146891)
