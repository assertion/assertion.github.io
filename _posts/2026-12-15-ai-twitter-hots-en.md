---
layout: post
title: "AI Twitter Hots · 2026-12-15"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, OpenAI, Skydive, ChatGPT, DeepSeek, DeepSeek-V4.1-Flash-1214, Devin, Devin Outcomes, Cognition, SDLC, Grok Build, ericzakariasson, Tobi Lutke, Theo, T3 Code, reading code, Kent Beck, xQc, Codex, GPT-6.3 Astra, Tibo Sottiaux, thdxr, open-weight models
lang: en
permalink: /2026/12/15/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-15
issue: 92
item_count: 10
headline: "OpenAI launches Skydive, which operates your computer by voice or text; DeepSeek releases V4.1-Flash-1214 with open weights; Cognition introduces Devin Outcomes"
highlights:
  - label: "Skydive"
    text: "OpenAI introduced Skydive in ChatGPT: tell it what you want, by speaking or typing, and watch it operate your computer at high speed. It launched first in the ChatGPT desktop app for macOS, for Pro users outside some regions and Business Premium users everywhere. danshipper and Mark Gurman both said it is very fast and a big change."
  - label: "DeepSeek"
    text: "DeepSeek released DeepSeek-V4.1-Flash-1214, citing stronger agentic capabilities and parallel tool calls, and released the weights on Hugging Face and ModelScope. Theo asked how the model actually feels to use for code work; Qoder announced Day-0 support."
  - label: "Devin Outcomes"
    text: "Cognition introduced Devin Outcomes: measurable goals that Devin Bots can own autonomously. Cognition said they gave Devin the goal of continuously cutting cloud costs, and the same day it found USD 7.8M a year they did not need. walden_yan called this the age of outcome engineering."
products: [Skydive, ChatGPT, Codex, DeepSeek-V4.1-Flash-1214, Devin, T3 Code, Claude Code, Qoder, Grok Build]
stats:
  - value: "128"
    caption: "Number of parallel subagents Tibo Sottiaux suggested xQc let Codex use"
  - value: "100K"
    caption: "GitHub stars reached by T3 Code"
  - value: "10"
    caption: "Discussions covered in this issue"
stat:
  value: "128"
  caption: "Number of parallel subagents Tibo Sottiaux suggested xQc let Codex use"
---

On Tuesday's timeline, the biggest topic was Skydive, launched by OpenAI. OpenAI says you tell Skydive what you want, by speaking or typing, and it operates your computer at high speed. danshipper said he may not ever use a computer the same way again; Mark Gurman called it the biggest new feature in the AI space since the original ChatGPT. The same day, ChatGPT merged Chat and Work into one experience, and Tibo Sottiaux said this also means GPT-6.3 Astra is coming to chat.

On the model side, DeepSeek released DeepSeek-V4.1-Flash-1214, emphasizing shorter task completion times through parallel tool calls, and released the weights. Theo asked how the model actually feels to use for code work. Cognition introduced Devin Outcomes, which let Devin Bots own measurable goals autonomously; later Cognition said that ChatGPT Business teams' quota now works in Devin.

On engineering practice, Grok Build published a guide to redesigning the SDLC around superintelligence, and ericzakariasson quoted it with a prompt you can use directly. Theo tried the "insufficiently ambitious prompting" prompt recommended by Tobi Lutke and said it seemed to work. Theo also said 2026 will be remembered as the year we stopped reading code, and replies argued that people no longer read code line by line but still need to check changes. xQc's streams kept being discussed: he did a dodge roll on webcam and told Codex to put it in his game, and Tibo sent him a way to allow 128 subagents. T3 Code reached 100K stars on GitHub; thdxr shared his team's token usage for last week and said open-weight models are a legitimate part of their workflow.

## Today's picks

## 1. OpenAI Skydive: operating your computer by voice or text

