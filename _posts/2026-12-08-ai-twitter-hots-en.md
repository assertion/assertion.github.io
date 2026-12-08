---
layout: post
title: "AI Twitter Hots · 2026-12-08"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, software factory, Agent Harness Engineering, Grok Bot, Grok Build, Devin Red Teaming, T3 Code, Rex, Qoder, MiniMax M4, kumomado, Reflection, Beam 2
lang: en
permalink: /2026/12/08/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-08
issue: 85
item_count: 10
headline: "poteto turns software factory into a concrete technique list, Devin ships Red Teaming, and Grok Build goes multiplayer by default"
highlights:
  - label: "After software factory"
    text: "Cursor's Lauren Tan (poteto) said the term software factory has been diffused into a meaningless weasel word. She shared a concrete technique list covering codebase shape, static analysis, testing, formal methods, runtime checks, and the feedback loop that makes those usable by agents. The best factories, she wrote, are the ones you build yourself in code you own."
  - label: "Devin Red Teaming"
    text: "Cognition launched Devin Red Teaming: a swarm of agents that simulates attacks on live systems you authorize, proves findings with video reproductions, and opens PRs to fix them. It is available in Devin Security, with $100M+ in free scans through January. Customer anecdotes such as Pylon's 0 false positives are vendor and customer claims, not an independent audit."
  - label: "Grok Build multiplayer"
    text: "Grok Build agents are now multiplayer by default. Tag @Build in Slack, Teams, Linear, Jira, or GitHub, and teammates can steer the same agent while it works. Agents on shared surfaces run as a team-owned service account, while each message still uses the sender's own auth and billing. poteto added that they rewrote all of Cursor in one multiplayer project, 3–10x faster across multiple metrics."
products: [Grok Bot, Grok Build, Devin, Devin Security, T3 Code, Rex, Qoder, MiniMax M4, MiMo, kumomado, Reflection, Beam 2, Agent Harness Engineering]
stats:
  - value: "7051"
    caption: "Bookmarks on poteto's post that turns software factory into a concrete technique list"
  - value: "$100M+"
    caption: "Free-scan commitment Cognition announced for Devin Red Teaming through January (vendor statement)"
  - value: "839B"
    caption: "Total parameters Reflection reported for Beam 2 pretraining; 39B active"
stat:
  value: "7051"
  caption: "Bookmarks on poteto's post that turns software factory into a concrete technique list"
---

Tuesday's timeline mixed engineering method with security and collaboration products. Cursor's Lauren Tan broke "software factory" into a technique list you can put in your own codebase; Andrew Ng launched an Agent Harness Engineering short course. On the product side, Grok Bot can edit Pages from comments, and Grok Build became multiplayer by default; Cognition brought Devin Red Teaming into Devin Security. On models and indie tools, Qoder offered five free days of MiniMax M4, and Reflection said Beam 2 pretraining is complete.

## Today's picks

## 1. poteto: stop saying software factory; put deterministic techniques in the codebase

Lauren Tan (poteto) wrote what she called the last thing she will say about "software factory": the term has been so semantically diffused that it has become a meaningless weasel word. She hopes the term dies off and wants people to talk about concrete techniques that improve outcomes with agents. From her AI Engineer talk she extracted a list organized around codebase shape, static analysis, testing, formal methods, runtime checks, and the feedback loop (CI gates, hermetic builds, sandboxes, evals). Only a thin slice should remain as rules, skills, or human code review, and those still need to be evaluated. Her closing point: the best "factories" are the ones you build and design yourself with your own code.

She later attached a meme in the "Always Has Been" format: "wait 'software factory' is just good software engineering?" This continues the previous day's debate about how to define the term, but today's post is different: instead of arguing labels, she published an actionable checklist.

**Why it matters**: When the factory label starts spinning empty, this list pulls the discussion back to things engineers can implement. It is an engineering stance, not a benchmark result.

