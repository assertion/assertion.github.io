---
layout: post
title: "AI Twitter Hots · 2026-12-12"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, GPT-6.3 Astra, Codex, OpenAI, Warp, software factory, Devin, Devin Bots, Claude Code, Theo, Linear, Gemini 4 Neon, Rails, pi, Radius, CrommaCode, Simbox, Grok Build, AMD
lang: en
permalink: /2026/12/12/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-12
issue: 89
item_count: 10
headline: "GPT-6.3 Astra launches and lands in Codex, poteto shows software factory as code as a QR code, and Devin Bots can set up an outpost on your own machines"
highlights:
  - label: "GPT-6.3 Astra"
    text: "OpenAI released GPT-6.3 Astra, calling it their best coding model, and made it available in Codex and the API. Usage on Plus, Pro, and Business is 3x that of GPT-6.2 Astra, and Codex adds Persistent mode. Theo said it is the best model he has ever used and should have been named GPT-7."
  - label: "software factory as code"
    text: "poteto posted introducing software factories as code, with a QR code as the image. Warp's Zach Lloyd replied your factory is ready, and linked a poteto-factory example implemented stage by stage from that reference architecture."
  - label: "Devin Bots"
    text: "Cognition said Devin Bots live in the cloud, and can now control any machine you own: a laptop, a GPU, a Modal container, or even a Roomba. Just ask your Devin Bot to set up an outpost."
products: [GPT-6.3 Astra, Codex, OpenAI, Warp, Devin, Devin Bots, Claude Code, Linear, Gemini 4 Neon, pi, CrommaCode, Simbox, Grok Build]
stats:
  - value: "3x"
    caption: "Usage for GPT-6.3 Astra on Plus, Pro, and Business compared with GPT-6.2 Astra"
  - value: "69.6%"
    caption: "Gemini 4 Neon's accuracy on 46 real-world Rails tasks in Agents on Rails"
  - value: "10"
    caption: "Discussions in this issue"
stat:
  value: "3x"
  caption: "Usage for GPT-6.3 Astra on Plus, Pro, and Business compared with GPT-6.2 Astra"
---

On Saturday's timeline, the discussion centered on OpenAI's release of GPT-6.3 Astra. OpenAI called it their best coding model, launched it in Codex and the API, raised usage on Plus, Pro, and Business to 3x that of GPT-6.2 Astra, and added Persistent mode in Codex so a single request can run for longer. Theo said it is the best model he has ever used and should have been named GPT-7. Devin, GitHub Copilot, and Linear Code also announced that the model is available.

On the product side, poteto posted introducing software factories as code with a QR code, and Warp then published an example built from that image. Cognition let Devin Bots set up an outpost on machines you own. Lydia Hallie explained an update to the Claude Code sandbox docs: the sandbox is a safety net, not a security boundary, and the sandbox itself has not changed.

On opinions and evaluations, Theo said he dislikes that every program devs use is being turned into an IDE, quoting Linear's new Linear announced at Orbit. Rails' Agents on Rails put Gemini 4 Neon in first place. A one-time Radius ad appeared in pi, and mitsuhiko explained that Radius is where Earendil intends to make money, while remaining entirely optional. chunxiangai showed an architecture visualization CrommaCode is developing. DHH quoted Simbox and said Apple's lock-in is being picked at a ferocious rate. A Grok Build case said AMD cut GPU diagnostic tool development from about a month to about a week.

## Today's picks

## 1. GPT-6.3 Astra: launched, available in Codex, with Persistent mode

OpenAI introduced GPT-6.3 Astra: it can build things end to end that no model could before, including this launch video. OpenAI said it sets the frontier across coding, visual design, and professional work, and is a better collaborator along the way. It started rolling out that day, with 3x more usage for Plus, Pro, and Business versus GPT-6.2 Astra on the same plan.

Details from the thread: for the first time, GPT-6.3 Astra can perceive motion and sound directly, and can connect a shift in someone's tone or a sound off-camera to what is happening on screen. By processing video frames together, it uses fewer tokens. It is also substantially better at creating and editing videos and animations. OpenAI called it their best coding model ever, and said it further extends Astra's lead on cost efficiency: on Terminal-Bench 4.1, GPT-6.3 Astra scores higher than Gemini 4 Neon, Opus 5.5, and Fable 5.2, at one-third of Opus's estimated cost per task. Frontend capability improved as well, with better layouts, spacing, and typography. Persistent mode lets the model spend more time, even over a day, on one request, to explore more ambitious approaches and improve its work through repeated experimentation. It started rolling out that day in ChatGPT Work and Codex to Plus, Pro, Business, Enterprise, and Edu users. In the API, gpt-6.3-astra is their fastest frontier model to date, with the same standard pricing as GPT-6.2 Astra.

