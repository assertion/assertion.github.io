---
layout: post
title: "AI Twitter Hots · 2026-12-11"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Claude Duet, Claude Code, Qwen-SVG, Theo, tear, OpenCode, Warp, Open Factory Spec, Google AI Ultra, Codex, ChatGPT, Cursor, Ryo Lu, Vercel, Next.js
lang: en
permalink: /2026/12/11/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-11
issue: 88
item_count: 10
headline: "Claude Duet leaves research preview, Qwen-SVG generates images and sound as code, and tear is open-sourced to find bugs in simulated environments"
highlights:
  - label: "Claude Duet"
    text: "Claude Duet is out of research preview. It is a proactive agent for work that checks connected tools like email and calendar and picks up tasks without waiting to be asked. It is available in more than 150 countries for Pro, Max, Ultra, and Team, with no waitlist. Boris Cherny said he talks through his to-do list with Duet on walks, and by the time he is back Claude often has a working PR."
  - label: "Qwen-SVG"
    text: "Qwen introduced Qwen-SVG, which writes images, video, and sound as code: shapes as path, text as text, and sound as cosine coefficients decoded in the browser. Qwen called it their first take on unifying vision, language, and audio generation, all in pure code."
  - label: "tear open-sourced"
    text: "anomalyco announced that tear is open source. It runs a program in simulated environments under a wide range of conditions to find bugs, without a specialized verification language. thdxr said the OpenCode team has spent about six months having agents attack their programs under all kinds of conditions, rather than pursuing formal verification."
products: [Claude Duet, Claude Code, Qwen-SVG, Theo, tear, OpenCode, Warp, Open Factory Spec, Google AI Ultra, Codex, ChatGPT, Cursor, Vercel, Next.js]
stats:
  - value: "150+"
    caption: "Countries where Claude Duet is available after leaving research preview"
  - value: "6 months"
    caption: "How long thdxr said the OpenCode team has had agents attack programs under varied conditions"
  - value: "10"
    caption: "Discussions in this issue"
stat:
  value: "150+"
  caption: "Countries where Claude Duet is available after leaving research preview"
---

Friday's timeline was dominated by Claude Duet leaving research preview. Claude said it is a proactive agent for work: it checks connected tools like email and calendar and picks up tasks without waiting to be asked. It is available in more than 150 countries for Pro, Max, Ultra, and Team, with no waitlist. Lydia Hallie walked through how it differs from Claude Code Projects, and Boris Cherny said he talks through his to-do list with Duet on walks, and by the time he is back Claude often has a working PR.

On the product side, Qwen introduced Qwen-SVG, which writes images, video, and sound as executable code. anomalyco announced that tear is open source: it runs a program under many simulated conditions to find bugs. Warp published the Open Factory Spec, an MIT-licensed specification of the parts that make up a software factory. ChatGPT and Codex on the web and desktop got a round of interface simplifications.

On the opinion side, Theo listed things he thinks people are thinking about too much: compaction, memory systems, model routing, subagent "roles", token efficiency, and harnesses. After Google AI Ultra became usable in third-party coding tools, thdxr explained why a subscription product is hard to serve to third-party clients, and Theo said there is a big catch. thdxr also said people who are deep into agents are likely to leave macOS. MaiYangAI summarized an interview with former Cursor design lead Ryo Lu. Guillermo Rauch described harder Next.js evals that Vercel built for coding agents.

## Today's picks

## 1. Claude Duet: out of research preview, and able to start Claude Code from the same thread

Claude posted that Claude Duet is out of research preview. It is a proactive agent for work that checks connected tools like email and calendar and picks up tasks without waiting to be asked. It is available in more than 150 countries for Pro, Max, Ultra, and Team plans, with no waitlist.

The thread added that Duet completes more of the steps itself using its own computer, then hands the work back for review, instead of sending a list of steps. You can take over its browser at any time. It now asks about a third less often before starting email, calendar, and document-related work, and you can tell it once which steps it can take without asking. It is still designed to ask for approval before higher-risk actions like payments and deletions. It is on iOS, Android, Mac, and web. Enterprise plans can request private beta access through sales, and Anthropic is working to bring it to the EEA, the UK, and Switzerland next. Claude also said many early users like having a separate app for coordinating their work across Claude: you can start a project or a Claude Code session from Claude Duet, and choose what it can read and act on.

