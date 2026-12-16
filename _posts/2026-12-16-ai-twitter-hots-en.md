---
layout: post
title: "AI Twitter Hots · 2026-12-16"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Claude Code, voice, Anthropic, harness, Pi, OpenCode, Codex, Vals AI, Harness Bench, Factory, Workstreams, poteto, agents, Antigravity, Google Workspace, Anthropic Institute, agent teams, thread start latency, Theo, T3 Code, xQc, Twitch, vibe coding, evals, hill climbing, addyosmani
lang: en
permalink: /2026/12/16/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-16
issue: 93
item_count: 10
headline: "Claude Code adds voice conversations; several benchmarks discuss how much the harness affects coding agent cost and success rate; Factory introduces Workstreams"
highlights:
  - label: "Claude Code voice"
    text: "ClaudeDevs announced that you can now have a voice conversation with Claude Code: press the sound wave button and talk through what you want to build or change, and Claude answers out loud and passes it to your session. The feature is in beta for Pro, Max, Ultra, and Team plans, on desktop and web."
  - label: "Harness comparisons"
    text: "Vals AI released Harness Bench, which tests how much the harness changes a coding agent's score and cost; the Pi team quoted its cost comparison, saying GPT-6.2 Sol cost USD 1.33 per task on Pi versus USD 3.18 on OpenCode. Tests by dani_avila7 and LangChain's Deep Agents comparison discussed the same question."
  - label: "Factory Workstreams"
    text: "Factory introduced Workstreams: multiplayer cloud agents for your entire team that run continuously towards an outcome for days, weeks, and even months. dexhorthy said Workstreams gives primitives that help organize agents around outcomes, rather than a division of labor modeled on human roles."
products: [Claude Code, Pi, OpenCode, Codex, Antigravity, Factory, Workstreams, T3 Code, Deep Agents]
stats:
  - value: "20"
    caption: "Learnings about working with agents that 0xaneri summarized from poteto's stream"
  - value: "500"
    caption: "Factor by which hours worked by AI agents at Anthropic have increased since late 2025, according to Anthropic"
  - value: "10"
    caption: "Discussions covered in this issue"
stat:
  value: "20"
  caption: "Learnings about working with agents that 0xaneri summarized from poteto's stream"
---

On Wednesday's timeline, the most-watched product update was voice conversations in Claude Code. ClaudeDevs said that you press the sound wave button and talk through what you want to build or change, and Claude answers out loud and passes it to your session.

Harnesses became another line of discussion. Vals AI released Harness Bench, which tests how much the harness changes a coding agent's score and cost; the Pi team quoted related benchmarks twice, highlighting Pi's cost advantage. dani_avila7 tested how harnesses behave under tool failures, and LangChain compared its Deep Agents with Pi, Codex, and Claude Code. Factory introduced Workstreams, which let a team's cloud agents run towards an outcome over long periods.

On engineering practice, 0xaneri summarized 20 learnings about working with agents from a 4.5-hour stream by poteto. Antigravity now supports Google Workspace accounts, after earlier fixing excessive background disk writes. The Anthropic Institute published a report saying that hours worked by AI agents inside Anthropic have increased around 500-fold since late 2025. charliermarsh of the Codex team said that more intelligent prewarming reduced thread start latency in Codex by about 75%. Theo posted chat log statistics responding to accusations that he spammed xQc's stream chat to promote T3 Code, and later posted that the vibe on the site made him question why he even bothered. trq212 posted that the top two streams on Twitch were vibe coding. addyosmani explained evals, hill climbing, and how Claude Code can help build evals.

## Today's picks

## 1. Claude Code: voice conversations

ClaudeDevs posted: You can now have a voice conversation with Claude Code! The post says you press the sound wave button and talk through what you want to build or change; Claude answers out loud and passes it to your session. The feature is in beta for Pro, Max, Ultra, and Team plans, on desktop and web.

The attached video shows a voice session: the user says the product page feels really slow and asks Claude to take a look; Claude answers, reads files and runs a command, finds that the page is waiting on all the reviews before it shows anything, and asks whether to load those after. After the user agrees, Claude starts timing the product page again.