Tibo Sottiaux said this is the first model where it all clicks: smart, efficient, and usable, with native video and audio understanding. He also said updating the desktop app or CLI gives access, and that in Persistent mode the model will go further and potentially work for days on the hardest tasks. Sam Altman wrote: "Please forgive us for the last model. We are so back."

Theo said GPT-6.3 Astra is by far the best model he has ever used, and that the only thing they did wrong was the name; they should have called it GPT-7. He said OpenAI leaped from 3rd place back to 1st, and that it is now his default model for almost everything. Later he took a set of real-world issues and features he wanted to build and had four relevant models try them, saying 6.3 Astra cleared on all metrics while taking about 50% as much time to get the work done. jxnl said Persistent mode is his favorite part: he can give Codex an hour between meetings, or eight hours overnight. It is not Auto, and not another reasoning level above Max, but a different, more time-aware way to control test-time compute.

On availability, Cognition said GPT-6.3 Astra is now available in Devin: on FrontierCode 2.0 it scores 44.1%, level with GPT-6.2 Astra at about three-quarters of the cost. GitHub said it is now generally available in GitHub Copilot. Linear said it is now live in Linear Code.

**Why it matters**: This was the most discussed model release of the day, and it landed directly in Codex. What kept coming up was not only the scores, but the 3x usage, Persistent mode, and its arrival in Devin, Copilot, and Linear Code.