OpenAI posted: You speak. Skydive does. The post introduces Skydive in ChatGPT as a whole new way of using your computer: tell it what you want, by speaking or typing, and watch it happen at lightning speed. It launched first in the ChatGPT desktop app for macOS, for Pro users outside the EEA, UK, and Switzerland, and Business Premium users everywhere.

In the same thread, OpenAI said Skydive is the fastest way for AI to operate your computer, made possible by recent advancements in computer use speed, accuracy, and alignment from the GPT-6 model family; users stay in control and can see what it is doing, guide it, or stop it at any time. To use it, update the ChatGPT desktop app and click the new icon in the bottom-left corner, to the right of your profile; Skydive can start working while you are still talking, and you can switch between text and voice any time. OpenAI also said it is working to bring it to Pro users in those regions, and to Windows, soon.

Tibo Sottiaux added: Available on all Pro & Business 100 plans. Will give some access to plus plans over holidays. It's quite compute intensive! He said it starts on macOS, with Windows to follow. gdb said skydive is fast, realtime computer use, and feels like a human-first way of working with technology. Sam Altman said: Skydive is very fast and when it works well you feel like a superhero.

danshipper posted that OpenAI had just launched Skydive and he may not ever use a computer the same way again. He said the Every team had early access for a couple of weeks: it is insanely fast, and as you talk it starts using your computer across complex tasks such as browsing, spreadsheets, emails, and even video games, faster than you can; it is all voice activated; and it is really good at understanding context, so you can say "help me set this up" or "circle that" and it figures out what you mean from what is on your screen. He also noted that it is expensive to run: even when it is just listening it counts against usage limits, and according to OpenAI an hour a day, five days a week, will eat up an entire Pro 100 allowance.

Mark Gurman posted that he is playing with Skydive and called it the biggest new feature in the AI space since the original ChatGPT, a complete and utter game-changer. ___frye quoted the launch post: in a more honor-based society, every engineer on apple's siri team would commit seppuku this evening.

**Why it matters**: Skydive turns computer use into a real-time, voice-first interaction, and the discussion centered on speed and the form of interaction. danshipper's account describes both where it is fast and what it costs in usage, which gives people who want to try it something concrete to go on.