**Posts and sources**: [poteto: technique list instead of "software factory"](https://x.com/poteto/status/2130046873268334977)
[poteto: Always Has Been meme](https://x.com/poteto/status/2130048297712636033)

[![poteto's meme: wait 'software factory' is just good software engineering?](/images/twitter-hots/2026-12-08/01-poteto-factory.jpg)](https://x.com/poteto/status/2130048297712636033)

---

## 2. Andrew Ng launches Agent Harness Engineering, with a Practice Build environment

Andrew Ng announced the short course "Agent Harness Engineering," covering the basics of building an agent harness. The new Practice Build environment lets you prompt a coding agent to build a harness, while a separate AI guide watches, suggests, and cheers your progress. He framed it as a new way to practice AI Engineering skills.

This is a course launch, not a production-harness version release. The screenshot shows a side-by-side Guide (AI Andrew) and Coding Agent interface. Treat it as learning material, not proof that one harness design has become an industry standard.

**Why it matters**: Amid product updates, this treats the harness itself as a skill you can practice. If you are moving from using agents to building harnesses, it is closer to hands-on work than another model announcement.

**Posts and sources**: [Andrew Ng: Agent Harness Engineering](https://x.com/AndrewYNg/status/2130005290460541181)

[![Andrew Ng's Practice Build environment for Agent Harness Engineering](/images/twitter-hots/2026-12-08/02-agent-harness.jpg)](https://x.com/AndrewYNg/status/2130005290460541181)

---

## 3. Grok Bot: edit Pages from comments, and pull live data from connected apps

The official Grok Bot account said users can now comment on any part of a report, memo, or dashboard, and Bot makes the change. Pages can also pull live data from connected apps, so they stay up to date every time you open them. The account said the feature is rolling out to all users. In the same window, related posts noted that the changelog now covers iPhone and Android apps.

This is a product capability update, not a third-party evaluation. It pushes documents and dashboards from static artifacts toward a work surface you can rewrite by comment and that can stay connected to data sources.

**Why it matters**: For people already using Grok Bot as a daily workbench, editing Pages by comment is closer to collaboration than starting another chat. Live data decides whether those pages can be live dashboards rather than screenshot-style reports.

**Posts and sources**: [Grok Bot: edit Pages from comments, with live data](https://x.com/bot/status/2130059351486570836)

[![Card summarizing Grok Bot's Pages update: edit from comments and pull live data from connected apps](/images/twitter-hots/2026-12-08/03-grok-bot-pages.jpg)](https://x.com/bot/status/2130059351486570836)

---

## 4. Grok Build goes multiplayer by default; poteto says they rewrote Cursor in one multiplayer project

Grok Build announced that agents are now multiplayer by default. Tag @Build in Slack, Microsoft Teams, Linear, Jira, or GitHub, and teammates can steer the same agent while it works. It replies right away, posts live progress, and asks the right person for permission in the thread. The official thread added that agents on shared surfaces run as a team-owned service account, so no one's personal secrets or files attach to the VM; each message still uses the sender's own auth, PR and commit credit, and billing. Existing setups do not need a reinstall: mention @Build instead of Cursor.

Cursor's poteto quoted the announcement and added that multiplayer agents are one of the best features in both Grok Bot and Grok Build. She said they rewrote all of Cursor in a single multiplayer project, with 28 people in one chat over 69 days, and made it 3–10x faster across multiple metrics. That is a participant's account, not a public benchmark.

**Why it matters**: This moves cloud agents from personal sessions onto a shared team surface, and it spells out the auth and billing boundary. Combined with poteto's rewrite story, it explains why multiplayer is being discussed as one answer to Mythical Man-Month communication overhead.

**Posts and sources**: [Grok Build: multiplayer by default](https://x.com/build/status/2130018821020987417)
[Grok Build: team service account and sender auth](https://x.com/build/status/2130018832937038272)
[poteto: multiplayer rewrite of Cursor](https://x.com/poteto/status/2130034239722971458)

[![Grok Build demo of tagging @Build in a shared thread](/images/twitter-hots/2026-12-08/04-grok-build-multiplayer.jpg)](https://x.com/build/status/2130018821020987417)

---

## 5. Devin Red Teaming: an agent swarm that attacks live systems, proves findings, and opens fix PRs

Cognition introduced Devin Red Teaming: a swarm of agents that simulates unauthenticated, authenticated, and internal attackers against systems you authorize, proves every vulnerability with a video reproduction mapped to files in your codebase, and opens PRs to fix them. It is available in Devin Security. Through January, Cognition is offering $100M+ in free scans. The company also cited trials at Pylon, Parallel, and Gumloop, and said Pylon reported 0 false positives—vendor and customer claims, not an independent audit.

A full-page Devin ad in The Wall Street Journal used the line "We'd rather not see you in tomorrow's paper."

**Why it matters**: This extends Devin from a coding agent into continuous red-teaming of a real attack surface. Read the credit offer and the 0-false-positive claim as vendor statements; the actionable part is the authorize → prove → fix loop.

**Posts and sources**: [Cognition: Introducing Devin Red Teaming](https://x.com/cognition/status/2129981625538576856)
[Cognition: how it works](https://x.com/cognition/status/2129981630974480859)
[Cognition: customer trials and 0 false positives claim](https://x.com/cognition/status/2129981633893970014)

[![Devin Red Teaming full-page ad in The Wall Street Journal](/images/twitter-hots/2026-12-08/05-devin-red-teaming.jpg)](https://x.com/cognition/status/2129981625538576856)

---

## 6. T3 Code: GitHub stars pass Bitcoin, while review-driven scope creep shows up again

Theo posted a screenshot saying T3 Code now has more GitHub stars than Bitcoin. In the same window he listed what currently sucks about T3 Code: no built-in computer use, no built-in Chrome control, onboarding, and lack of thread grouping. Another post warned that a change went from about 800 lines to about 61,000 lines and ran for more than two days without him noticing; he quoted an earlier case where using gpt-6.2-sol as a reviewer with Gemini 4 Neon turned a 400-line hotkey change into 5,000 lines of slop.

Star comparisons and line-count blowups are phenomena the author showed, not proof of product maturity. They are a hot-and-cold contrast on the same product line: community heat is rising, while long unattended agent review can still explode scope.

**Why it matters**: The T3 Code thread gives both a heat signal and a failure mode. If you use multi-model review, this is a field sample that review is not the same as quality.

**Posts and sources**: [Theo: T3 Code stars pass Bitcoin](https://x.com/theo/status/2130094366421377326)
[Theo: what still sucks about T3 Code](https://x.com/theo/status/2130029602651426821)
[Theo: 800 lines ballooned to 61,000](https://x.com/theo/status/2130066901783236650)

[![Theo's screenshot comparing GitHub stars for bitcoin/bitcoin and pingdotgg/t3code](/images/twitter-hots/2026-12-08/06-t3-code.jpg)](https://x.com/theo/status/2130094366421377326)

---

## 7. Rex Server: stronger Lua in the next version, and MDM policies to disable sensitive features

Mitchell Hashimoto previewed the next version of Rex Server: Lua scripting gets new capabilities and cleaner ergonomics. The remote session execution API creates a minimized terminal block in the target session, on purpose, so automated (especially agentic) interactions remain visible to humans. Later he said administrators on all supported systems can apply policy to fully disable the more security-sensitive features of Rex, compatible with MDM tools such as Jamf and Intune. He wrote that this is not in reaction to known vulnerabilities; the team has been fuzzing Rex, has had informal external audits, and is meeting vendors this week about a formal VDP and a formal external audit.

These are roadmap previews, not shipped release notes. Visible execution and the ability to turn off sensitive surfaces are the differences he is emphasizing versus black-box remote agents.

**Why it matters**: When agents run on enterprise endpoints, being able to see and disable them often matters more than another model toggle. These posts spell out Rex's security boundary in concrete terms.

**Posts and sources**: [Mitchell Hashimoto: Rex Lua and remote session execution](https://x.com/mitchellh/status/2130050786050908635)
[Mitchell Hashimoto: MDM policy can disable sensitive features](https://x.com/mitchellh/status/2130075599268134983)

[![Mitchell Hashimoto's screenshot of upcoming Lua scripting in Rex Server](/images/twitter-hots/2026-12-08/07-rex-server.jpg)](https://x.com/mitchellh/status/2130050786050908635)

---

## 8. Qoder: five free days of MiniMax M4, and MiMo-V2.6-Pro lands

Qoder announced that MiniMax M4 is free on Qoder for five days (December 8–12, UTC+8), with a daily free quota for new sign-ups and subscribers, and invited people to try it on UI, 3D, games, and Code to Video. Earlier the same account said Xiaomi MiMo-V2.6-Pro is now on Qoder at 0.1x credits, with 1M context and 128K output, and can read text, images, video, and audio.

This is platform-side model access and a promotion, not a new first-party model launch from MiniMax or Xiaomi. Daily quota resets make it a short trial window.

**Why it matters**: For people already on Qoder, this is a low-cost window to try M4 and MiMo. For anyone watching how Chinese models are distributed inside IDEs, it shows how multimodal access and credit pricing are packaged.

**Posts and sources**: [Qoder: MiniMax M4 free for five days](https://x.com/qoder_ai_ide/status/2129979020150517912)
[Qoder: MiMo-V2.6-Pro is now available](https://x.com/qoder_ai_ide/status/2129792784181973334)

[![Qoder and Xiaomi MiMo partnership graphic: MiMo-V2.6-Pro is now on Qoder and Qoder CN](/images/twitter-hots/2026-12-08/08-qoder-m4.jpg)](https://x.com/qoder_ai_ide/status/2129979020150517912)

---

## 9. kumomado: bring agents' cloud browsers onto your iPhone

Tulading (@turingou) launched kumomado, described as the 25th product of the year: it gathers cloud browsers from agents such as Claude Code, Codex, and Grok Bot onto an iPhone, and syncs login state. When a human needs to take over, the page uses a mobile layout, your own keyboard, and Face ID / 1Password autofill. A "use my network" option can route the cloud browser through the iPhone so sites see your network rather than a datacenter, which helps with CAPTCHAs. Agents without a cloud can open a temporary cloud browser billed by the minute. Pricing: three-day free trial, then a $9.99 one-time purchase with no subscription.

This is an indie product launch, not a big-lab feature. It targets a specific pain: scattered agent browsers, and a tiny remote-desktop pointer that is hard to hit on a phone.

**Why it matters**: Once work has moved into cloud agents, human takeover often stalls on browser login and verification. kumomado moves that takeover surface to the phone.

**Posts and sources**: [Tulading: launching kumomado](https://x.com/turingou/status/2129760842099065297)
[Tulading: passkey support](https://x.com/turingou/status/2129768391095550245)

[![kumomado demo thumbnail: taking over agent cloud browsers on iPhone](/images/twitter-hots/2026-12-08/09-kumomado.jpg)](https://x.com/turingou/status/2129760842099065297)

---

## 10. Reflection: Beam 2 pretraining complete — 839B total, 39B active

Reflection AI said pretraining for Beam 2 is complete: an 839B-parameter MoE with 39B active parameters, trained on 30.7T tokens. The company said that on held-out perplexity, the pretrained base outperforms Beam Base with a 2x compute-efficiency gain, and outperforms every other open-weight base model they evaluated. The same thread described private held-out sets, architecture changes such as four residual streams with pinned L2 norms, and training reliability: goodput rose from 76.9% to 92.4% on their GB300 cluster with zero rollbacks; an agent built on their open-source harness Mirror diagnosed 160 of 195 job stops. Midtraining and post-training are still underway.

All of these figures are the vendor's own evaluations and cluster logs, not an independent leaderboard. They also warned that contamination and formatting can easily skew cross-lab rankings.

**Why it matters**: This is not another chat-model shelf drop; it publishes pretraining results together with evaluation method and training reliability. Treat it as source material for open-weight base-model discussion, not as a reason to swap production models on its own.

**Posts and sources**: [Reflection: Beam 2 pretraining complete](https://x.com/reflection_ai/status/2130038467321380880)
[Reflection: held-out evaluation notes](https://x.com/reflection_ai/status/2130038475814785373)
[Reflection: training reliability and Mirror agent](https://x.com/reflection_ai/status/2130038492776509712)

[![Reflection image announcing Beam 2 pretraining completion](/images/twitter-hots/2026-12-08/10-beam-2.jpg)](https://x.com/reflection_ai/status/2130038467321380880)
