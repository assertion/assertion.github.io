---
layout: post
title: "AI Twitter Hots · 2026-12-17"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Shopify, PR velocity, incidents, Replit, Cline, acquisition, Cognition, Zellic, V12, Devin Security, Codex, Approve for me, auto-review, Antigravity, TTFT, Grok Build, Windows VM, Linear, bug fix cycle time, Arena API, Qoder, Ultimate
lang: en
permalink: /2026/12/17/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-17
issue: 94
item_count: 10
headline: "Shopify shares a chart of rising PR velocity and falling serious incident rates; Replit acquires Cline; Cognition acquires Zellic and V12"
highlights:
  - label: "Shopify chart"
    text: "Shopify's Jean-Michel Lemieux shared a chart: orange is the number of PRs merged per week at Shopify, and blue is serious incidents per 10k PRs. PR counts rose sharply while the serious incident rate fell to a very low level. Theo quoted the chart saying \"Agents write better code than humans\"; josevalim pointed out that splitting every PR in two would halve the rate."
  - label: "Replit acquires Cline"
    text: "Replit announced that it has acquired the open-source coding agent Cline, calling it Replit's largest acquisition to date. Cline stays open source under Apache 2.0, and the entire team joins Replit. Cline's announcement says new account sign-ups are closed as of December 16."
  - label: "Cognition acquires Zellic and V12"
    text: "Cognition announced that it is acquiring the security research firm Zellic and its autonomous security system V12, saying these capabilities will power Devin Security, including Devin Red Teaming. It is Cognition's second cybersecurity acquisition in two months."
products: [Shopify, Replit, Cline, Cognition, Devin, Codex, Antigravity, Grok Build, Linear, Arena, Qoder]
stats:
  - value: "8.5%"
    caption: "Reduction in mean time to first token (TTFT) for every model call on Antigravity"
  - value: "8h"
    caption: "Bug fix cycle time Linear says it has reached, down over the past year"
  - value: "10"
    caption: "Discussions covered in this issue"
stat:
  value: "8.5%"
  caption: "Reduction in mean time to first token (TTFT) for every model call on Antigravity"
---

On Thursday's timeline, the most-discussed item was a chart from Shopify. Shopify's Jean-Michel Lemieux shared how the number of PRs merged per week at Shopify and the number of serious incidents per 10k PRs have changed: PR counts rose sharply while the serious incident rate fell to a very low level. Theo quoted the chart saying "Agents write better code than humans", and others pointed out that this rate can be affected by how PRs are split.

Acquisitions were another thread. Replit announced that it has acquired the open-source coding agent Cline, calling it Replit's largest acquisition to date; Cline stays open source under Apache 2.0. Cognition announced that it is acquiring the security research firm Zellic and its autonomous security system V12 for Devin Security.

On product updates, the Codex desktop app made "Approve for me" the default approval setting; the Antigravity team said that by compressing requests by close to 2x, mean time to first token for every model call fell by 8.5%; Grok Build Cloud Agents now support Windows VMs; and Antigravity also described researchers using Gemini models in Antigravity to run parallel agent swarms for science. Linear's karrisaarinen said that over the past year Linear's bug fix cycle time went from 5 days to 8 hours. Arena released the Arena API, which lets developers use frontier models from different companies in their favorite harness. Qoder announced a limited-time offer on its Ultimate tier.

## Today's picks

## 1. Shopify: PR velocity up, serious incident rate down

Shopify's Jean-Michel Lemieux posted: Orange is PR velocity at @ShopifyEng. Blue is incidents per 10k PRs. I've spent 35 years in software dreaming of this graph. The attached chart is titled "Bad + worst incidents per 10,000 merged PRs, 4-week rolling"; the orange dotted line is merged PRs per week (in thousands), and the blue solid line is bad and worst incidents per 10k merged PRs. In the chart, the orange line rises from around 20,000 per week a year earlier to a peak above 70,000, while the blue line falls from above 3 at its highest to around 0.05 in November.

