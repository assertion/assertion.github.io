---
layout: post
title: "AI Twitter Hots · 2026-12-03"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Grok Build, Cursor, OpenAI, GPT-6 Astra, Sol 6.2, SpaceX, Claude, AWS AI Factories, Amazon Bedrock, Dots, ChatGPT, Agent Management Science, Rex, Gestalt, Devin, AgentRun, T3 Code, Antigravity
lang: en
permalink: /2026/12/03/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-03
issue: 80
item_count: 10
headline: "OpenAI models return to Grok Build, Claude and OpenAI go on-prem, and Dots land on Plus and in the EU"
highlights:
  - label: "Grok Build"
    text: "OpenAI and SpaceX reached a new agreement that keeps OpenAI models in Grok Build (formerly Cursor) and expands Astra access to more developers and businesses. Grok Build said the full GPT 6 family, including Astra and Sol 6.2, is now available, and that it will keep supporting third-party models."
  - label: "AWS AI Factories"
    text: "AWS said enterprises can run Anthropic's Claude and OpenAI models through Amazon Bedrock inside their own data centers via AI Factories. AWS builds and operates the dedicated infrastructure, inference stays within the customer's security perimeter, and availability varies by geography."
  - label: "Dots"
    text: "OpenAI said Dots is now included in Plus, Pro, Business, and Enterprise plans worldwide, including the EU, the UK, Iceland, Norway, Switzerland, and Liechtenstein. Sam Altman added that the ChatGPT app also received a redesign he likes much better."
products: [Grok Build, Cursor, OpenAI, GPT-6 Astra, GPT-6 Sol, SpaceX, Claude, Anthropic, AWS AI Factories, Amazon Bedrock, Dots, ChatGPT, Agent Management Science, Rex, Gestalt, Devin, AWS Transform, AgentRun, T3 Code, Antigravity]
stats:
  - value: "35% → 78%"
    caption: "The authors' figure: after changing how agents were organized, a GPT-6.1 Sol swarm's solve rate on the hardest ArXivMath problems"
  - value: "100,000+"
    caption: "Daily active testers for Rex, according to Mitchell Hashimoto"
  - value: "USD 1 million"
    caption: "The partner-credit pool AgentRun Cloud announced at launch"
stat:
  value: "35% → 78%"
  caption: "The authors' figure: after changing how agents were organized, a GPT-6.1 Sol swarm's solve rate on the hardest ArXivMath problems"
---

Thursday's timeline was dominated by one story: OpenAI's models are back in Grok Build. In an update to an August statement, OpenAI said it had reached a new agreement with SpaceX that keeps the models in the coding tool formerly known as Cursor, and that it will expand Astra access to more developers and businesses. The agreement also adds stronger protections around how the models and their outputs can be used. Grok Build said the same day that the full GPT 6 family is now available, including Astra and Sol 6.2, and that it will keep supporting third-party models. AWS also put Claude and OpenAI models into customers' own data centers, and Dots opened up to Plus users and the EU.

## Today's highlights

- **Grok Build**: OpenAI and SpaceX reached a new agreement that brings the GPT 6 family, including Astra and Sol 6.2, back to the coding tool formerly known as Cursor.
- **AWS AI Factories**: Claude and OpenAI models can run through Amazon Bedrock in a customer's own data center, with AWS building and operating the infrastructure.
- **Dots**: Now included in Plus and higher plans worldwide, including the EU; the ChatGPT app was redesigned at the same time.

## 1. OpenAI models return to Grok Build (formerly Cursor)

OpenAI posted that its teams and SpaceX's have reached a new agreement that brings OpenAI models, including Astra, to @Build (formerly Cursor). The post added that the two sides have made important technical progress, which will allow the models to remain available in a tool developers use every day.

The fuller wording is in an update to OpenAI's August statement. The December 2 update says the new agreement keeps OpenAI models available in Grok Build (formerly Cursor) and will expand access to Astra models to more developers and businesses. It also puts stronger protections around how the models and their outputs can be used, alongside improvements and ongoing investments OpenAI has made in its own safeguards.

To see why this is being read as a return, you have to look at the earlier updates on the same page. On August 28, OpenAI notified SpaceX that it intended to wind down the contract that provided OpenAI models to Cursor, with a proposed shutoff date of November 12. The stated reason was that, based on its experience with Elon Musk's companies, OpenAI could not be confident SpaceX would use the technology within its terms of service. On November 12, it temporarily extended Cursor's access and said it would provide further updates. The December 2 agreement walks that shutoff plan back.