**Posts and sources**: [OpenAI: introducing GPT-6.3 Astra](https://x.com/OpenAI/status/2131466959531442389)
[OpenAI Devs: a new flagship for coding, professional work, and design](https://x.com/OpenAIDevs/status/2131467777986945381)
[OpenAI: best coding model, and Terminal-Bench 4.1](https://x.com/OpenAI/status/2131478545449046096)
[OpenAI: Persistent mode](https://x.com/OpenAI/status/2131479151567843480)
[OpenAI: rolling out in ChatGPT Work and Codex](https://x.com/OpenAI/status/2131479599213351401)
[Sam Altman: GPT-6.3 Astra is here](https://x.com/sama/status/2131470192236515461)
[Tibo Sottiaux: 3x usage and Persistent mode](https://x.com/thsottiaux/status/2131473806346813510)
[Theo: the best model he has ever used](https://x.com/theo/status/2131468497335316838)
[Theo: four models on real issues](https://x.com/theo/status/2131549224936591781)
[jxnl: Persistent mode](https://x.com/jxnlco/status/2131467472536781021)
[Cognition: GPT-6.3 Astra in Devin](https://x.com/cognition/status/2131492670165950751)
[GitHub: GPT-6.3 Astra generally available in Copilot](https://x.com/github/status/2131552150849536035)
[Linear: GPT-6.3 Astra live in Linear Code](https://x.com/linear/status/2131495109216842142)

[![GPT-6.3 Astra launch image: an orange race car on a wet night track, with the text Introducing GPT-6.3 Astra](/images/twitter-hots/2026-12-12/01-gpt-6-3-astra.jpg)](https://x.com/OpenAI/status/2131466959531442389)

---

## 2. Software factory as code: poteto's QR code, and Warp's example

poteto posted: introducing software factories as code. The post has no further explanation, and the image is a QR code. He then replied here's a better one, with another QR code.

Warp's Zach Lloyd quoted the post and replied: your factory is ready. The link points to examples/poteto-factory in warpdotdev/warp-factory-examples. The example README says it is an end-to-end enterprise software factory, implemented stage for stage from the reference architecture in poteto's post: a strategic request moves through intake, twelve stages of specification rigor, and a governance sync, and the run delivers a reviewable proposal and exactly one poteto.txt. One step encodes the proposed factory.yaml into factory.qr.png and proves the decode is byte-identical. No role merges or adopts the proposal on its own; a person decides whether to adopt it.

Zach Lloyd also described Factory Blueprints, which they are working on: a lightweight YAML schema with Stages, Transitions, and Gates. Stages say what work an agent does at each station, transitions are plain-language rules for when to move on, and gates say when to wait for approval from a human teammate. He said that because the rules are semantic rather than mechanistic, the workflow stays clear and inspectable while still letting the agent use its judgment.

This follows the previous day's discussion of Warp's Open Factory Spec, but poteto's QR code and Warp's example are new posts from this day.

**Why it matters**: Software factories are being written down as definitions that can live in a repository. poteto presented that as a QR code, and Warp turned it into a runnable example, while continuing to discuss how to leave room for agent judgment in the workflow.

**Posts and sources**: [poteto: introducing software factories as code](https://x.com/poteto/status/2131281895103385616)
[poteto: here's a better one](https://x.com/poteto/status/2131283341597106297)
[Zach Lloyd: your factory is ready](https://x.com/zachlloydtweets/status/2131469204981166206)
[Zach Lloyd: Factory Blueprints](https://x.com/zachlloydtweets/status/2131433906608197986)
[poteto-factory example](https://github.com/warpdotdev/warp-factory-examples/tree/main/examples/poteto-factory)

[![The QR code image from poteto's post introducing software factories as code](/images/twitter-hots/2026-12-12/02-software-factories-qr.jpg)](https://x.com/poteto/status/2131281895103385616)

---

## 3. Devin Bots: set up an outpost on machines you own

Cognition posted: Devin Bots live in the cloud. Now, they can control any machine you own. Your laptop, a GPU, a Modal container, or even your Roomba. Just ask your Devin Bot to set up an outpost.

The thread links the docs. Devin's documentation describes Outposts as self-hosted infrastructure: Devin's agent loop (inference and planning) continues to run in Devin's cloud, while command execution, file edits, and repository access happen on machines you operate. An outpost is a named queue of Devin sessions to be served on your own machines. A machine becomes a worker by installing the Devin CLI and starting the worker. Workers only need outbound HTTPS; no inbound ports, public IPs, or VPN tunnels are required.

jeffwang quoted a related discussion and said they use Devin Bots for long-running work, one Bot per area. dabit3 said always-on agents can give every robot, car, and satellite an engineer of its own, and that Devin Bots are an early version of that engineer.

**Why it matters**: The place where a cloud agent executes is moving onto machines the user owns. The discussion ties that to laptops, GPUs, and containers, while the docs say inference stays in the cloud and what runs locally is command and file work.

**Posts and sources**: [Cognition: Devin Bots can control machines you own](https://x.com/cognition/status/2131434978521055640)
[Cognition: outposts docs](https://x.com/cognition/status/2131434981197312152)
[Devin Outposts documentation](https://docs.devin.ai/cloud/outposts/overview)
[jeffwang: one Devin Bot per area](https://x.com/jeffwang/status/2131215151299006546)
[dabit3: always-on agents and Devin Bots](https://x.com/dabit3/status/2131515184418332730)

[![Devin Bots demo frame: a machine list with Roomba, Modal container, Robot arm, MacBook, and GPU box, beside a stuffed animal sitting on a robot vacuum](/images/twitter-hots/2026-12-12/03-devin-bots-outposts.jpg)](https://x.com/cognition/status/2131434978521055640)

---

## 4. Claude Code: the sandbox is a safety net, not a security boundary

Lydia Hallie posted: they updated the Claude Code sandbox docs to make it more clear that it is a safety net, not a security boundary. It limits where shell commands can write and connect, but it doesn't cover things like hooks, MCP servers, or file tools. The sandbox itself hasn't changed. If you need stronger isolation, run it in a container or VM.

The image puts Claude Code's shell commands inside /sandbox: writes to the project and connections to an allowed site pass; writes to the home folder and connections to a denied site are blocked. Below, examples that are not sandboxed are listed separately: Read, Edit, Write, MCP servers, Hooks, commands allowed to skip the sandbox, web fetch and search, and computer use. The bottom of the image says The sandbox isn't a security boundary.

**Why it matters**: People can read the sandbox as an isolation guarantee. This is a clarification of the docs, not a change in behavior: it covers where shell commands write and connect, and does not cover hooks, MCP, or file tools.

**Posts and sources**: [Lydia Hallie: Claude Code sandbox docs update](https://x.com/lydiahallie/status/2131464844360716666)

[![Claude Code sandbox diagram: shell commands pass through the sandbox to files and the network, while Read, Edit, Write, MCP servers, and Hooks are marked as not sandboxed, with the caption The sandbox isn't a security boundary](/images/twitter-hots/2026-12-12/04-claude-code-sandbox.jpg)](https://x.com/lydiahallie/status/2131464844360716666)

---

## 5. Theo: every program devs use is being turned into an IDE

Theo posted: I dislike that every program devs use is being turned into an IDE. He quoted Linear's new Linear, unveiled at Orbit on December 9.

That Linear post said the place where a team builds is now Linear: go from customer feedback to working code, then review it against the problem it is meant to solve. Workbench is described as a cloud IDE for all your agents, alongside Linear Code, Review Agent, Signals, Autopilot, and Documents. Theo did not explain why he dislikes it, and only gave that one judgment.

**Why it matters**: Linear puts issues, code, and agents in one place, and calls part of it a cloud IDE. Theo's reaction is that the programs developers use every day are being turned into IDEs, and he does not like that direction.

**Posts and sources**: [Theo: dislike of every program becoming an IDE](https://x.com/theo/status/2131348658809721131)
[Linear: the new Linear announced at Orbit](https://x.com/linear/status/2130790323647631450)

[![Card based on Theo's post: I dislike that every program devs use is being turned into an IDE](/images/twitter-hots/2026-12-12/05-theo-ide.jpg)](https://x.com/theo/status/2131348658809721131)

---

## 6. Gemini 4 Neon: first place on Agents on Rails

Rails posted: Gemini 4 Neon from Google has hit the Agents on Rails benchmark, landing in current first place, with 69.6% accuracy, $4.41 per run, and approximately 21 minutes per task. The note says Gemini 4 Neon ran in Google's own Antigravity agent, and Claude Fable 5.2 in Claude Code. Most models on the dashboard use their minimal agent, miniswen; going forward, they will also test models in the agents their makers ship.

The image is titled Agents on Rails, says testing was completed in December 2026, and says Gemini 4 Neon has the highest accuracy they have measured across 46 real-world Rails coding tasks. On the comparison chart, GPT-6.2 Astra is 65.8%, Claude Opus 5.5 is 65.3%, and Claude Fable 5.2 is 64.5%.

DHH quoted the post: half the running cost of Opus, better performance. He said this Rails eval is spot on for what it feels like to run Neon.

**Why it matters**: This leaderboard compares coding agents on real Rails tasks, and notes which agent each model ran in. DHH matched it to his own experience running Neon. The board compares Gemini 4 Neon with GPT-6.2 Astra and others, not with GPT-6.3 Astra released that day.

**Posts and sources**: [Rails: Gemini 4 Neon first on Agents on Rails](https://x.com/rails/status/2131370352806609022)
[DHH: half the running cost of Opus, better performance](https://x.com/dhh/status/2131413884795760648)

[![Agents on Rails comparison chart: Gemini 4 Neon first at 69.6%, followed by GPT-6.2 Astra, Claude Opus 5.5, and Claude Fable 5.2](/images/twitter-hots/2026-12-12/06-agents-on-rails.jpg)](https://x.com/rails/status/2131370352806609022)

---

## 7. pi: after a Radius ad, the team explains why Radius exists

mitsuhiko posted: he knows people might not like the one-time Radius ad in pi. They found it cute and funny, but they won't overdo it. badlogic then posted an apology for everyone upset about his one-time "ad" screen for Radius on pi, with a link to the apology letter.

mitsuhiko then explained why Radius exists: it is the one place that Earendil is going to make money. Not necessarily with what it has today, but with value-added services that should make sense for the products they build. It is entirely optional and will continue to be.

**Why it matters**: A one-time ad for a related product inside an open-source coding agent makes users wonder whether the experience is starting to change. The team's response was to acknowledge the screen, and to say Radius is how they plan to make money, while keeping it optional.

**Posts and sources**: [mitsuhiko: the one-time Radius ad in pi](https://x.com/mitsuhiko/status/2131325707158786452)
[mitsuhiko: why Radius exists](https://x.com/mitsuhiko/status/2131334654477165037)
[badlogic: apology for the Radius ad screen](https://x.com/badlogicgames/status/2131481944005443700)

[![Card based on posts by mitsuhiko and badlogic: Radius is where Earendil is going to make money and is entirely optional; the one-time Radius ad in pi will not be overdone](/images/twitter-hots/2026-12-12/07-pi-radius.jpg)](https://x.com/mitsuhiko/status/2131334654477165037)

---

## 8. CrommaCode: drawing a repository as a city

chunxiangai posted: CrommaCode is developing an engineering architecture visualization feature. Whether a repository is "good" or "bad" can almost be seen from an architectural point of view, since architecture is a kind of building. He listed four images: Zed, Telegram-iOS, T3 Code, and Orca, and said the difference is obvious, and that older codebases not written as vibe coding really are different.

The first image is labeled ZED · ARCHITECTURAL PLAN. It draws directories as districts, buildings, viaducts, and conduits, colored by file type. A commits timeline runs along the bottom, and the view can be exported.

**Why it matters**: Instead of reading code as text, it draws repository structure as a city plan. The author sets Zed and Telegram-iOS beside the newer T3 Code and Orca, suggesting that whether an architecture is clear can be seen directly in this kind of drawing. This is a feature still in development.

**Posts and sources**: [chunxiangai: CrommaCode architecture visualization](https://x.com/chunxiangai/status/2131364310412935595)

[![CrommaCode architectural plan of Zed: directories drawn as districts and buildings, colored by file type, with a commits timeline below](/images/twitter-hots/2026-12-12/08-crommacode-architecture.jpg)](https://x.com/chunxiangai/status/2131364310412935595)

---

## 9. Simbox: Apple simulators on Linux, and DHH on lock-in

DHH quoted a post by anshpay and wrote: Apple's lock-in is being picked at a ferocious rate.

anshpay's original post said he had just open sourced Apple's entire ecosystem running at near-native speed on Linux and Windows, with WSL support. Simbox provides unmodified ARM64 iOS, iPadOS, watchOS, and tvOS 27.2 simulators with no macOS VM, plus an iPhone Duo with a live 3D hinge, and full macOS 26 and 27 KVM. The Mac-free SwiftUI development loop he described is 1.16s incremental rebuilds, 8.3s ARM64 XCTest, and all 9 Xcode 27.2 SDKs in 3.1 GiB.

The GitHub repository anshpay/simbox was created on December 8, 2026. anshpay's open-source post was published on December 10, and DHH's quote falls within the past 24 hours of this timeline.

**Why it matters**: iOS and macOS development has long depended on a Mac. Simbox puts the simulators and a SwiftUI development loop on Linux and Windows, and DHH read that as Apple's lock-in being picked apart. The repository was created a few days before this discussion.

**Posts and sources**: [DHH: Apple's lock-in is being picked at a ferocious rate](https://x.com/dhh/status/2131204094530330902)
[anshpay: open sourcing Simbox](https://x.com/anshpay/status/2131126582819582349)
[anshpay/simbox](https://github.com/anshpay/simbox)

[![An iPhone Duo simulator running in Simbox on Linux: Arch Linux details on the left, the iOS 27.2 home screen in the middle, and hinge controls on the right](/images/twitter-hots/2026-12-12/09-simbox.jpg)](https://x.com/anshpay/status/2131126582819582349)

---

## 10. Grok Build: AMD's GPU diagnostic tool timeline

Elon Musk quoted a post and wrote only Grok Build. The quoted post said AMD slashed GPU diagnostic tool development from a month to about a week with Grok Build. It writes most of the code in just 2–3 days, reads logs and builds dashboards to monitor GPU performance, helps engineers find problems faster and reduce wasted GPU time, and frees engineers to focus on fixes.

The post quotes AMD staff. Product marketing manager Sriranjani said they used agents in Grok Build to automate these steps, and that the agents could run other diagnostics. Principal member of technical staff Andy said one person can do so much more now.

**Why it matters**: This is a case of a coding agent used inside a company, and the claim is a development cycle moving from about a month to about a week, not a model leaderboard. The numbers come from the quoted case post, not an independent retest.

**Posts and sources**: [Elon Musk: Grok Build](https://x.com/elonmusk/status/2131416110457389448)
[cb_doge: AMD shortens GPU diagnostic tool development with Grok Build](https://x.com/cb_doge/status/2131414795681509856)

[![The Grok Build and AMD logos side by side](/images/twitter-hots/2026-12-12/10-grok-build-amd.jpg)](https://x.com/cb_doge/status/2131414795681509856)