The post was later reposted and quoted many times. tobi reposted it, and rough__sea quoted it with a single word: "slop". Theo quoted it saying: Agents write better code than humans.

Others questioned the metric. josevalim said it was good that Shopify released a graph showing an incidents metric instead of the "number of reverted PRs"; but incidents per 10k PRs can still be misleading, because, for example, splitting every PR in two halves the rate without changing anything meaningful. He said he would love to see the absolute number of incidents plotted alongside the normalized rate, since there appear to be periods where the rate decreased while the absolute number of incidents increased. Theo replied to josevalim that he trusts Shopify eng not to be intentionally misleading, and that it is pretty well established that agents make the average PR bigger, not smaller. Other replies argued that incidents falling while PR counts rose also reflects the review, testing, and release processes Shopify built around its agents.

**Why it matters**: The chart puts "AI lets teams write more" and "does writing more lead to more incidents" on the same graph, with real data from a large engineering team. The discussion also reminds readers that a rate normalized per PR depends on how PRs are split, so it is worth looking at the absolute number of incidents alongside such charts.

**Posts and sources**: [jmwind: Shopify's PR velocity and incidents per 10k PRs](https://x.com/jmwind/status/2133007274528379291)
[tobi reposting jmwind's chart](https://x.com/tobi/status/2133026138892935574)
[rough__sea: quoting with "slop"](https://x.com/rough__sea/status/2133035292596826470)
[josevalim: incidents per 10k PRs can be misleading](https://x.com/josevalim/status/2133075314771218900)
[Theo: Agents write better code than humans](https://x.com/theo/status/2133366951640784949)
[Theo replying to josevalim](https://x.com/theo/status/2133372734604464229)

[![Shopify chart: orange dotted line is merged PRs per week (thousands), blue solid line is bad and worst incidents per 10k merged PRs (4-week rolling); PR counts rise while the incident rate falls](/images/twitter-hots/2026-12-17/01-shopify-pr-velocity-incidents.jpg)](https://x.com/jmwind/status/2133007274528379291)

---

## 2. Replit acquires the open-source coding agent Cline

Replit President and Head of AI pirroh posted: Replit has acquired @cline, our largest acquisition to date. The post says the open-source coding agent built by sdrzn and the Cline team has over 15M downloads and 100K+ daily active users; pairing Replit Cloud Agents with Cline's on-premises and local model support gives enterprises control over where their agents run and which models power them. It adds that Cline stays open source under Apache 2.0 and the entire team joins Replit that day.

Replit's official account posted that teams at 86% of the Fortune 500 build on Replit, and over 100K developers use Cline daily; together they give enterprises cloud and on-prem agent deployments with proprietary or open-weight models. Cline's official account posted: Cline is joining Replit! Replit CEO amasad quoted the acquisition post saying he always admired what the Cline team built, that they were one of the first to show the world what coding agents could do, and did it all in the open; Replit has been focused on bringing software development to everyone in the enterprise, and with Cline, professional developers come into the same workspace.

Cline's announcement page explains what changes for existing users: as of December 16, 2026, new account sign-ups are closed; subscriptions for users of Cline provider and ClinePass will not auto-renew next month; existing credits and subscriptions remain available for the next 30 days, until January 15, 2027; and ClinePass users will receive a 1 month free Replit Pro coupon. The Information reported that Replit acquired Cline for a price close to its last valuation of $110 million.

**Why it matters**: Cline is one of the most widely used open-source coding agents, and this acquisition brings its team into Replit while keeping the open-source license. For enterprises, the posts emphasize control over where agents run and which models they use; for users of Cline's hosted services, the closed sign-ups and the credit usage deadline in the announcement are changes to keep in mind.

**Posts and sources**: [pirroh: Replit acquires Cline](https://x.com/pirroh/status/2133232238393503949)
[Replit: largest acquisition to date](https://x.com/Replit/status/2133233042080883161)
[Cline: Cline is joining Replit](https://x.com/cline/status/2133233184523551197)
[amasad: welcoming the Cline team to Replit](https://x.com/amasad/status/2133238550019653859)
[The Information: price close to a $110 million valuation](https://x.com/theinformation/status/2133230833615937997)

[![Image from Replit's Cline acquisition post: Replit and Cline team members posing in an office, with the Replit | CLINE logo below](/images/twitter-hots/2026-12-17/02-replit-acquires-cline.jpg)](https://x.com/Replit/status/2133233042080883161)

---

## 3. Cognition acquires security research firm Zellic and autonomous security system V12

Cognition posted: Cognition is acquiring Zellic and V12. We're bringing together the world's best competitive hackers to secure every company's software. The attached video looks back at how the Zellic team started out in CTF competitions.

Cognition's blog says that for the next 6-12 months, the most urgent threat every company will face is cybersecurity, and that they are preparing for a world where swarms of malicious agents are constantly attacking every single endpoint and system. The blog describes Zellic as a security research firm built by top competitive hackers, which has worked in crypto for the last five years; V12 grew out of Zellic's DARPA AI Cyber Challenge research and is now one of the strongest autonomous vulnerability research agents. It lists some of Zellic and V12's results, such as finding a Telegram remote code execution less than 24 hours after in-message apps launched, and a critical bug found fully autonomously by an AI agent that won a $2.5M bounty. The blog says these capabilities will power Devin Security, including Devin Red Teaming.

Cognition co-founder walden_yan quoted the announcement saying the team at Zellic is basically the Cognition team but for security, and that it made so much sense. According to The Block and others, Cognition did not disclose the terms; several outlets described it as Cognition's second cybersecurity acquisition in two months.

**Why it matters**: Cognition, the maker of Devin, has now acquired security companies in succession, extending its focus to defense with agents. The blog states the reason directly: as agents become able to find and exploit vulnerabilities on their own, defenders need the same capabilities.

**Posts and sources**: [Cognition: acquiring Zellic and V12](https://x.com/cognition/status/2133261022601544130)
[Cognition: link to the blog post](https://x.com/cognition/status/2133261024610701383)
[walden_yan: Zellic is the Cognition team but for security](https://x.com/walden_yan/status/2133261884975620393)
[jeffwang: announcing Cognition's acquisition of Zellic and V12](https://x.com/jeffwang/status/2133265857598091355)

[![Frame from Cognition's acquisition video: several contestants wearing medals posing together, captioned "They started a CTF team."](/images/twitter-hots/2026-12-17/03-cognition-zellic-v12.jpg)](https://x.com/cognition/status/2133261022601544130)

---

## 4. Codex: "Approve for me" becomes the default approval setting in the desktop app

OpenAI Developers posted: Starting today, "Approve for me" is the default approval setting in the Codex desktop app. The post says that if you or your ChatGPT Business or Enterprise admin already chose an approval setting, it won't change, and that auto-review doesn't count against usage limits when you sign in with ChatGPT.

embirico of the Codex team quoted the post: small but big codex news: auto-review is now the default approval setting. you don't have to think about it! He also noted that these tokens are not charged. The OpenAI article he linked explains that auto-review uses a separate agent to approve or deny actions that cross the sandbox boundary, sitting between Default mode, which requires frequent human approval, and Full Access mode, which removes oversight.

**Why it matters**: The approval setting decides how often Codex interrupts the user before running commands. With "Approve for me" as the default, users who have not changed the setting manually will have boundary-crossing actions reviewed by another agent, which changes the default experience in the Codex desktop app.

**Posts and sources**: [OpenAI Developers: "Approve for me" is the default approval setting](https://x.com/OpenAIDevs/status/2133268232807358505)
[embirico: auto-review is now the default approval setting](https://x.com/embirico/status/2133269926370849019)

[![Card based on the OpenAI Developers post: "Approve for me" is the default approval setting in the Codex desktop app, users who already chose a setting are unaffected, and auto-review doesn't count against usage limits](/images/twitter-hots/2026-12-17/04-codex-approve-for-me-default.jpg)](https://x.com/OpenAIDevs/status/2133268232807358505)

---

## 5. Antigravity: mean time to first token reduced by 8.5%

_mohansolo posted: We've cut down mean time to first token (TTFT) for every model call on Antigravity by 8.5% by compressing requests by close to 2x. Should be an even bigger win depending on internet connection. He added that the team is continually improving performance on the app.

This is another performance-related update for Antigravity recently. The day before, Antigravity announced support for Google Workspace accounts and fixed excessive background disk writes.

**Why it matters**: Time to first token determines how long users wait after sending a request before the model starts responding. This improvement comes from compressing requests, and may be more noticeable for users on slower connections.

**Posts and sources**: [_mohansolo: Antigravity mean time to first token reduced by 8.5%](https://x.com/_mohansolo/status/2133040332355125715)

[![Card based on _mohansolo's post: by compressing requests by close to 2x, mean time to first token for every model call on Antigravity was cut by 8.5%](/images/twitter-hots/2026-12-17/05-antigravity-ttft.jpg)](https://x.com/_mohansolo/status/2133040332355125715)

---

## 6. Grok Build: Cloud Agents support Windows VMs

Grok Build's official account posted: Grok Build now supports Windows VMs: run Cloud Agents to compile, test, and verify .NET Framework and desktop apps. The post says a number of enterprise updates shipped at the same time, so Cloud Agents can work in more environments and scale securely across an organization.

Follow-up posts listed new controls for security and admin teams: HTTP secrets, which keep credentials hidden from agents; custom RBAC roles for granular permissions; and declarative environments, which define setup as code. Another post mentioned management features such as a Project API, team base configuration, and incremental builds. In the demo video, a Cloud Agent adds a review and approval flow to a .NET Framework app called ClaimDesk, then runs and checks the app on a Windows desktop. ericzakariasson and milichab reposted or quoted the update.

**Why it matters**: Many enterprise .NET Framework and desktop apps can only be compiled and run on Windows. With Windows VM support for Cloud Agents, these projects can also be handed to cloud agents to compile, test, and verify.

**Posts and sources**: [Grok Build: Cloud Agents support Windows VMs](https://x.com/build/status/2133265886790451230)
[Grok Build: new controls for security and admin teams](https://x.com/build/status/2133265888111702139)
[Grok Build: new ways to manage Cloud Agents at scale](https://x.com/build/status/2133265889986486682)
[ericzakariasson: now supported in cloud agents](https://x.com/ericzakariasson/status/2133266359207502019)
[milichab: Windows products, integrations, and testing made easier](https://x.com/milichab/status/2133277994752016688)

[![Frame from the Grok Build demo video: the .NET Framework app ClaimDesk running on a Windows desktop, showing a claims list and risk scores](/images/twitter-hots/2026-12-17/06-grok-build-windows-vms.jpg)](https://x.com/build/status/2133265886790451230)

---

## 7. Antigravity: researchers run parallel agent swarms with Gemini for science

Antigravity posted: Researchers are using Gemini models in Antigravity to run parallel agent swarms across physics, biology, and scientific computing. The post lists several examples: multi-agent swarms building custom evolutionary alignments for unmodified AlphaFold 3 across challenging protein targets, lifting accuracy scores; agents speeding up 9 of the 10 most-cited open-source simulation engines (63 merged PRs, up to 54% faster); and researchers partnering with Gemini in Antigravity to design and wet-lab test 800+ enzymes, and helping formally verify a passive 3D quantum memory proof.

**Why it matters**: These cases show coding agents used in research: not writing business code, but optimizing simulation software, improving inputs to protein structure prediction, or assisting formal proofs. The post gives concrete figures such as the number of merged PRs and speedups.

**Posts and sources**: [Antigravity: researchers run parallel agent swarms with Gemini](https://x.com/antigravity/status/2133353958206845109)

[![Card based on Antigravity's post: researchers using Gemini models in Antigravity to run parallel agent swarms, including AlphaFold 3 alignments and speeding up open-source simulation engines](/images/twitter-hots/2026-12-17/07-antigravity-research-swarms.jpg)](https://x.com/antigravity/status/2133353958206845109)

---

## 8. Linear: bug fix cycle time down from 5 days to 8 hours

Linear CEO karrisaarinen posted: The past year, @linear bug fix cycle time has gone from 5 days to 8 hours. 97% improvement. He described the flow: a customer reports a bug, it goes to Linear Triage, then an Autofix Automation hands it to Linear Code, which investigates and writes a fix; the Linear Review agent reviews and handles the PR; and finally a human verifies and merges. He said it now takes hours to go from a customer problem to a fix.

The attached image is a bar chart of completion time by quarter, from 12 days in Q1 2025 to 8 hours in Q4 2026.

**Why it matters**: The post breaks a team's internal bug fix process into triage, autofix, agent review, and human merge, and gives before-and-after numbers a year apart. For teams that want to plug agents into defect handling, it is an example to compare against.

**Posts and sources**: [karrisaarinen: Linear bug fix cycle time from 5 days to 8 hours](https://x.com/karrisaarinen/status/2133235521438761323)

[![Linear completion time bar chart: falling quarter by quarter from 12 days in Q1 2025 to 8 hours in Q4 2026](/images/twitter-hots/2026-12-17/08-linear-bug-fix-cycle-time.jpg)](https://x.com/karrisaarinen/status/2133235521438761323)

---

## 9. Arena releases the Arena API: any frontier model in your favorite harness

Arena posted: Introducing the Arena API: one place to use any frontier model in your favorite harness, including Claude Opus 5.5, GPT-6.3 Astra, Gemini 4 Neon, Muse Ember, DeepSeek, and more with no markup. The post says Arena has been a multi-model platform from day one, built to run and measure every frontier model on real-world tasks; that infrastructure now serves millions of users and processes trillions of tokens to power its products and the coding agents it uses internally every day. With the Arena API, developers can power their agents with the latest frontier models, switch between them, and track usage and spend across models in one place.

**Why it matters**: Teams that use several coding agents often manage accounts and bills from different model providers separately. The Arena API offers a single entry point that lets developers switch between models from different providers inside the harness they already use.

**Posts and sources**: [Arena: introducing the Arena API](https://x.com/arena/status/2133271793297404005)

[![Arena API promotional image: the Arena logo next to "API", with "Any model in any harness" below](/images/twitter-hots/2026-12-17/09-arena-api.jpg)](https://x.com/arena/status/2133271793297404005)

---

## 10. Qoder: limited-time offer on the Ultimate tier

Qoder's official account posted: Ultimate tier: Limited-time free and 60% off. The post says that from December 16 through December 21 at 23:59 (UTC+8), Qoder Global offers the following: paid individual subscribers (Pro, Pro+, and Ultra, excluding Lite) get limited-time free usage of the Ultimate tier; and all individual users continue to receive a discount during the promotion (the post labels it 60% discount, 0.8×).

**Why it matters**: This is a limited-time Qoder promotion for individual users, and paid individual subscribers can try the Ultimate tier for free during the promotion. The promotion ends on December 21.

**Posts and sources**: [Qoder: limited-time offer on the Ultimate tier](https://x.com/qoder_ai_ide/status/2133145967067300331)

[![Qoder promotion poster: Go Ultimate, Limited-Time Free & 60% Off, with the Ultimate tier marked FREE](/images/twitter-hots/2026-12-17/10-qoder-ultimate-promo.jpg)](https://x.com/qoder_ai_ide/status/2133145967067300331)
