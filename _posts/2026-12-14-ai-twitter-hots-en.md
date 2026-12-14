---
layout: post
title: "AI Twitter Hots · 2026-12-14"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, trq212, Thariq, spec, mockups, poteto, xQc, Codex, T3 Code, Theo, Claude Code, GPT-6.3 Astra, Tibo Sottiaux, Perplexity, open-weight models, thdxr, OpenClaw, SSH, mitsuhiko, Blood, thermite, rauchg, badlogic, a16z
lang: en
permalink: /2026/12/14/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-14
issue: 91
item_count: 10
headline: "trq212 lays out how to build complex new projects with agents, and poteto pushes back on specs; poteto and trq212 join xQc's stream; Theo says T3 Code loads long threads up to 137x faster"
highlights:
  - label: "trq212"
    text: "trq212 posted what he thinks is the best way to build complex new projects with agents: write a detailed spec and ask the model to interview you, make interactive html mockups, then break down the work and build it piece by piece. poteto replied that she likes not having a spec and keeping it fluid and iterative. trq212 responded that by spec he meant a thoughtful prompt."
  - label: "xQc's stream"
    text: "trq212 posted that @xqc @poteto and I are live, and poteto quoted it to say megacooking. On the stream, xQc's chat kept pushing him to use T3 Code, and he gave feedback on the Codex app; afterwards trq212 said gonna need to build streamer mode into Codex."
  - label: "T3 Code"
    text: "Theo said T3 Code should feel significantly faster on really long threads; he spent the last few days optimizing the db layer, with results up to 137x faster to load on his real threads. Earlier he posted that he had just seen someone raw dogging Claude Code in a terminal like it was 2025 still."
products: [Codex, T3 Code, Claude Code, GPT-6.3 Astra, OpenCode, thermite, Blood]
stats:
  - value: "137x"
    caption: "T3 Code opening a tool-heavy thread, down from 12.2 s to 89 ms"
  - value: "600"
    caption: "Pro 100 codes Tibo Sottiaux ended up handing out, after initially offering 500"
  - value: "10"
    caption: "Discussions covered in this issue"
stat:
  value: "137x"
  caption: "T3 Code opening a tool-heavy thread, down from 12.2 s to 89 ms"
---

On Monday's timeline, discussion moved from the GPT-6.3 Astra launch itself to how people build things together with agents. trq212 posted what he thinks is the best way to build complex new projects with agents: write a detailed spec and ask the model to interview you, make interactive html mockups, then break down the work and build it piece by piece. poteto replied that she likes not having a spec and keeping it fluid and iterative; trq212 later explained that by spec he meant a thoughtful prompt.

Streaming became another thread. The streamer xQc was building games with Codex and GPT-6.3 Astra, his chat pushed him to use T3 Code, and he gave feedback on the Codex app. Then trq212 posted that @xqc @poteto and I are live, and poteto and trq212 joined the stream. On Theo's side, T3 Code got db-layer optimizations for really long threads, which he said made loading up to 137x faster.

On the model and ecosystem side, Tibo Sottiaux handed out 600 Pro 100 codes so people could try GPT-6.3 Astra; Perplexity's Arav Srinivas said the model's external usage on Perplexity first crossed 100B tokens and later 200B. The open-weight debate continued from yesterday: OpenClaw reposted "Open weight models are free speech," and thdxr said open-weight models have continually been on the defense and that Anthropic has to be put on the defensive. Theo criticized SSH as a poor fit for TUIs and criticized the labs' remote control features. mitsuhiko wrote A Language For Nobody about agents building languages for agents; thdxr talked about thermite and the INFERNO CLUSTER behind it.

## Today's picks

## 1. trq212: building complex new projects with agents, with specs, mockups, and piece-by-piece work

trq212 posted that he thinks the best way to build complex new projects with agents is to:

- Write a detailed spec, and ask the model to interview you.
- Make interactive html mockups that cover the core flows, design, and so on, and iterate until it feels good.
- Give the agent that context, break down the work, and build it piece by piece.
- Iterate as needed.
- If you end up diverging too much, throw it out and start again with the new information you've learned.

He said one-shotting from a spec (or even worse, a prompt) is still bad, and he usually regrets it, even if the models can do it.