Lydia Hallie said she had seen questions about how Duet differs from Claude Code Projects, and showed how she has been using it. Boris Cherny wrote: "I talk through my to-do list with Duet on walks, and by the time I'm back Claude either has a working PR or the code is already landed and ready for me to use. From the same thread, I can start a Project or a Claude Code session, or check on one that's running on my computer."

**Why it matters**: Duet is not another chat window. It hands off the work of checking email and calendar and then acting, and it can start Claude Code from the same place. The question people actually asked in the discussion is how it divides work with Claude Code Projects.

**Posts and sources**: [Claude: Duet is out of research preview](https://x.com/claudeai/status/2131090969177334183)
[Claude: it completes more steps itself, then hands the work back](https://x.com/claudeai/status/2131090972218196100)
[Claude: start a project or Claude Code session from Duet](https://x.com/claudeai/status/2131090978971033981)
[Claude: platforms, and regions not yet included](https://x.com/claudeai/status/2131090980371575010)
[Lydia Hallie: how Duet differs from Claude Code Projects](https://x.com/lydiahallie/status/2131108642862854295)
[Boris Cherny: to-dos on a walk, a PR by the time he is back](https://x.com/bcherny/status/2131105499487887415)

[![Claude Duet promo frame: a person at a desk by a window, with the words Work has a new rhythm](/images/twitter-hots/2026-12-11/01-claude-duet.jpg)](https://x.com/claudeai/status/2131090969177334183)

---

## 2. Qwen-SVG: images, video, and sound generated as code

Qwen introduced Qwen-SVG, calling it their first take on unifying vision, language, and audio generation, all in pure code. Multimodal alignment is hard because pixels and waveforms stay implicit and hard to read. Qwen-SVG writes them as code: shapes as `<path>`, text as `<text>`, motion as transform.

Sound works the same way. Sound becomes `<cosine>` coefficients, decoded right in the browser. Qwen said the new part is that images, video, and voice now share one representation. They described it as readable, editable, and executable: from "perceptual realism" to "semantic unity", and from black-box sampling to controllable creation. They called Qwen-SVG just a starting point. The post linked a homepage, paper, GitHub, and blog.

The GitHub repository QwenLM/Qwen-SVG was created on December 8, 2026. The December 10 post is the announcement on X, not the day the repository was created.

**Why it matters**: The generated result is code you can open, edit, and run again, rather than an image or waveform that is hard to change. For people who care whether model output can go straight into an engineering workflow, this is a different representation.

**Posts and sources**: [Qwen: introducing Qwen-SVG](https://x.com/Alibaba_Qwen/status/2130971078004724007)
[Qwen-SVG blog](https://qwen.ai/blog?id=qwen-svg)
[Qwen-SVG on GitHub](https://github.com/QwenLM/Qwen-SVG)

[![Qwen-SVG graphic: Everything in Pure Code, with Vision, Language, and Audio labeled](/images/twitter-hots/2026-12-11/02-qwen-svg.jpg)](https://x.com/Alibaba_Qwen/status/2130971078004724007)

---

## 3. Theo: things people think about too much right now

Theo posted a list:

- Compaction and compaction strategies
- "Memory systems"
- Model routing
- Subagent "roles" (he called these just stupid)
- Token efficiency
- Harnesses

The post does not explain why each item is overrated. It is a judgment, not a product launch.

**Why it matters**: These words show up almost every day in discussions of coding agents. Theo put them together and said people are spending too much attention on them. It is worth checking whether the thing you are tuning is model capability, or these surrounding mechanisms.

**Posts and sources**: [Theo: Things people think about too much right now](https://x.com/theo/status/2131135651471057027)

[![Card based on Theo's post: compaction, memory systems, model routing, subagent roles, token efficiency, and harnesses](/images/twitter-hots/2026-12-11/03-theo-overthinking.jpg)](https://x.com/theo/status/2131135651471057027)

---

## 4. tear: open-sourced, running programs in simulated environments to find bugs

anomalyco posted that tear is now open source. It runs your program in simulated environments under a wide range of conditions to find bugs. That lets you verify code without specialized languages. You do not need to do much: point your agent at the tear repo and it will find your bugs.

thdxr quoted the post and said this is probably why nobody on their team has really pursued "formal verification". They instead have agents attack their programs under all kinds of conditions. They have been doing this for OpenCode for the last six months or so, and he said you can see how it has become more stable.

On GitHub, anomalyco/tear was created on December 10, 2026, the same day as the "now open source" post. The repository description is: Deterministic simulation and model-based testing. Verify your code.

**Why it matters**: One path to verifying code moves from writing a specialized specification to letting a program be attacked under many simulated conditions. The OpenCode team described it as a practice they have already used for about half a year, not only as a new repository.

**Posts and sources**: [anomalyco: tear is now open source](https://x.com/anomalyco/status/2131079724319506701)
[thdxr: why the team did not pursue formal verification](https://x.com/thdxr/status/2131080354005975241)
[GitHub: anomalyco/tear](https://github.com/anomalyco/tear)

[![Cover frame of the tear launch video: a person seated at a desk, with a flip clock and a mug](/images/twitter-hots/2026-12-11/04-tear.jpg)](https://x.com/anomalyco/status/2131079724319506701)

---

## 5. Warp: publishes the Open Factory Spec, defining software factories as code

Warp posted that it is publishing the Open Factory Spec (OFS), an open spec for defining software factories as code. The systems that build software deserve the same rigor as the software they produce. Warp is sharing the spec behind Warp Factories as a foundation. The article says the spec is published under the MIT License.

The article says there has been a lot of discussion about what constitutes a software factory, how one should be architected, and what it takes to operate one. As the industry moves toward agentic software development, Warp wants to ground that discussion in something concrete: a technical specification of the components of a software factory and how they fit together. They also hope teams can share factory architectures and components, and they published specs for common factory shapes.

The article argues that software factories should be defined declaratively and in code, so the factory itself can be versioned and changes reviewed through pull requests. The analogy is that infrastructure as code changed how infrastructure is managed, and factories as code will change how people define, operate, and improve the systems that build software.

Zach Lloyd added that over the past week there had been a lot of back and forth on X about whether software factories are good or bad, capitalist or planned economies. He said the discourse suffered because people defined "software factory" differently and talked past each other. He hopes the spec clarifies what a software factory looks like: a set of agent definitions, blueprints, runners, evals, benchmarks, and so on, geared toward helping high-performing engineering teams scale their coding agents like production systems. He also said this is just a spec. Warp Factories implements it, but he hopes others take inspiration from it or implement it themselves.

**Why it matters**: "Software factory" has been an argument word. Warp did not add another position. It published a spec people can compare against, so the discussion can return to which parts a factory actually has.

**Posts and sources**: [Warp: publishing the Open Factory Spec](https://x.com/warpdotdev/status/2131089309084029166)
[Zach Lloyd: using the spec to clarify what a software factory is](https://x.com/zachlloydtweets/status/2131090816403906643)

[![Card based on Warp's post: the Open Factory Spec, an open specification for defining software factories as code](/images/twitter-hots/2026-12-11/05-open-factory-spec.jpg)](https://x.com/warpdotdev/status/2131089309084029166)

---

## 6. Subscriptions in third-party coding tools: besides the allowance, there is inference efficiency

Yesterday's discussion centered on Google bringing the AI Ultra subscription into third-party coding agents. What continued on the timeline today is why that comes with limits.

thdxr said he wanted to lay out a balanced explanation of model labs and their subscription products being used in third-party products. He started from efficiency: providing a subscription product means efficiency, and that is the only thing that matters, namely whether you can squeeze every token out of your GPUs. From providing OpenCode Go, they allow it to be used in other products and see a huge volume of that traffic.

His reason is that there are an insane number of optimizations you can do if you optimize for a specific client. Just separating general LLM usage from agent usage gets 5x throughput on GPUs, and there are many more things after that. So it is quite challenging to provide efficient inference for third-party clients: many of them want specific behavior that deviates drastically from the primary target. It is not only a technical difference. It also changes user behavior, and the traffic patterns end up different. If they solely served OpenCode traffic, they could offer much more value.

He also said the balance is for inference providers to work with third-party clients and help them emulate the behavior of the client they optimize for. They do this with a few companies so that OpenCode behaves better when used with those subscriptions. Some third-party clients are stubborn about this, so the issue is on both sides. If you are certain you need bespoke behavior, you have to accept that you are better suited to API billing.

Theo posted that Google now lets you sign into tools like OpenCode, Hermes Agent, OpenClaw, Pi and more with a Gemini Ultra subscription. "Sadly, there's a big catch." He quoted Logan Kilpatrick's earlier note: this is a 30-day pilot, the quota for third-party harnesses is a small monthly bucket, and the most Neon for the money is still Antigravity.

Adam Holter compared the three labs: if you use OpenCode or Pi, of the big three labs only ChatGPT gives you your full plan. Google's new allowance is a 30-day pilot with very little usage, and Anthropic still does not let you use a Claude plan outside its own apps. His chart, for the $200-a-month tier at API prices, shows ChatGPT Pro 20x with the same limit in Codex and in other harnesses, marked $3,900; Google AI Ultra marked $9,600 in Antigravity, and a pilot allowance of about $200 in other harnesses until January 9; Claude Ultra marked $13,200 in Claude Code, and not allowed in other harnesses. These are his estimates, not an official comparison published by the three labs.

**Why it matters**: Yesterday the point was that a subscription can be taken outside the lab's own apps. Today's discussion adds the other side: why the third-party allowance is small, and why labs would rather optimize their own clients. Adam's chart puts the three labs side by side, but the numbers are a third party's conversion at API prices.

**Posts and sources**: [thdxr: the efficiency problem when subscription products are used in third-party clients](https://x.com/thdxr/status/2130853877905870911)
[Theo: you can sign in to third-party tools, but there is a big catch](https://x.com/theo/status/2131121564796264820)
[Adam Holter: of the big three labs, only ChatGPT gives third-party tools the full plan](https://x.com/AdamHoltererer/status/2131057681784070513)

[![Adam Holter's comparison: monthly usage, at API prices, of $200 plans inside each lab's own coding tool and in other harnesses](/images/twitter-hots/2026-12-11/06-subscription-harnesses.jpg)](https://x.com/AdamHoltererer/status/2131057681784070513)

---

## 7. thdxr: people who are deep into agents may leave macOS

thdxr posted: if you are agent pilled, it seems like you are going to eject out of macOS. It might not be immediate, but he thinks the frustration will become hard to ignore.

The post does not list which limits he means. It is a judgment.

**Why it matters**: The discussion moves from which agent is better to the operating system the agents run on. The author describes leaving macOS as a trend heavy agent users will run into, not as a product announcement.

**Posts and sources**: [thdxr: people who are agent pilled may leave macOS](https://x.com/thdxr/status/2130862724221653253)

[![Card based on thdxr's post: people who are deep into agents may leave macOS](/images/twitter-hots/2026-12-11/07-macos-agents.jpg)](https://x.com/thdxr/status/2130862724221653253)

---

## 8. Codex and ChatGPT: a round of interface simplifications on web and desktop

edbayes posted that today's release has lots of simplifications across ChatGPT and Codex on web and desktop:

- Simplified visual design and information architecture
- Recents now includes artifacts like pages and slides
- Fully customizable left sidebar
- Lots of conversation cleanup, which should feel snappier and smoother
- More memory and performance improvements

Tibo Sottiaux quoted the post and asked, "What else should we improve?"

The same day, OpenAI posted about the dot in ChatGPT: it can help you with just about anything. Nick Baumann said he loves Codex cloud, and loves taking a thread to its cruising altitude, dragging it over to his dot, and saying "please manage this thread for me, feel free to update me in slack".

**Why it matters**: What was discussed here is the interface and the recents list of Codex and ChatGPT, not the model itself. The dot shows up in a use where it watches a Codex thread that is already running.

**Posts and sources**: [edbayes: simplifications in ChatGPT and Codex on web and desktop](https://x.com/edbayes/status/2131080065643667891)
[Tibo Sottiaux: what else should we improve](https://x.com/thsottiaux/status/2131157105940038072)
[OpenAI: meet your dot in ChatGPT](https://x.com/OpenAI/status/2131102053875544569)
[Nick Baumann: handing a Codex thread to a dot](https://x.com/nickbaumann_/status/2131048162001612876)

[![ChatGPT desktop window: the left side shows New chat, Gizmos, Space, plus pinned and recent chats, and the main area says Hey, Ed. Ready to dive in?](/images/twitter-hots/2026-12-11/08-codex-chatgpt.jpg)](https://x.com/edbayes/status/2131080065643667891)

---

## 9. Cursor: former design lead Ryo Lu on leaving the company, and on people and AI switching roles

MaiYangAI posted a long write-up of an interview with former Cursor design lead Ryo Lu. The title is about Ryo Lu leaving Silicon Valley and moving to Taipei: last year he still felt he was in charge; this year the roles flipped. The interview is from INSIDE's Side Chat episode E435, published on December 7. Today's post is that write-up circulating on X, not a same-day announcement from Ryo Lu that he had left.

The write-up says he joined Cursor when the company had 20 people and left when it had 1,200, in less than two years. At the start he slept three or four hours a day, and he said he was happy then. After the company grew, he said a bunch of outsiders suddenly came in, people who wanted to build their own empires, add process, and mark out territory. He also said he wanted to put everything in with the same enthusiasm as before, but found he would be criticized and hurt, that people would cause trouble and try to push him out. "They succeeded. I left voluntarily." He said he is not someone who likes politics; he just wants to make things.

He left before Cursor was acquired. His words were that he got out before it was truly integrated. He later moved to Taipei. The article opens with him saying: last year he still felt he was leading everything; this year he felt the roles had flipped, and the AI is the one in charge, while you serve it.

**Why it matters**: This is not a Cursor product update. It is a design lead looking back at what changed as the company grew quickly, and at how he sees the relationship between people and AI. The interview itself is the December 7 episode; it entered this timeline today.

**Posts and sources**: [MaiYangAI: write-up of Ryo Lu's interview about leaving Cursor](https://x.com/MaiYangAI/status/2131013201617915928)
[MaiYangAI: the long-form interview notes](https://x.com/MaiYangAI/status/2131011000468185203)

[![Card based on MaiYangAI's write-up: former Cursor design lead Ryo Lu on leaving the company, and on people and AI switching roles](/images/twitter-hots/2026-12-11/09-ryo-lu.jpg)](https://x.com/MaiYangAI/status/2131013201617915928)

---

## 10. Vercel: evaluating coding models on harder Next.js tasks

Guillermo Rauch posted that they made much harder, stealth Next.js evals with harborframework, which powers Terminal-Bench. The tasks are based on the hardest internal problems they have solved in Vercel codebases, like subtle edge cases that led to product defects.

He said the data confirms the vibes: Fable is the smartest model by capability, and Neon is the best price-performance, most effective model you can get today. But models still have a long way to go. Their job has shifted from "DX engineering" to "eval engineering", to get agents to perform as well as they can.

The chart is pass rate vs. cost: first-attempt pass rate on Next.js 16.5.1, plotted against mean model cost per trial. Fable 5.2 has the highest pass rate, around 50%, at a mean cost near $6. Neon is around 30%, at a cost of a bit over $3. Sol, Opus 5.5, and Astra are lower. Luna and Haiku 5.5 are marked at a 0% pass rate.

**Why it matters**: The eval tasks come from edge cases that caused defects in real codebases, and the tasks are not public. The comparison is first-attempt pass rate against cost, not a single leaderboard score. The conclusion is the author's reading of their own eval.

**Posts and sources**: [Guillermo Rauch: harder Next.js evals](https://x.com/rauchg/status/2131082259918938388)

[![Vercel's Next.js eval chart: first-attempt pass rate against mean cost per trial, labeling Fable 5.2, Neon, Sol, Opus 5.5, and Astra](/images/twitter-hots/2026-12-11/10-nextjs-evals.jpg)](https://x.com/rauchg/status/2131082259918938388)