Grok Build posted the same news: OpenAI models are now available in the product, including the entire GPT 6 family (Astra, Sol 6.2). It also said it is committed to supporting a variety of third-party models so users can choose. Grok Build CEO Michael Truell reposted the official announcement. lauren, from the Grok Bot team, put it more bluntly: "we are so back."

**Why it matters**: This is not a routine model listing. After SpaceX acquired Cursor, OpenAI moved to cut off access, then delayed the cutoff, and has now brought the models back under a new agreement that explicitly tightens protections around how outputs can be used. If you still use the tool, OpenAI models, including Astra, are again a realistic option. The financial terms were not disclosed in the public materials.

**Posts and sources**: [OpenAI: a new agreement with SpaceX brings models to Grok Build](https://x.com/OpenAI/status/2128275305320399293) · [Grok Build: the GPT 6 family is now available](https://x.com/build/status/2128274521883054094) · [lauren: we are so back](https://x.com/poteto/status/2128278962803798400) · [OpenAI statement update: Our decision on Cursor following its acquisition by SpaceX](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/)

[![Grok Build official video still: OpenAI models, including the GPT 6 family, are now available](/images/twitter-hots/2026-12-03/01-grok-build.jpg)](https://x.com/build/status/2128274521883054094)

---

## 2. Claude and OpenAI models can run in a customer's own data center

The Claude account said Claude is now available on premises through AWS AI Factories in approved geographies. Organizations can run Claude in their own data centers, so prompts and outputs stay there, while AWS builds and runs the infrastructure. A follow-up post added that new Claude models will be available as they launch in AWS Regions, with availability varying by geography.

Anthropic's write-up is more specific. Customers provide data-center space, power, and cooling, and AWS builds and operates a dedicated deployment to the same security and operational standards as any AWS Region. Claude is served through Amazon Bedrock inside the AI Factory, with inference running entirely on AI infrastructure in the customer's data center. The article frames the offering for regulated and sovereign workloads, and says customers can use Claude Opus, Sonnet, and Haiku, while access to Claude Fable models varies by geography. Enterprise Frontier Safeguards, in public beta, will also be available. The path to get started is to contact your Anthropic account team. A footnote states that Amazon is an investor in Anthropic.

OpenAI posted on the same theme: customers can now run its models inside their own data centers with AWS AI Factories through Amazon Bedrock. AWS builds and operates the dedicated infrastructure, inference stays within the customer's security perimeter, and teams can use the same Amazon Bedrock APIs they use in AWS Regions. Greg Brockman, quoting the announcement, said on-prem deployments of the models are now supported in partnership with AWS.

AWS's December 2 What's New item puts both labs in one place. AWS AI Factories now offer Claude from Anthropic and models from OpenAI through Amazon Bedrock, with inference running in customers' own data centers, for workloads with strict security, regulatory, and data-sovereignty requirements. The AWS Nitro System provides zero operator access for AWS Trainium and NVIDIA GPUs, with restrictions designed to prevent anyone, including AWS operators and model providers, from accessing sensitive customer data. Model availability varies by geography.

**Why it matters**: Until now, using a frontier model usually meant either running inference in the cloud or running a smaller model in your own facility. AWS is offering a third path: the data center stays yours, AWS builds and operates the machines, and the API is still Bedrock. For teams in finance, law, semiconductors, or government that cannot send prompts outside a boundary, this is worth a serious look. It is not "download the weights and run them yourself." Geography, configuration, and pricing all have to be confirmed with AWS, or with Anthropic or OpenAI.

**Posts and sources**: [Claude: on premises via AWS AI Factories](https://x.com/claudeai/status/2128280613883162826) · [Claude: new models will follow AWS Region launches](https://x.com/claudeai/status/2128280617129275698) · [OpenAI: models can run in a customer's data center](https://x.com/OpenAI/status/2128193948124619259) · [Anthropic: Run Claude on premises via AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) · [AWS What's New: AI Factories bring frontier models to customer data centers](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/)

[![Official Claude artwork: running Claude in a customer data center through AWS AI Factories](/images/twitter-hots/2026-12-03/02-ai-factories.jpg)](https://x.com/claudeai/status/2128280613883162826)

---

## 3. Dots comes to Plus and the EU, and the ChatGPT app is redesigned

OpenAI posted that Dots is now included in Plus, Pro, Business, and Enterprise plans worldwide, including the EU, the UK, Iceland, Norway, Switzerland, and Liechtenstein, and that the change is rolling out in ChatGPT. The official blog is more precise about plan names: Dots is coming to ChatGPT Plus worldwide and expanding across the European Economic Area, the UK, and Switzerland. It is now available globally on Plus, Pro, Business Standard, and Business Premium, and is enabled by default on ChatGPT Enterprise.

The blog describes dots as remarkably capable, proactive personal assistants. They can take on ongoing responsibilities, get things done your way, and look for ways to help before you ask. Examples include watching bills, starting a price-match refund when a recent purchase drops in price, looking for apartments that match a budget, and, at work, flagging a bug before a launch or keeping a sales pipeline moving. Sam Altman, quoting the announcement, said Dots came to Plus and to the EU, and that the ChatGPT app also got a redesign he likes much better.

**Why it matters**: Dots is no longer a higher-tier or region-limited feature. Plus users and users in the EU can now use it inside ChatGPT. It is closer to an assistant that keeps watch over ongoing work than to a one-shot chat box. Which apps it can actually reach, and how much it will do on its own, still depends on the permissions you have already granted and on your own settings.

**Posts and sources**: [OpenAI: Dots is included in Plus, Pro, Business, and Enterprise, including the EU](https://x.com/OpenAI/status/2128136924430991456) · [Sam Altman: Dots comes to Plus and the EU, plus a ChatGPT app redesign](https://x.com/sama/status/2128248766792618217) · [Official blog: Bringing dots to more people in ChatGPT](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/)

[![OpenAI official video still: Dots is coming to more ChatGPT plans](/images/twitter-hots/2026-12-03/03-dots.jpg)](https://x.com/OpenAI/status/2128136924430991456)

---

## 4. Agent Management Science: applying management research to agent swarms

Weiyan Shi of Northeastern University posted that human management science can also multiply the performance of AI agents. In one example, simple changes to how agents were organized more than doubled a GPT-6.1 Sol swarm's solve rate on frontier math problems, from 35% to 78%. The work is introduced as Agent Management Science, in a thread.

The accompanying blog, written by a Northeastern and Stanford team and dated December 1, 2026, circulated widely on X today. It defines AMS as the study of how to organize and oversee one or more AI agents to achieve specific goals. Drawing on management literature, the authors designed a mathematical prover that, they say, more than doubles GPT-6.1 Sol's success rate on the hardest ArXivMath problems. They also argue that ideas such as groupthink, contingency theory, and superstitious learning show up in agents as well. These figures are the authors' own results, not an independent reproduction.

elvis recommended the thread on the timeline, arguing that management is becoming a scaling axis for agent teams and swarms, not just a stronger underlying model.

**Why it matters**: Plenty of people already split coding, research, or problem-solving across multiple agents, but the system design is often still trial and error. This work treats organization itself as a measurable variable and puts a striking pair of numbers on it. If you run agent swarms, it is worth reading what they actually changed, rather than remembering only 35% and 78%.

**Posts and sources**: [Weiyan Shi: introducing Agent Management Science](https://x.com/shi_weiyan/status/2128217977581355515) · [Weiyan Shi: management as a new scaling axis for agents](https://x.com/shi_weiyan/status/2128217990088843540) · [elvis: pay attention to agent management as a scaling axis](https://x.com/omarsar0/status/2128235639829045605) · [Blog: The New Science of Managing Agents](https://agent-sciences.org/blog/ams)

[![Weiyan Shi's graphic: Agent Management Science and the effect of organization on solve rate](/images/twitter-hots/2026-12-03/04-ams.jpg)](https://x.com/shi_weiyan/status/2128217990088843540)

---

## 5. Rex: more than 100,000 daily testers, and a different architecture from tmux

Mitchell Hashimoto wrote a long post about how Rex differs from traditional terminal multiplexers. He said he posted an earlier explainer video before there were any testers, and that Rex now has more than 100,000 daily active testers, which he takes as evidence that the model works and is better.

He has described Rex as a multiplexer for all work, not just terminals, but this post focuses on the terminal case. tmux, zellij, and screen, he writes, share the same underlying design: a split between terminal, transport, and multiplexer, and a screen-diff approach that renders only the viewport to the user. He calls that an architectural dead end. Rex merges terminal, transport, and multiplexer (SSH is still optional as a transport), ships the full pty stream to clients, and expects those clients to run full terminal emulators.

The differences he lists follow from that choice. Clients can do native scrolling, text selection, and desynced scrolling, so different clients can be in different places. Rex can see what you are doing across terminals and, in poor network conditions, prioritize traffic for the focused one. And because there is no terminal nesting, you do not need complicated leader keys; Cmd/Ctrl-T can just open a tab. He is explicit that this is all self-hosted, and that no data leaves your devices. The post includes two architecture diagrams, which he says were drawn with AI, though the information is his.

**Why it matters**: Terminal multiplexers are usually treated as a settled category. What Hashimoto is arguing for is not a new theme or a new shortcut, but a different set of low-level trade-offs, backed by his own claim of more than 100,000 daily testers. The figure is the author's. If you already live in tmux, or you are building a terminal environment for coding agents, this is a write-up you can put next to an architecture diagram, not a changelog.

**Posts and sources**: [Mitchell Hashimoto: how Rex differs from traditional multiplexers](https://x.com/mitchellh/status/2128264539456278960)

[![Mitchell Hashimoto's diagrams: Rex versus a traditional terminal multiplexer](/images/twitter-hots/2026-12-03/05-rex.jpg)](https://x.com/mitchellh/status/2128264539456278960)

---

## 6. Gestalt: a design model that then directs coding models

Ben South (@bnj) introduced Gestalt as a new design model built around creativity rather than coding. It works by thinking through a design, exploring, and then directing teams of coding models to build its vision. The results, he wrote, speak for themselves. For the next 12 hours after the post, Gestalt would design ideas live in the comments. Garry Tan, quoting the launch, called it a new SOTA design model.

This is not a big-company release, and there is no public leaderboard we can check. "SOTA" is the quoter's phrase, not an independent ranking. What is interesting is the split of labor: a design model does the judging and exploration, and coding models do the implementation.

**Why it matters**: Many products still drop a code-writing model straight onto interface work, mixing design and implementation in a single conversation. Gestalt treats design as a step that comes before coding, then uses coding models to execute. If you already use coding agents to produce pages or apps, this is a working method you can compare against. Whether it is actually better than current models depends on the work it produces, not on the slogan.

**Posts and sources**: [Ben South: introducing Gestalt](https://x.com/bnj/status/2128237377483350340) · [Garry Tan: a new SOTA design model](https://x.com/garrytan/status/2128241906740310464)

[![Ben South introduces Gestalt, a design model that then directs coding models](/images/twitter-hots/2026-12-03/06-gestalt.jpg)](https://x.com/bnj/status/2128237377483350340)

---

## 7. Devin gets a GPU, and arrives in AWS Transform

Cognition announced that Devin's cloud VMs now have GPUs. The official blog, dated December 2, says teams can use NVIDIA T4s directly in Devin Cloud for graphics, game development, machine learning, or scientific work, with more GPU support coming later. Each GPU VM gets a real T4 to itself, not an emulated or shared card, via PCI passthrough. Until now, Devin's cloud VMs lacked hardware-accelerated graphics outside of Macs, so playtesting graphics-heavy apps often meant bringing your own hardware through Devin Outposts.

To show the new capability, Cognition is also offering a program for indie game developers: apply to receive more than USD 9,000 in Devin credits, or up to USD 65,000 if the game is growing fast. The official post names Unity, Unreal Engine, and Godot.

The same day, Cognition introduced Devin in AWS Transform. AWS Transform modernizes legacy code; Devin then takes on the work of getting it running in production on AWS, with engineers reviewing changes and deciding what ships. The blog says you can start a Devin session right from the job chat in the AWS Transform console. Devin reads the transformation report and the updated code, proposes next steps, edits code, runs tests, and opens pull requests; review and merge stay with the engineer. To use it, you need an AWS account enabled for AWS Transform custom agents, a Devin subscription with the target repositories connected, and a subscription to Devin for AWS Transform in AWS Marketplace.

**Why it matters**: A coding agent that can compile but cannot see the screen will stall on the last mile of games and graphics work. Giving Devin's cloud sessions a dedicated T4 is meant to close the write-run-look-fix loop. The AWS Transform launch puts the same agent into an enterprise modernization pipeline, while leaving release decisions with engineers. The credit amounts are official program figures; eligibility and whether the offer is still open should be checked on the site.

**Posts and sources**: [Cognition: Devin just got a GPU](https://x.com/cognition/status/2128179682491486613) · [Cognition: Devin in AWS Transform](https://x.com/cognition/status/2128278587392262504) · [Official blog: Devin Gets a GPU](https://devin.ai/blog/devin-gets-a-gpu) · [Official blog: Devin in AWS Transform](https://devin.ai/blog/devin-in-aws-transform)

[![Cognition official video still: Devin's cloud VMs now support GPUs](/images/twitter-hots/2026-12-03/07-devin.jpg)](https://x.com/cognition/status/2128179682491486613)

---

## 8. AgentRun Cloud launches, with partner credits

AJ Asver (@_aj) announced that AgentRun Cloud is launching today. He called it an open platform for agents, and said partners including OpenAI, Daytona, fal, Firecrawl, Render, Groundbox, Agent37, Monid, Orgo, and Particle are putting up USD 1 million in credits.

The product pitch is a choice at three layers. For the harness, you can run agents on Codex, Claude, Pi, Cursor, OpenCode, and Goose runtimes, with more coming. For the model, you are not locked to one provider, and you can switch to a smarter or cheaper model without rebuilding the agent. For compute, there are many sandbox, GPU, and phone options, and changing the stack is a config change. The platform handles orchestration, scaling, optimization, self-improvement, evals, and durable execution. You can self-host, or use AgentRun Cloud, which the post says comes with models, compute, and tool providers out of the box, with no API keys or integrations to set up. Garry Tan quoted the launch, arguing that labs and hyperscalers want to lock you into their models and ecosystems, and that an open platform is how you maximize intelligence per unit of cost.

**Why it matters**: Lock-in for coding agents often happens in the harness, the model, and the sandbox. AgentRun treats all three as swappable configuration, and is using partner credits to lower the cost of a first try. The USD 1 million figure is the official pool, not an amount each person receives. How much any one account can claim, which offers are already gone, and how long credits last should be checked on the claim page.

**Posts and sources**: [AJ Asver: AgentRun Cloud is launching](https://x.com/_aj/status/2128189133357007234) · [AgentRun](https://agentrun.ai)

[![AJ Asver's video still announcing the AgentRun Cloud launch](/images/twitter-hots/2026-12-03/08-agentrun.jpg)](https://x.com/_aj/status/2128189133357007234)

---

## 9. Theo: T3 Code will restore Antigravity usage information

Theo posted that T3 Code would get usage limits for Antigravity back by end of day. The post he quoted was about "agy usage": the same quota check as `agy -p "/usage"`, with less typing, and with `--json` support.

This is not a feature-launch note. It is a response to a break in how T3 Code shows or checks Antigravity usage. Yesterday's digest already covered Google's updated Antigravity terms, and the question of whether a ban could spill into a full Google account; those are not new today. When Theo posted, the timeline he gave was "by end of day." We have not separately confirmed a later post that the change had already shipped.

**Why it matters**: If you reach Antigravity through T3 Code, remaining quota is something you look at every day. While the terms-and-bans discussion is still in the air, putting the usage check back at least reduces the uncertainty of not knowing whether you can still run. What actually landed should be checked in T3 Code later in the day.

**Posts and sources**: [Theo: Antigravity usage limits will be back in T3 Code by end of day](https://x.com/theo/status/2128227347086373020) · [Shengzhe: agy usage quota check](https://x.com/shengzheyao/status/2128026842334384137)

[![Theo says T3 Code will restore Antigravity usage information by end of day](/images/twitter-hots/2026-12-03/09-t3-usage.jpg)](https://x.com/theo/status/2128227347086373020)

---

## 10. Baoyu: stop "reading" code as the review

Baoyu (@dotey) wrote a long note on his current practice: he has already stopped asking AI to review code, because merely "looking at" the code does not help much. Before coding agents, he reviewed fairly carefully. He would start with the problem, think about how he would implement it, then compare that with the other person's approach. He later found that a lot of code that looked fine still broke once it reached a test environment, because some problems only show up when the software actually runs.

He is especially skeptical of reviews that have no runtime, including GitHub Copilot-style review: they tend to raise minor nits, and the main results are wasted tokens and back-and-forth. The reviews he actually wants come in two kinds. One clearly points out a design problem. The other can demonstrate a code problem, especially in cases that unit and integration tests do not cover well.

His current process splits the work. For a relatively complex feature, he first has the agent write a design document, reads it himself, and, if needed, asks another model to check the overall direction; simple features can skip this step. After the feature is implemented, he does not ask an agent to review the code. He starts a new session, gives it the original feature description and design document, and asks it to accept the change by actually running it locally with Computer Use or Browser Use, and to provide screenshots, a recording, or a report as evidence. If it finds a problem, it can optionally fix it. For changes that touch security or cost, he still does a more careful code review. In short, traditional code review has been split into a design review and a results check.

**Why it matters**: Once agents start writing large amounts of code, whether to keep "a human reads the diff, or another model reads the diff" becomes a concrete process question. Baoyu's answer is clear: review the design first, then verify the result, and do that verification in an environment that can actually run the software. It is a personal practice you can compare against, not a policy to copy into every repository, and he himself carves out security and cost changes as exceptions.

**Posts and sources**: [Baoyu: stop using AI to "read" code as the review](https://x.com/dotey/status/2128204210994925990)

[![Baoyu on replacing traditional AI code review with a design review and a runtime acceptance check](/images/twitter-hots/2026-12-03/10-dotey-review.jpg)](https://x.com/dotey/status/2128204210994925990)