**Posts and sources**: [OpenAI: introducing Skydive in ChatGPT](https://x.com/OpenAI/status/2132557293476823050)
[OpenAI: Skydive is the fastest way for AI to operate your computer](https://x.com/OpenAI/status/2132557295125139942)
[OpenAI: how to start using Skydive](https://x.com/OpenAI/status/2132557296790298748)
[Tibo Sottiaux: available plans and usage](https://x.com/thsottiaux/status/2132558049995010532)
[gdb: fast, realtime computer use](https://x.com/gdb/status/2132558714838389209)
[Sam Altman: when it works well you feel like a superhero](https://x.com/sama/status/2132570430586376613)
[danshipper: Every's early access experience](https://x.com/danshipper/status/2132552072709206345)
[Mark Gurman: the biggest new feature since the original ChatGPT](https://x.com/markgurman/status/2132584745385251142)
[___frye: on Apple's Siri team](https://x.com/___frye/status/2132566478939636186)

[![The new icon in the bottom-left corner of the ChatGPT desktop app, with an Open Skydive button](/images/twitter-hots/2026-12-15/01-openai-skydive.jpg)](https://x.com/OpenAI/status/2132557296790298748)

---

## 2. DeepSeek-V4.1-Flash-1214: parallel tool calls, computer use, and open weights

DeepSeek posted: DeepSeek-V4.1-Flash-1214 is here! More autonomy. Less effort. It is live across web, app, and API, with stronger agentic capabilities and faster task completion, and API calls remain unchanged. DeepSeek said the release dramatically reduces end-to-end task time through parallel tool calls at comparable output lengths; on benchmarks it now rivals open-source models several times its size in overall performance, though a gap remains with leading proprietary models.

Follow-up posts covered several areas. On computer use, DeepSeek said 1214 brings major improvements to long-horizon computer use, and that with the right agent framework, permissions, and clear instructions it can read your screen, operate your computer in the background, and complete complex tasks. On vibe coding, it said that with minimal prompting and just a few references, the model can now recreate complex, dynamic scenes from videos in 3D.

Under the heading Building towards recursive self-improvement, DeepSeek said 1214 strengthens key capabilities needed for its own training, including kernel development and framework design, and that it built two internal benchmarks for this: Internal-RSI-Infra-Bench, and Internal-Ascend-Kernel-Bench, which specifically evaluates writing complex kernels for Ascend 950DT accelerators. The final post said Open source, as always, and that the model is available on Hugging Face and ModelScope.

Theo quoted the launch post: How does this actually feel to use for code work? DeepSeek's tianyi noted that to try the new 1214 model, you should upgrade DeepSeek Harness to 0.3.0-rc2 or higher. Qoder posted that DeepSeek-V4.1-Flash-1214 is now live in Qoder, with Day-0 support. zebassembly quoted the launch post jokingly: Does deekseek know that incrementing the minor version number is allowed.

**Why it matters**: This time DeepSeek focused on task completion time for agent work and parallel tool calls, while releasing the weights. Theo's question reflects what some developers care about: beyond benchmarks, how it feels in actual code work. The version name staying at V4.1-Flash with only a date appended also became a small topic in the discussion.

**Posts and sources**: [DeepSeek: releasing DeepSeek-V4.1-Flash-1214](https://x.com/deepseek_ai/status/2132452693746864478)
[DeepSeek: computer use agent](https://x.com/deepseek_ai/status/2132452697710457175)
[DeepSeek: vibe coding](https://x.com/deepseek_ai/status/2132452701372125495)
[DeepSeek: Building towards recursive self-improvement](https://x.com/deepseek_ai/status/2132452704144458070)
[DeepSeek: open weights](https://x.com/deepseek_ai/status/2132452707676094917)
[Theo: how does it feel for code work](https://x.com/theo/status/2132569174153277524)
[tianyi: upgrade DeepSeek Harness](https://x.com/tianyi/status/2132456729032134807)
[Qoder: Day-0 support](https://x.com/qoder_ai_ide/status/2132469198400147802)
[zebassembly: a joke about version numbers](https://x.com/zebassembly/status/2132463392996896776)

[![DeepSeek-V4.1-Flash-1214 benchmark table: 61.1 on Terminal Bench 4.1 versus 38.9 for the 1017 version, alongside MiniMax M4, K3.1 Pro, GPT 6.2 Sol, and Claude Opus 5.5](/images/twitter-hots/2026-12-15/02-deepseek-v4-1-flash-1214.jpg)](https://x.com/deepseek_ai/status/2132452693746864478)

---

## 3. Devin Outcomes: letting Devin Bots own measurable goals autonomously

Cognition posted: We gave Devin a goal: "continuously cut our cloud costs." The same day, it found $7.8M a year we did not need. That day they introduced Devin Outcomes, measurable goals that Devin Bots can own autonomously.

Cognition went on to say that Devin Outcomes are already making an impact in their engineering org: "Keep the CI time below 5 mins." went from 13 minutes to 4; "Make Devin Review cheaper." made each review 5x cheaper; "Cut Devin's compute per task." cut it by 28%, with more PRs merged. Another post said Outcomes are available to Max and Teams accounts.

Cognition's walden_yan posted The Age of Outcome Engineering, comparing Outcomes to KPIs in human organizations: Devin Bots are budget-aware and plan toward the metrics they own. He said the key for those who want to automate large amounts of work in the future is to compile their qualitative goals into a system of quantifiable metrics. dabit3 quoted the launch post and said Outcomes are the next level of abstraction beyond agent orchestration, listing Autocomplete → AI IDEs → Local agents → Cloud agents → Outcomes → Autonomous organizations; he said they are seeing on average about a 5x increase in engineering output so far, based on merged PRs. hwchase17 quoted the launch post: Goal engineering.

Later Cognition posted that over 2.5M businesses pay for ChatGPT, and that starting today, if your team is on ChatGPT Business, your quota now works in Devin. Cognition said teams on Devin report up to 75% savings by connecting their ChatGPT plan.

**Why it matters**: Devin Outcomes change the unit handed to an agent from a single task to an ongoing, measurable goal. The examples Cognition gave are engineering metrics such as CI time and review cost, which grounds the idea of giving an agent a goal in concrete terms. ChatGPT Business quota working in Devin is about how teams use an existing subscription across tools.

**Posts and sources**: [Cognition: introducing Devin Outcomes](https://x.com/cognition/status/2132539722706956389)
[Cognition: Outcomes' impact in the engineering org](https://x.com/cognition/status/2132539725487743468)
[Cognition: which accounts can use Outcomes](https://x.com/cognition/status/2132539727677165928)
[walden_yan: The Age of Outcome Engineering](https://x.com/walden_yan/status/2132544255285723591)
[dabit3: Outcomes as the next level of abstraction](https://x.com/dabit3/status/2132560321172627907)
[hwchase17: Goal engineering](https://x.com/hwchase17/status/2132541778129789332)
[Cognition: ChatGPT Business quota works in Devin](https://x.com/cognition/status/2132605655840399558)

[![Devin Outcomes dashboard: compute per task, CI pass rate on main, median CI build time, and review cost per PR, each with a target and remaining budget](/images/twitter-hots/2026-12-15/03-devin-outcomes.jpg)](https://x.com/cognition/status/2132539725487743468)

---

## 4. Redesigning the SDLC for coding agents: Grok Build's guide and a ready-to-use prompt

Grok Build's account @build posted: Agents already write the majority of code for top teams, yet most engineers still review changes one by one. The post introduces a guide on how to redesign the SDLC to scale with superintelligence, including the codebase patterns, verification paths, and mechanical checks needed to trust agents.

ericzakariasson quoted the post with try this prompt and shared a long prompt. It begins: You are helping reinvent this repository's software development lifecycle (SDLC) so coding agents can reliably ship high-quality software at scale without requiring a human to babysit every attempt. It compares the repository to a commercial kitchen where engineering judgment is embedded in the environment itself: the codebase is the memory future agents inherit, verification tools are their hands and eyes, and mechanical constraints beat repeated review comments.

The prompt lays out an inverted pyramid of constraints, asking that recurring guidance be pushed as high up as possible:
- codebase architecture and APIs;
- static analysis, types, linters, and CI gates;
- agent rules and skills (AGENTS.md, .cursor/rules, CLAUDE.md, etc.), only for genuine judgment calls;
- human review comments, where recurring corrections should never be left.

Phase 1 is a grounded repository audit: finding anti-patterns that agents copy and spread, giving agents a verification path to run the software and observe results, identifying targets for formal verification or property testing, auditing agent rules and proposing ablation tests, and proposing one small, high-trust feedback loop. Phase 2 is a set of execution rules, such as specifying the evidence before changing code, never adding prose when a mechanical check works, and shipping in small, reviewable slices.

**Why it matters**: When agents write most of the code, reviewing changes one by one becomes a bottleneck. The guide and prompt put the fix in the codebase itself: constrain agents with architecture, types, lint, and CI rather than relying on prose rules and human comments. The prompt can be copied and tried in your own repository.

**Posts and sources**: [Grok Build: a guide to redesigning the SDLC](https://x.com/build/status/2132587857533690062)
[ericzakariasson: try this prompt](https://x.com/ericzakariasson/status/2132605256504955043)
[Guide: Reinvent the SDLC around superintelligence](https://grok.com/news/reinvent-the-sdlc-around-superintelligence)

[![Card based on posts by Grok Build and ericzakariasson: agents already write the majority of code for top teams, yet most engineers still review changes one by one; with the opening of the SDLC prompt](/images/twitter-hots/2026-12-15/04-sdlc-for-coding-agents.jpg)](https://x.com/build/status/2132587857533690062)

---

## 5. Tobi Lutke's "insufficiently ambitious" prompt: Theo tried it and said it seemed to work

Theo quoted a video from davidsenra and posted: Well fuck I think this worked. The video describes a new prompt that Tobi Lutke is getting a lot of value from:

"Hey my really cracked engineering friend had a look at what we're doing here and told me there was like a 10x improvement in runtime speed and I just can't find it. Can you help?"

The video says that after a while the model comes back saying it cannot find it, and then "I ended up just six times faster," in a codebase you did not even think had room to optimize. Tobi ties this to insufficiently ambitious prompting: if you ask people or models to do a particular thing, you will likely get that thing; but if you tell them to solve a problem and let them do it, you might get something you could never have imagined.

Theo's attached screenshot shows a T3 Code thread named Find 10x Runtime Speed Improvement. It lists several PRs with assessments of benefit and risk; for example, the large folders fix is rated high benefit and low risk and recommended to ship first. The screenshot also says Fable found no correctness blockers in the first nine PRs.

Tobi quoted a reply and posted: my words can heal your codebase. That reply said the author does perf passes all the time, but this prompt cut straight through the noise and quickly identified a net 10x speedup.

**Why it matters**: The prompt does not say what to optimize; it assumes a large improvement exists and lets the model find it. Theo's screenshot shows what he actually got: a set of performance PRs and review notes. It also continues the recent discussion about how to instruct agents: give a goal rather than a specific method.

**Posts and sources**: [Theo: Well fuck I think this worked](https://x.com/theo/status/2132371505384468944)
[davidsenra: a new prompt Tobi Lutke is getting value from](https://x.com/davidsenra/status/2132138745126363163)
[Tobi Lutke: my words can heal your codebase](https://x.com/tobi/status/2132312625430081994)

[![Theo's T3 Code thread Find 10x Runtime Speed Improvement: a list of performance PRs with ship or hold recommendations based on benefit and risk](/images/twitter-hots/2026-12-15/05-tobi-ambitious-prompt.jpg)](https://x.com/theo/status/2132371505384468944)

---

## 6. "2026 will be remembered as the year we stopped reading code": Theo's line and the debate in the replies

Theo posted: 2026 will be remembered as the year we stopped reading code.

Replies took different views. Some said people stopped reading every line, but not reviewing changes, and that the skill shifts from reading every line to checking intent: what it touched, what it could reach, and whether it can be reverted in one click. Others said what replaces reading is checking: the diff summary, the tests that ran, and what the agent says it did, and that these only help if they can be checked against each other. Others disagreed, saying that to build things that last long you still need to read code a lot.

The same day, Kent Beck posted: In the Before Times, reading code gave us moments of beauty. He said we now only look when things go bad: don't look, code gets worse, look, ugliness, look less. He asked what if the genie optimized for beauty, and said he is about to test a few ideas.

**Why it matters**: As agents write more code, whether people still read it bears on review, accountability, and code quality. Theo's line states the change bluntly, and the replies distinguish reading line by line from checking changes. Kent Beck raised a different angle: reading code used to bring moments of beauty, while now it often happens only when something goes wrong.

**Posts and sources**: [Theo: 2026 will be remembered as the year we stopped reading code](https://x.com/theo/status/2132299041488949516)
[Kent Beck: reading code used to give moments of beauty](https://x.com/KentBeck/status/2132596960297460110)

[![Card based on posts by Theo and Kent Beck: 2026 will be remembered as the year we stopped reading code; Kent Beck says reading code used to give moments of beauty, and now we only look when things go bad](/images/twitter-hots/2026-12-15/06-stopped-reading-code.jpg)](https://x.com/theo/status/2132299041488949516)

---

## 7. xQc keeps building games with Codex: a dodge roll, motion capture, and 128 subagents

The streamer xQc continued building games with Codex and GPT-6.3 Astra on stream. alexmichael posted: xQc filmed himself doing a dodge roll on webcam and told Codex to put it in his game; minutes later his knight was rolling and he lost it. Theo quoted the video: Next generation prompter not gonna lie.

drahirt posted that xQc had just mocap'd 25 animations and Astra 6.3 implemented them perfectly into the game he is building.

Tibo Sottiaux replied to xQc, telling him to run "change my system settings to allow 128 subagents and to use persistent mode" in Codex, and included text to append to the global Codex instructions file: always proactively look for ways to complete tasks faster by spawning up to 128 subagents in parallel. Tibo then replied: Warning. Don't do this at home kids. This will destroy your usage.

swyx posted that the marketing value of the OpenAI team of @trq212 and @thsottiaux converting xQc from Fable to Astra over the weekend will be measured in at least the hundreds of millions of dollars; he said xQc has no priors about anything and does not care about benchmarks, so it is all about unblocking him at every critical juncture.

**Why it matters**: Yesterday's discussion focused on Codex feedback from xQc's stream and a streamer mode; today's new items are his use of video and motion capture as prompts, and the Codex team giving him setup advice for parallel subagents. These clips show how a non-professional developer directs agents with video and natural language, and how large-scale parallel subagents affect usage.

**Posts and sources**: [alexmichael: xQc has Codex put his dodge roll in his game](https://x.com/alexmichael/status/2132327486491156502)
[Theo: Next generation prompter](https://x.com/theo/status/2132348785682751492)
[drahirt: xQc mocaps 25 animations](https://x.com/drahirt/status/2132340527697981519)
[Tibo Sottiaux: allow 128 subagents and persistent mode](https://x.com/thsottiaux/status/2132327938427425201)
[Tibo Sottiaux: this will destroy your usage](https://x.com/thsottiaux/status/2132328102026199477)
[swyx: the marketing value of xQc switching from Fable to Astra](https://x.com/swyx/status/2132541663084249478)

[![xQc's stream: xQc bending forward in front of the webcam, about to do a dodge roll, with the stream chat on the left](/images/twitter-hots/2026-12-15/07-xqc-dodge-roll-codex.jpg)](https://x.com/alexmichael/status/2132327486491156502)

---

## 8. ChatGPT: Chat and Work merge, and GPT-6.3 Astra comes to chat

ChatGPT posted: It's time: Chat and Work are now one simplified experience. You can now go from a quick question to building a site, creating slides, or getting things done on the web, all in the same conversation. On Instant, ChatGPT can use higher reasoning automatically for more complex tasks, and a slider lets you choose how deeply ChatGPT thinks through a task. With higher reasoning, any model can now use ChatGPT's built-in browser and create or edit files in the cloud. It started rolling out that day to ChatGPT Pro users, followed by Plus and Business users later in the week, across mobile, web, and desktop.

Tibo Sottiaux quoted the post: This week, Chat and Work are coming together. He thanked everyone who tried it early and sent feedback, and asked what should be simplified next. He said: This also means that GPT-6.3 Astra is coming to chat! He then added that it rolls out to Pro today, and Plus and Business over the next few days.

Another ChatGPT post listed a few things to know: you still have access to all the same models on your plan; ChatGPT and Codex now share one usage allowance; Instant text chats are unlimited and don't count toward the usage allowance. gdb quoted that note: No more work tab! The best UI is no UI. Sam Altman quoted ChatGPT's merge post: This is not our Christmas present, but I am nonetheless very very happy about it.

**Why it matters**: Merging Chat and Work reduces the need to switch between modes, and brings GPT-6.3 Astra to chat. ChatGPT and Codex sharing one usage allowance affects how people who use both split their usage.

**Posts and sources**: [ChatGPT: Chat and Work become one experience](https://x.com/ChatGPT/status/2132537083780825269)
[ChatGPT: things to know, including the shared usage allowance](https://x.com/ChatGPT/status/2132537085676732642)
[Tibo Sottiaux: GPT-6.3 Astra is coming to chat](https://x.com/thsottiaux/status/2132540349994438860)
[Tibo Sottiaux: rollout schedule](https://x.com/thsottiaux/status/2132540379354513494)
[gdb: No more work tab](https://x.com/gdb/status/2132598117719851218)
[Sam Altman: very happy about the merge](https://x.com/sama/status/2132547936395403413)

[![Frame from ChatGPT's video on merging Chat and Work: a road splits into two, with a Chat sign on the left and a Work sign on the right](/images/twitter-hots/2026-12-15/08-chatgpt-chat-and-work.jpg)](https://x.com/ChatGPT/status/2132537083780825269)

---

## 9. T3 Code: 100K stars on GitHub, and speed changes in the nightly build

maria_rcks from the T3 Code team posted: T3 Code just hit 100K stars on GitHub! She said it is the biggest project she has ever worked on, and thanked @theo and every contributor. Theo reposted it, then quoted it: Insane. Thank you all.

Earlier, Theo posted: ngl I am actually feeling the speed differences in the latest T3 Code nightly. Didn't expect to since it was already so fast, but now it feels almost like the threads are hard-coded.

Theo also reposted users sharing why they use it. LukeberryPi listed his reasons for using T3 Code: he can connect different providers, it is easy to see across multiple projects what needs him, the mobile app is good and has full parity, it feels fast and polished, it is open source and updated frequently, and the GitHub integration shows CI errors, approvals, and merge buttons. emilylai said she built her own harness of harnesses, including routing across skills and models by task and stage, a swarm mode, and phone use, and that she couldn't believe T3 is customizable like this and free.

**Why it matters**: Over the previous two days, T3 Code discussion centered on Codex usage and long-thread performance; today's new items are reaching 100K stars on GitHub and the speed change Theo noticed in the nightly build. The reasons users shared show why people use it as a single interface for multiple coding agents.

**Posts and sources**: [maria_rcks: T3 Code hits 100K stars](https://x.com/maria_rcks/status/2132480207088955509)
[Theo: Insane. Thank you all](https://x.com/theo/status/2132559897636360328)
[Theo: speed differences in the nightly](https://x.com/theo/status/2132394516120543426)
[LukeberryPi: reasons for using T3 Code (reposted by Theo)](https://x.com/LukeberryPi/status/2132435574103404620)
[emilylai: harness of harnesses (reposted by Theo)](https://x.com/emilylai/status/2132555541683618005)

[![T3 Code 100K GitHub stars image, with the digits formed from many contributor usernames](/images/twitter-hots/2026-12-15/09-t3-code-100k-stars.jpg)](https://x.com/maria_rcks/status/2132480207088955509)

---

## 10. thdxr: open-weight models are a legitimate part of our workflow

thdxr posted: you've seen all the stuff we've been putting out, open weight models are a legitimate part of our workflow. He attached his team's token counts for last week and said we couldn't do what we do without open weight.

The chart shows 933.160B tokens from December 7 to 13, 2026. The top five by tokens are DeepSeek at 337.079B (36.1%), Claude Opus 5.5 at 110.038B (11.8%), Gemini 4 Neon at 107.719B (11.5%), Kimi K3.1 Pro at 100.498B (10.8%), and GLM-5.3-Flash at 97.945B (10.5%); 89 other models total 179.880B (19.3%). The chart notes that it covers all providers, with DeepSeek variants combined.

**Why it matters**: Over the previous two days, thdxr talked about the gap between open-weight and closed models, and about the open-weight side needing to go on the offensive; today he shared his own team's actual usage. Three of the top five are open-weight models, with DeepSeek first, which puts concrete numbers behind the claim that open-weight models are part of the workflow.

**Posts and sources**: [thdxr: open-weight models are a legitimate part of our workflow](https://x.com/thdxr/status/2132532833227075925)

[![thdxr's team token usage from December 7 to 13: 933.160B total, with DeepSeek first at 337.079B, followed by Claude Opus 5.5, Gemini 4 Neon, Kimi K3.1 Pro, and GLM-5.3-Flash](/images/twitter-hots/2026-12-15/10-thdxr-open-weight-tokens.jpg)](https://x.com/thdxr/status/2132532833227075925)