Some people asked about swarms and subagents. trq212 replied that using subagents or swarms to break down a specific task is not super useful, because a main thread can do it; but it can be useful to split off separate threads of work, for example having one planning session and then asking it to "spin off two child sessions to implement each of these characters."

poteto replied to trq212: i like not having a spec and keeping it fluid and iterative. She said she almost always learns more about what she wants as it's being built, so she tries to get first to the moment when she can give critical feedback on something tangible.

trq212 replied to poteto that he was not quite expecting the post to pop off like it did, and that he was using the word spec to mean "a thoughtful prompt, high entropy tasks require longer prompts." He quoted his earlier reply to ThePrimeagen: specs can get out of date and generally don't encourage putting them in the repo; but if you're doing original work that can't be described succinctly, such as finding security vulnerabilities, making Mario Kart but with frogs, or converting a codebase into Rust, you should expect to write a lot more about what you think you want.

trq212 also said there was a lot of interest in the best ways to work with agents, and that he might stream on X in a couple of hours showing how he works on the video game he had been building.

**Why it matters**: The post spells out a "think it through first" approach in concrete steps: a spec, an interview by the model, mockups, and piece-by-piece building. poteto's reply represents another approach: get to something tangible you can react to, and work out what you want along the way. trq212's later explanation shows that part of the disagreement is about what the word spec means.