addyosmani reposted the launch post. In replies, some people compared Claude Code's voice conversations with OpenAI's Skydive, launched the day before, as two different visions of voice-driven AI; others mentioned xQc yelling at Claude Code agents on stream last week.

**Why it matters**: Voice conversations let developers describe changes by speaking and hear Claude's answer, which changes how people interact with Claude Code. The demo video shows a full back-and-forth: a question, Claude finding the cause, and a change after confirmation.

**Posts and sources**: [ClaudeDevs: voice conversations with Claude Code](https://x.com/ClaudeDevs/status/2132951643415367772)
[addyosmani reposts ClaudeDevs' launch post](https://x.com/addyosmani/status/2132955091825234259)

[![Claude Code voice session: the user says the product page feels slow, and Claude replies that the page is waiting on all the reviews before it shows anything and asks whether to load those after](/images/twitter-hots/2026-12-16/01-claude-code-voice.jpg)](https://x.com/ClaudeDevs/status/2132951643415367772)

---

## 2. Harness comparisons: same model, different cost and success rate across harnesses

Vals AI posted about Harness Bench: How much does the harness actually matter for agents? The benchmark tests how much the harness changes a coding agent's score and cost. They ran Claude Opus 5.5, GPT-6.2 Sol, and Gemini 4 Neon on three harnesses each: Pi, OpenCode, and the model's own native harness (Claude Code, Codex, and Antigravity). Overall, scores changed little, but some harnesses significantly reduced costs. This post went up on the morning of December 15 and was later quoted by the Pi team.

The Pi team quoted Vals AI: "GPT-6.2 Sol cost $1.33 per task on Pi versus $3.18 on OpenCode at roughly equivalent scores. Claude Opus 5.5 cost $19.95 per task on Pi versus $26.29 on Claude Code, with a slightly higher score on Pi."

Earlier, the Pi team also quoted a test by dani_avila7: Do more with less. "pi was the cheapest and outperformed opencode, codex and Claude Code in both success rate and cost". dani_avila7's post compared five harnesses: fx, pi, opencode, codex, and Claude Code. He injected faults through an MCP proxy sitting in front of simulated services, ensuring every harness received the exact same faulty bytes. Success rate under faults and cost per successful task were: fx 81% and $0.39; pi 76% and $0.23; opencode 74% and $0.26; codex 72% and $0.28; Claude Code 69% and $0.33. He said fx had the highest success rate but was also the most expensive, and that only fx and pi made it onto the Pareto frontier.

LangChain also posted that it benchmarked Deep Agents against Pi, Codex, and Claude Code, and found that compared to provider-native harnesses, Deep Agents often achieves a comparable score for lower cost. hwchase17 added that they ran it on four datasets: Terminal Bench, Terminal Bench Science, Legal AI Benchmark, and APEX Agents. yb2698 highlighted the harness-leaderboard on Hugging Face: the same model and the same 197 tasks, with twenty different agent harnesses around it; DeepSeek V4.1 Flash solved 43% of them in one harness and 73% in another.

**Why it matters**: These tests all ask the same question: when the model stays the same, how much difference does the harness around it make? Vals AI's conclusion is that scores differ little while costs differ noticeably; dani_avila7 and Hugging Face's harness-leaderboard show that success rates can also diverge under tool failures or different task setups. For teams that use several coding agents, the harness itself is worth comparing separately.

**Posts and sources**: [Vals AI: introducing Harness Bench](https://x.com/ValsAI/status/2132641253888315603)
[Pi team: quoting the Harness Bench cost comparison](https://x.com/pidotdev/status/2132910288299254116)
[dani_avila7: harness comparison under fault injection](https://x.com/dani_avila7/status/2132714087033217431)
[Pi team: quoting dani_avila7's test](https://x.com/pidotdev/status/2132828027310543059)
[LangChain: Deep Agents compared with Pi, Codex, and Claude Code](https://x.com/LangChain/status/2132898661306712098)
[hwchase17: the four datasets](https://x.com/hwchase17/status/2132899733375160542)
[yb2698: same model, twenty harnesses](https://x.com/yb2698/status/2132835919971676653)

[![Vals AI Harness Benchmark chart comparing score and cost by harness, with GPT-6.2 Sol, Gemini 4 Neon, and Claude Opus 5.5 on Pi, OpenCode, and the lab's own harness](/images/twitter-hots/2026-12-16/02-harness-benchmarks.jpg)](https://x.com/ValsAI/status/2132641253888315603)

---

## 3. Factory Workstreams: multiplayer cloud agents for teams

Factory posted: Introducing Workstreams. Multiplayer cloud agents for your entire team that run continuously towards an outcome for days, weeks, and even months.

In follow-up posts, Factory explained how it works: your team sets an outcome, like remediating all CVEs or reducing AWS spend; an orchestrator plans the tasks and assigns cloud agents; any teammate can step in and steer; agents share context, skills, memories, and policies; and the Workstream improves over time. Another post said you can start from a template for vulnerability remediation, a migration, or auto-research, or build your own.

Factory co-founder and CEO Eno Reyes quoted the launch post, saying the firm of the future is run by a massively multiplayer AI system that continuously defines, achieves, and optimizes outcomes across every function of the business, and that Workstreams is the first step towards this vision. dexhorthy quoted the launch post, saying what he loves is that rather than playing house with a bunch of human-inspired roles, Workstreams gives primitives that help organize agents around outcomes. He said he had talked to many software leaders and heads of developer productivity recently, and they kept coming back to two points: several very senior engineers are building personal software factories and trying to push them out to their teams; and organizations don't think there will be one software factory across the company, so the job of developer productivity is to give people building blocks so every team can build its own system. He believes Workstreams is that building block, and said they use Workstreams for everything, with the multiplayer feature replacing a lot of what they used to use Slack for.

ausyao quoted the launch post, saying his pod uses a Workstream as an agentic PM: it classifies incoming tickets, remembers what each engineer is working on, and reassigns them to the right person or team, so meetings no longer go through a backlog.

**Why it matters**: Workstreams extends the unit of agent work from a single task to an outcome that runs for days to months, with several teammates taking part. dexhorthy's comment places this in the software factory discussion: teams need building blocks they can combine, rather than a fixed division of roles.

**Posts and sources**: [Factory: introducing Workstreams](https://x.com/factory/status/2132899014794490058)
[Factory: how Workstreams works](https://x.com/factory/status/2132899026676973635)
[Factory: start from a template](https://x.com/factory/status/2132899038559346825)
[Eno Reyes: the firm of the future](https://x.com/EnoReyes/status/2132900467776888879)
[dexhorthy: primitives for organizing agents around outcomes](https://x.com/dexhorthy/status/2132901437520924925)
[ausyao: using a Workstream as an agentic PM](https://x.com/ausyao/status/2132902874225283202)

[![Factory Workstreams video frame: a task list with a Rollout plan waiting on you, and in-progress tasks such as syncing a production replica and validating data integrity](/images/twitter-hots/2026-12-16/03-factory-workstreams.jpg)](https://x.com/factory/status/2132899014794490058)

---

## 4. Recap of poteto's stream: 20 learnings about working with agents

0xaneri posted: Last night, @poteto's 4.5-hour stream was a masterclass in building with agents. Here's a recap of the best learnings. The post lists 20:

1. Name your agents and give each one a job
2. Hand off work to a specialist agent
3. Have it restate what you said
4. Lost? Ask the agent for the vocabulary
5. Ask it questions, don't just yell
6. But make it research and pick defaults
7. Send agents to do the research
8. Ask for the short version
9. Don't use max mode for everything
10. Save swarms for parallel work
11. Ask for a status update
12. Run a 1:1 and ask for honest feedback
13. Give it a performance review
14. Try calm rage prompting
15. Scope your feedback, or fire the agent
16. Raise the stakes
17. Have it build you a feedback button
18. Let agents do the playtesting
19. End the day with a handoff note
20. Use ElevenLabs

poteto reposted the recap.

**Why it matters**: Most of these 20 learnings are concrete practices for communicating with, dividing work among, and checking the work of agents, such as having an agent restate your request, asking for the short version, and ending the day with a handoff note. They come from a long stream and are listed in order, which makes them easy to compare with your own habits.

**Posts and sources**: [0xaneri: 20 learnings from poteto's stream](https://x.com/0xaneri/status/2132897573266772327)
[poteto reposts the recap](https://x.com/poteto/status/2132903442490527817)

[![Frame from 0xaneri's recap video: item 1, "Name your agents and give each one a job", with poteto's stream on the left and the agents' workspace on the right](/images/twitter-hots/2026-12-16/04-poteto-stream-agent-learnings.jpg)](https://x.com/0xaneri/status/2132897573266772327)

---

## 5. Antigravity: Google Workspace accounts supported, and background disk writes fixed

The official Antigravity account posted: Google Antigravity is now available for @GoogleWorkspace accounts, across the Antigravity app, CLI, and supported IDE extensions. The post says admins can pick a Gemini Team plan for per-user quotas, or load prepaid credits for pay-as-you-go access. It adds that they know folks have been waiting for this, and that more multi-user org features are coming shortly.

_mohansolo of the Antigravity team posted that starting today, Google Workspace accounts can use Antigravity with no Google Cloud setup needed, and admins can get teams going in minutes. Google's Logan Kilpatrick posted that you can now sign up for a paid Antigravity plan through your Google Workspace account, and apologized for the early friction.

Earlier the same day, _mohansolo posted: Cut a release today (2.41.0) that fixes excessive background disk writes. Thanks for catching this! He quoted a December 13 post by NullNekoAI saying that the SSD-heavy write bug from versions 2.36/2.37 was still present in 2.40.0.

**Why it matters**: Workspace account support lets teams on Google Workspace use Antigravity without setting up Google Cloud. The background disk write issue fixed in 2.41.0 affects how much daily use wears on developers' drives.

**Posts and sources**: [Antigravity: available for Google Workspace accounts](https://x.com/antigravity/status/2132979003937968482)
[_mohansolo: no Google Cloud setup needed for Workspace accounts](https://x.com/_mohansolo/status/2132978458607411581)
[Logan Kilpatrick: paid plans through Workspace accounts](https://x.com/OfficialLoganK/status/2132981504137744639)
[_mohansolo: 2.41.0 fixes excessive background disk writes](https://x.com/_mohansolo/status/2132740550780686522)

[![Antigravity graphic: "Now available for Google Workspace", next to a Sign in to Antigravity card with a Continue with Google button](/images/twitter-hots/2026-12-16/05-antigravity-workspace.jpg)](https://x.com/OfficialLoganK/status/2132981504137744639)

---

## 6. Anthropic Institute: how teams of agents are changing research at Anthropic

Anthropic posted: New from the Anthropic Institute: How teams of agents are changing the nature of research at Anthropic. The post says that since late 2025, the number of hours worked by AI agents at Anthropic has increased around 500-fold. Their median researcher works with up to 10 agents at once, and 38% of agents work in teams of 100 or more.

Anthropic said the expansion of agent teams has dramatically changed the nature of its research work: 99% of its public internal messages are now written to or by an agent, and it is often able to make progress on hard research tasks by increasing the number of agents that tackle a task at once. The report also offers a first look at how teams of agents might begin to change scientific discovery in similar ways, and at the safety and security implications these teams of agents carry.

Anthropic's RLanceMartin posted: at Anthropic, there's been a 500x increase in the hours of agent work over the past year. His chart, relative to fall 2025, shows agent hours up 500×, agent hours in teams of 10 or more up 330×, and employees up 2.7×. AndrewCurran_ quoted Anthropic's post: The invisible frontier.

**Why it matters**: The report gives concrete figures on how Anthropic uses agents internally, including how many agents researchers work with at once and the share of internal messages involving agents. It extends "using many agents at once" from an individual habit to the way a research team works.

**Posts and sources**: [Anthropic: how teams of agents are changing research](https://x.com/AnthropicAI/status/2132907661876142081)
[RLanceMartin: 500x increase in hours of agent work](https://x.com/RLanceMartin/status/2132918539640258691)
[AndrewCurran_: The invisible frontier](https://x.com/AndrewCurran_/status/2132908620023206248)

[![Chart shared by RLanceMartin: relative to fall 2025, agent hours at Anthropic rose 500×, agent hours in teams of 10 or more rose 330×, and employees rose 2.7×](/images/twitter-hots/2026-12-16/06-anthropic-agent-teams.jpg)](https://x.com/RLanceMartin/status/2132918539640258691)

---

## 7. Codex: thread start latency reduced by about 75%

charliermarsh of the Codex team posted: We reduced thread start latency in Codex by ~75% (3.34s to 0.87s on macOS) via more intelligent prewarming. He explained that this is the time between hitting Enter in a new thread and kicking off the first model request.

The attached chart shows that the median thread start latency on macOS mostly stayed between 2.5 and 3.3 seconds from November to early December, is labeled 3.34s around December 8, then drops sharply, and is labeled 0.87s around December 15. steipete reposted this post.

The same day, charliermarsh also reminded people that the Codex for OSS program was renewed in September and the number of available grants doubled to 10,000, including six months of ChatGPT Pro.

**Why it matters**: The wait when starting a new thread is a delay people hit every time they begin a new task. charliermarsh gave concrete before-and-after numbers and said the improvement came from more intelligent prewarming.

**Posts and sources**: [charliermarsh: Codex thread start latency reduced by ~75%](https://x.com/charliermarsh/status/2132941377189110236)
[steipete reposts charliermarsh's post](https://x.com/steipete/status/2132983322712437069)
[charliermarsh: reminder about Codex for OSS](https://x.com/charliermarsh/status/2132966720578953538)

[![Chart of median Codex thread start latency: 3.34s around December 8, then falling to 0.87s around December 15](/images/twitter-hots/2026-12-16/07-codex-thread-start-latency.jpg)](https://x.com/charliermarsh/status/2132941377189110236)

---

## 8. Theo: responding to the T3 Code controversy, and "question why I even bother"

Theo continued on December 15 to respond to the controversy over chat flooding xQc's stream with T3 Code mentions. Quoting a post by aGim_asf, he wrote: This goes really hard until you realize that T3 Code was mentioned by over 300 of his chatters before I even showed up. He said the "crash out" in the clip was 2 days after his last mention of T3 Code, and that xQc's team had reached out asking him to join. Theo said he was less than 0.4% of all T3 Code mentions, and that he stopped the moment xQc seemed disinterested.

The statistics chart he attached shows 2,116 messages mentioning T3 in the December 11 stream, 8 of them from Theo, and 302 other accounts mentioning T3 before Theo's first mention.

Later Theo posted: I'm not going to lie, the vibe on the site has me question why I even bother. He said he had poured much of his time, energy, and money into building an open source solution to problems he and his friends have while building, and got endless accusations and harassment in return. He said the better T3 Code gets, the worse he is treated, and ended by apologizing for the vent.

codewithantonio quoted that post, recalling that Theo had supported and recommended his work since 2023, said he never understood why Theo gets hate daily, and hoped Theo knows how much positive impact he has had on people. Theo also posted that he wants to find about 5 T3 Code users in SF that he can watch work and make a bunch of fixes, to make sure he is not over-optimizing for his own usage patterns.

**Why it matters**: The dispute started with chat spam on a streamer's broadcast, but it also shows the public pressure open source tool authors face when promoting their own work. The chat log statistics Theo posted are the basis of his response to the spam accusation; the later vent and developers' responses show the different views in the community.

**Posts and sources**: [Theo: responding to the T3 Code spam accusation](https://x.com/theo/status/2132725367463190838)
[Theo: questioning why he even bothered](https://x.com/theo/status/2132728018254930356)
[codewithantonio: recalling Theo's support](https://x.com/codewithantonio/status/2132861943215980638)
[Theo: wanting to watch T3 Code users in SF work](https://x.com/theo/status/2132712112728498456)

[![Statistics chart shared by Theo: 2,116 messages mentioned T3 in xQc's December 11 stream chat, 8 of them from Theo, and 302 other accounts mentioned T3 before Theo's first mention](/images/twitter-hots/2026-12-16/08-theo-t3-code-chat-logs.jpg)](https://x.com/theo/status/2132725367463190838)

---

## 9. trq212: the top two streams on Twitch are vibe coding

trq212 posted: The top two steams on Twitch are vibe coding (spelling as in the original post). The image shows screenshots of two Twitch streams: on the left, xQc's stream showing 50K viewers, with an agent chat interface on screen; on the right, zackrawr's stream titled UNBANNED VIBECODING, showing 44.9K viewers.

In the previous days, xQc built a game with Codex on stream while chat pushed him to use T3 Code, which prompted a fair amount of discussion among developers.

**Why it matters**: Two streamers among the most-watched on Twitch were coding with AI live at the same time, which shows vibe coding reaching a mainstream streaming audience. It also continues the developer discussion sparked by xQc's streams in the previous days.

**Posts and sources**: [trq212: top two Twitch streams are vibe coding](https://x.com/trq212/status/2133000468104413515)

[![Twitch screenshots shared by trq212: xQc's stream showing 50K viewers, and zackrawr's stream titled UNBANNED VIBECODING showing 44.9K viewers](/images/twitter-hots/2026-12-16/09-twitch-vibe-coding-streams.jpg)](https://x.com/trq212/status/2133000468104413515)

---

## 10. addyosmani: evals, hill climbing, and how Claude Code can help

addyosmani posted: What are evals, hill climbing and how can Claude Code help you with them? He says an eval is just a collection of real work samples and a definition of what success looks like for each one. For code review, it might be 20 pull requests with known bugs, and success is just whether the reviewer found those bugs.

He says that without an eval, people change a prompt a bit, see how it works on a few examples, and decide based on a gut feeling whether the change is good; with an eval, you can see whether the change actually improved things or broke things, and get the whole team aligned on the definition of success. He calls the eval the scoreboard and hill climbing how you improve it: make a change, evaluate, keep it if better, revert it if worse, and repeat. He also suggests reserving a few test cases that you don't use while making changes, because improving only on the examples you tuned on is not actually improving anything.

He described several Claude Code commands. If you have an app that uses the Claude API, you can run /claude-api build-eval in Claude Code, which builds an eval inside your codebase with you, and you check the examples and the grading; then run /claude-api hillclimb to improve the app one change at a time, keeping some examples held out so it can catch overfitting. For code review, /eval-builder builds an eval from bugs in the codebase that shipped and were later fixed: it finds the pull requests that introduced the bug, you confirm, and then it runs /code-review on those pull requests and shows what the review found, what it missed, and how noisy it was on similar PRs with no known bugs. After that, you can find one of the bugs it didn't find, write a rule for that kind of bug in REVIEW.md, and run the eval again to see whether the rule is worth keeping.

addyosmani quoted ClaudeDevs' post announcing /eval-builder: We're making it easier to build your own code review evals. That announcement went up on the morning of December 15. BHolmesDev quoted the same post, saying not to stop at code review but to eval every part of the agent pipeline, such as whether adding a research agent yields better first-pass code, whether specs improve code quality, and whether agents can assess risk to auto-merge their work.

**Why it matters**: The post turns evals and hill climbing into a process you can follow, mapped to specific Claude Code commands. Its focus is evaluating review quality with real bugs from your own codebase, rather than judging prompt changes by gut feeling.

**Posts and sources**: [addyosmani: evals, hill climbing, and Claude Code](https://x.com/addyosmani/status/2132929517748642068)
[ClaudeDevs: building code review evals with /eval-builder](https://x.com/ClaudeDevs/status/2132635379463537078)
[BHolmesDev: eval every part of the agent pipeline](https://x.com/BHolmesDev/status/2132885209217470571)

[![Card based on addyosmani's post: the eval is the scoreboard and hill climbing is how you improve it, plus the commands /claude-api build-eval, /claude-api hillclimb, and /eval-builder](/images/twitter-hots/2026-12-16/10-evals-hill-climbing.jpg)](https://x.com/addyosmani/status/2132929517748642068)