**Posts and sources**: [trq212: how to build complex new projects with agents](https://x.com/trq212/status/2132202069406994826)
[trq212: swarms and subagents](https://x.com/trq212/status/2132210603976782300)
[poteto: likes not having a spec, keeping it fluid and iterative](https://x.com/poteto/status/2132243920314872156)
[trq212: by spec he meant a thoughtful prompt](https://x.com/trq212/status/2132248324430610777)
[trq212: might stream to show how he works](https://x.com/trq212/status/2132216819415228543)

[![Card based on trq212's post: the best way to build complex new projects with agents, including writing a detailed spec, asking the model to interview you, and making interactive html mockups](/images/twitter-hots/2026-12-14/01-trq212-specs-mockups.jpg)](https://x.com/trq212/status/2132202069406994826)

---

## 2. xQc's stream: poteto and trq212 join, and a streamer mode for Codex

The streamer xQc has been building games with Codex and GPT-6.3 Astra on stream. konemuted posted that xQc was using a foot pedal under his desk so he could easily communicate with his agents to vibe code his games. alexmichael posted that OpenAI's Codex lead Tibo might be joining xQc's stream live.

alexmichael also posted a clip titled XQC HAS FEEDBACK FOR THE CODEX APP, in which xQc says: "When it's working there should be something in here that says that it's working… it's really a small feedback, but it means a lot". willdepue quoted the clip: good feedback for codex team. please assign someone to watch xqc's whole stream and fix all the papercuts.

trq212 posted: @xqc @poteto and I are live, with a Twitch link. poteto quoted it to say megacooking and replied we are zerging; trq212 replied to poteto: SWARMING. konstiwohlwend posted that poteto and trq212 were on xQc's stream and called on @thsottiaux and @theo to get in there too. After the stream, trq212 posted his own Twitch address and said he would stream more in the future.

Later poteto posted: learn more words, with a clip titled XQC ASKED A GROK ENGINEER FOR PROMPT ENGINEERING TIPS AND GOT TOLD TO READ A DICTIONARY. She then added: i was being genuine btw lmao; knowing more words, concepts, and mental models means you can describe your vision more clearly.

trq212 posted: gonna need to build streamer mode into Codex. Theo replied: I've been asking for this for a year lmao; in another post Theo said: xqc is the new theo.

**Why it matters**: A streamer who is not a professional developer spent long stretches of a live stream using coding agents and gave direct product feedback, and people from the Codex team and developers who build agent tools responded. poteto and trq212 joining the stream brought the earlier discussion about specs and methods onto the stream itself.

**Posts and sources**: [trq212: live with xQc and poteto](https://x.com/trq212/status/2132260490281885932)
[poteto: megacooking](https://x.com/poteto/status/2132262051376721948)
[konemuted: xQc uses a foot pedal to talk to his agents](https://x.com/konemuted/status/2132194907842592935)
[alexmichael: xQc's feedback for the Codex app](https://x.com/alexmichael/status/2132223323379568853)
[willdepue: watch xQc's whole stream and fix the papercuts](https://x.com/willdepue/status/2132282242487709881)
[poteto: learn more words](https://x.com/poteto/status/2132279637657235527)
[poteto: more words help you describe your vision more clearly](https://x.com/poteto/status/2132279889122476512)
[trq212: gonna need to build streamer mode into Codex](https://x.com/trq212/status/2132281813284602212)
[Theo: xqc is the new theo](https://x.com/theo/status/2132283319736050136)

[![xQc stream: Codex with a call window showing poteto as Grok Bot and trq212 as ChatGPT, Prev. Claude; Codex is handling swarm and zerg instructions, with GPT-6.3 Astra selected](/images/twitter-hots/2026-12-14/02-xqc-stream-poteto-trq212.jpg)](https://x.com/poteto/status/2132279637657235527)

---

## 3. T3 Code: long threads load up to 137x faster, and "raw dogging Claude Code in a terminal"

Theo posted: Just saw someone raw dogging Claude Code in a terminal like it was 2025 still.

Later Theo posted: T3 Code should feel significantly faster for you (and your agents) on really long threads. He said he had spent the last few days optimizing the db layer, with results up to 137x faster to load on his real threads. The attached table shows opening a tool-heavy thread going from 12.2 s to 89 ms, a 137x speedup; creating a thread with extensive parent history 27x faster; paging through 60k items 23x faster; archiving a large thread 15x faster; and reconnecting the sidebar 8.5x faster. A note says these are benchmarks from the merged changes, and ordinary short threads saw little difference. He also wrote that on his actual fleet he measured a median 55x speedup for the timeline count query.

On xQc's stream, chat kept pushing him to use T3 Code, and alexmichael posted a clip titled XQC CRASHES OUT AFTER CHAT KEEPS PUSHING HIM TO USE T3 CODE. Theo quoted it: Idk who's pushing T3 Code on him so hard right now, but tbh it's probably not a great fit for him until we make voice mode 10x better. He then added: Either way, let him cook! Learning a ton about what a "non dev" building with AI looks like through his streams.

Theo also quoted joelhooks to say: idk how OpenAI cooked as hard as they did with prompt suggestions but they are incredible. We don't deserve the credit here! joelhooks had posted that a suggested next prompt in T3 Code made him laugh.

**Why it matters**: Yesterday's T3 Code discussion centered on Codex usage and 0.1.16; today's new items are the long-thread performance work and T3 Code being pushed in xQc's stream chat. Theo's response to the latter turned the topic toward how non-developers build with AI.

**Posts and sources**: [Theo: raw dogging Claude Code in a terminal](https://x.com/theo/status/2131925198052180355)
[Theo: T3 Code long threads load up to 137x faster](https://x.com/theo/status/2132260064023261506)
[alexmichael: xQc crashes out after chat pushes T3 Code](https://x.com/alexmichael/status/2132217026706022505)
[Theo: T3 Code probably not a great fit for him yet](https://x.com/theo/status/2132243211842445459)
[Theo: let him cook](https://x.com/theo/status/2132243357233779030)
[Theo: OpenAI's prompt suggestions are incredible](https://x.com/theo/status/2132250171308478968)

[![T3 Code performance table: opening a tool-heavy thread went from 12.2 s to 89 ms, a 137x speedup; below, a median 55x speedup for the timeline count query on his actual fleet](/images/twitter-hots/2026-12-14/03-t3-code-long-threads.jpg)](https://x.com/theo/status/2132260064023261506)

---

## 4. GPT-6.3 Astra: a Pro 100 code giveaway, and usage on Perplexity

Tibo Sottiaux posted: If you have FOMO and feel that you are on the wrong subscription, then DM me and will gift you a free month of Pro 100 to try out GPT-6.3 Astra. He said he had 500 codes to hand out.

Later he posted: Ended up handing out 600 codes. Here is a small recap of what happened. The images show 555 DM requests in six minutes, 150 of them in the first minute; 3,326+ DMs overnight; and 393 of 600 codes redeemed, or 65.5%.

Perplexity's Arav Srinivas posted: GPT 6.3 Astra has crossed 100B tokens (external usage) in a little over 24 hours on Perplexity. Growing super fast in terms of users explicitly picking on model selector. Later he said: Crossed 200B now. 2.5x the rate of Opus 5.5 in terms of manual model selector picks. OpenAI's gdb quoted the latter: love seeing the enthusiasm for 6.3 Astra!

Tibo also posted that he asked Astra to pick 10 things from a thread collecting non-visual results and make an edit: a video with music to post back on X, asking it not to make the underlying examples about games or animation, because people had seen a lot of that and understood it's super good at it already.

**Why it matters**: Yesterday's discussion focused on the speed pressure from adoption growth; today's new information is OpenAI handing out codes so people can try the model, and how users on a third-party platform are choosing it. The codes going from 500 to 600 suggests requests exceeded what was initially prepared.

**Posts and sources**: [Tibo Sottiaux: Pro 100 codes to try GPT-6.3 Astra](https://x.com/thsottiaux/status/2131982894872789205)
[Tibo Sottiaux: ended up handing out 600 codes](https://x.com/thsottiaux/status/2132238759802675613)
[Arav Srinivas: crossed 100B tokens on Perplexity](https://x.com/AravSrinivas/status/2131988660384076176)
[Arav Srinivas: crossed 200B tokens](https://x.com/AravSrinivas/status/2132239372766646735)
[gdb: love seeing the enthusiasm for 6.3 Astra](https://x.com/gdb/status/2132251851122942268)
[Tibo Sottiaux: asked Astra to pick 10 examples for a video](https://x.com/thsottiaux/status/2131944016975696273)

[![Tibo Sottiaux's Pro 100 giveaway recap: 555 DM requests in six minutes, 150 in the first minute, with 3,326+ DMs overnight at the bottom](/images/twitter-hots/2026-12-14/04-astra-pro100-giveaway.jpg)](https://x.com/thsottiaux/status/2132238759802675613)

---

## 5. Open-weight models: the free speech slogan, and thdxr on going on the offensive

OpenClaw posted: Open weight models are free speech, quoting the same line that joshavant had posted a little earlier. OpenClaw then posted: This is a movement. Please rt quote with "Open weight models are free speech".

thdxr posted: open weight models have continually been on the defense. He said this isn't going to work, anthropic will win this battle eventually, and added have to put anthropic on the defensive.

**Why it matters**: Yesterday thdxr argued that people who are pro open-weight models have no issue with closed ones existing, and said the gap between closed and open-weight models was the biggest it had ever been; today he took a different angle, arguing that the open-weight side has continually been on the defense and needs to put the other side on the defensive. At the same time, OpenClaw turned "open-weight models are free speech" into a slogan it asked people to repost.

**Posts and sources**: [OpenClaw: Open weight models are free speech](https://x.com/openclaw/status/2131922735555379638)
[OpenClaw: This is a movement](https://x.com/openclaw/status/2131936434370269620)
[thdxr: open-weight models have continually been on the defense](https://x.com/thdxr/status/2131933173546152335)

[![Card based on posts by thdxr and OpenClaw: open-weight models have continually been on the defense, and Anthropic has to be put on the defensive; OpenClaw reposts Open weight models are free speech](/images/twitter-hots/2026-12-14/05-open-weight-free-speech.jpg)](https://x.com/thdxr/status/2131933173546152335)

---

## 6. Theo: SSH is terrible for TUIs, and so is the labs' remote control

Quoting Grok's answer about SSH being a terrible fit for 60 fps full-buffer terminal apps, Theo posted: I don't think people understand just how terrible SSH is for TUIs. He said: I blame every lab for shipping absolute garbage for "remote control". ChatGPT and Claude's remote features are worse than SSH. SSH is still bad.

Later he quoted his own post: I asked 6.3 Astra to make a video to visualize this. The video frame reads This spinner runs over SSH, above a Claude Code interface running over SSH.

Later still, he quoted the post again: This accidentally became an IQ test and a lot of developers failed it.

**Why it matters**: Coding agents increasingly run on remote machines, so the remote terminal experience directly affects how they are used. Theo's criticism targets both SSH itself and the remote control features the labs ship, and he had a model make a video to illustrate the problem.

**Posts and sources**: [Theo: SSH is terrible for TUIs](https://x.com/theo/status/2132012698011615618)
[Theo: asked 6.3 Astra to make a video to visualize this](https://x.com/theo/status/2132023871201243189)
[Theo: accidentally became an IQ test](https://x.com/theo/status/2132227284417601853)

[![Card based on Theo's post: SSH is terrible for TUIs, the labs ship garbage for remote control, and ChatGPT's and Claude's remote features are worse than SSH](/images/twitter-hots/2026-12-14/06-ssh-tui-remote-control.jpg)](https://x.com/theo/status/2132012698011615618)

---

## 7. mitsuhiko: A Language For Nobody, agents building languages for agents

mitsuhiko posted: Some weekend thoughts on Rust for agents, agentic Rust forks and new agent specific languages. The link points to his essay that day, A Language For Nobody, subtitled Agents now grow their own languages.

The essay says that earlier in the year he wrote about languages for agents, and ten months later there has been a Cambrian explosion of people dabbling with them; but things moved so quickly that he thinks we have already reached the point where agents build languages for agents. It says there has been a major move towards Rust in recent months, because the type system and borrow checker give a lot more verification before a program runs; but Rust's slow compile times and large disk usage are turning into a major source of pain for high-concurrency agentic workflows, and a number of forks of Rust's compiler have appeared.

The essay also mentions Blood, announced in November by Kit Langton from Anomaly, which wants to replace Rust for Anomaly's uses, types effects, apparently stores code in sqlite, and has no unsafe. It argues that Astra 6.3 is an amazing model but the code it generates looks repulsive, because it is not written with human readers in mind but for token efficiency and agents. It closes by asking about programming language communities: when a language is machine-made, will humans apply the same level of care, and could a language community end up being a community of one.

Earlier that day, thdxr posted a screenshot of code and said it gets deployed by the single thermite binary, with zero dependency on nodejs or any js runtime, adding btw it's all written in blood.

**Why it matters**: The essay extends the impact of agents writing code to programming languages themselves: first compilers optimized for agents, then agents building languages for agents. It also raises a human and community question: can a language written for machines still form a community of people?

**Posts and sources**: [mitsuhiko: weekend thoughts on Rust for agents](https://x.com/mitsuhiko/status/2132153883937968563)
[Essay: A Language For Nobody](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/)
[thdxr: it's all written in blood](https://x.com/thdxr/status/2131930003906740528)

[![Cover image of the essay A Language For Nobody, subtitled Agents now grow their own languages, by Armin Ronacher, dated December 13, 2026](/images/twitter-hots/2026-12-14/07-language-for-nobody.jpg)](https://x.com/mitsuhiko/status/2132153883937968563)

---

## 8. thermite: thdxr's INFERNO CLUSTER, and psychoscript spun out of OpenCode

thdxr posted: i'm setting up my dream infra i always wanted. He described bare metal servers around the world, where every server runs everything so there are minimal network hops, and said this is why i started making thermite...for the INFERNO CLUSTER. The video shows a server named ash-001 labeled bare metal · debian 13, with the caption One binary, Blood or Rust, under systemd.

Later he added that one massive problem is that they still don't want to own their databases for now, and any good db provider is hosted in major clouds where its customers are, so latency from not using AWS can be a problem; however, he found some providers that seem to be very close to us-east-1 and can provide 1-2ms latency to databases within it.

thdxr also posted: initially when we decided to spin out psychoscript from opencode we thought it was just a fun thing to do, but he said it's crazy how many new things it unlocked for them; js is a great language to embed, and it was just too hard to embed it before.

The thermite GitHub repository describes it as infrastructure as code for agents: you describe your infrastructure in JavaScript or TypeScript, thermite shows what will change before it touches anything, and it picks up where it left off if a deploy is interrupted. The repository was created on December 13, 2026 (morning, Beijing time), slightly before the discussions covered in this issue.

**Why it matters**: thdxr presents thermite together with the infrastructure he is setting up, which shows that this infrastructure-as-code tool for agents was built for his own needs. What psychoscript unlocked after being spun out of OpenCode is also something he talked about the same day.

**Posts and sources**: [thdxr: thermite and the INFERNO CLUSTER](https://x.com/thdxr/status/2132243345980399971)
[thdxr: databases and latency](https://x.com/thdxr/status/2132271206753767576)
[thdxr: psychoscript spun out of OpenCode](https://x.com/thdxr/status/2132273623981285536)
[thdxr: code deployed by thermite, written in Blood](https://x.com/thdxr/status/2131930003906740528)
[GitHub: anomalyco/thermite](https://github.com/anomalyco/thermite)

[![thermite video frame: server ash-001 labeled bare metal and debian 13, an inference service in the middle, and the caption One binary, Blood or Rust, under systemd](/images/twitter-hots/2026-12-14/08-thermite-inferno-cluster.jpg)](https://x.com/thdxr/status/2132243345980399971)

---

## 9. People who never touched code building things, and the debate over "experts" and skill

Guillermo Rauch posted: We're already seeing people who have never touched code build mind-blowing things, and we will see many more of them over time. This will make some "experts" extremely mad. He said many of those outspoken people never "got it" anyways, and that Steve Jobs built the iPhone by focusing on the end-user experience and working backwards to the engineering. He called the current era the true birth of software engineering, and said that if you know nothing about what happened in the past 50 years, you shouldn't feel timid or diminished, but focus on shipping.

badlogic quoted a post by zeeg: if your vision of the future is that everyone just presses a magic button without skill, thought, emotion, or talent, to create mediocre remixes of what came before, then we can't be friends. He said he couldn't imagine a more boring, gray future. zeeg's post said it had become popular to diminish people's abilities by flexing slop demos, and that "Coding is solved" isn't even true: you might not literally type out syntax anymore, but software development is still largely just as complex as before.

badlogic also posted that he had opus 5.5 and astra 6.3 each come up with a solution design for a smallish problem, then had them review each other's design; Astra threw away its design and said Opus's was clearly better with respect to performance, simplicity, and correctness.

poteto posted: build things that only you can build.

**Why it matters**: One side says people who have never touched code are building mind-blowing things; the other rejects a future in which everyone presses a button and produces mediocre remixes. The argument is not about whether models can generate code, but about how much room skill, taste, and human effort still have.

**Posts and sources**: [rauchg: people who never touched code build mind-blowing things](https://x.com/rauchg/status/2132198167341109454)
[badlogic: not a future of magic buttons](https://x.com/badlogicgames/status/2132242480989110604)
[zeeg: diminishing people's abilities with slop demos](https://x.com/zeeg/status/2132238439940829300)
[badlogic: Opus 5.5 and Astra 6.3 review each other's designs](https://x.com/badlogicgames/status/2131932931363074473)
[poteto: build things that only you can build](https://x.com/poteto/status/2132239697800048735)

[![Card based on posts by rauchg and badlogic: people who have never touched code build mind-blowing things, which will make some experts extremely mad; if the future is everyone pressing a magic button, then we can't be friends](/images/twitter-hots/2026-12-14/09-experts-and-craft.jpg)](https://x.com/rauchg/status/2132198167341109454)

---

## 10. a16z: token prices fell, but token spend still tripled

a16z posted: Token prices got way cheaper, but we're using so many more of them that token spend still tripled. The post lists that since April, tokens used are up about 10x, token spend is up about 3x, and the price per token is down about 70%. Meanwhile, most of the GPUs that serve those tokens got more expensive to rent: H200 about 2.2x, B200 about 2.1x, H100 up 68%, RTX PRO 6000 up 47%, and A100 down 16%. a16z called this Jevons paradox in action: cheaper tokens are driving even more demand.

The attached chart is titled Token Spend & GPU Prices Continue To Rise, indexed to April 10, 2026 = 100%, with the source listed as Ornn Data and OpenRouter (as of December 8, 2026). The post quotes a16z's post from the day before, which said agents went from paying more per token than humans to paying less than a third as much.

**Why it matters**: Agent usage is growing, and falling unit prices do not mean falling total spend. These figures put token usage, spend, and GPU rental prices side by side, showing that cheaper tokens are being offset by much heavier use.

**Posts and sources**: [a16z: token prices fell, but token spend tripled](https://x.com/a16z/status/2132135972896936425)

[![a16z chart Token Spend & GPU Prices Continue To Rise: indexed to April 10 = 100%, tokens reach 1,040%, token spend 303%, and price per token falls to 29%](/images/twitter-hots/2026-12-14/10-a16z-token-spend.jpg)](https://x.com/a16z/status/2132135972896936425)
