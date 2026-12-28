---
layout: post
title: "AI Twitter Hots · 2026-12-28"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, OpenAI, Codex, Tibo, Grok Bot, Grok Build, Elon Musk, OpenCode, blood, Dax, Pi, Pi Roam, pi-roam-voice, Mario Zechner, T3 Code, T3 Connect, Theo, Google Antigravity, Varun Mohan, Perplexity, DeepSeek Flash, Amazon Ergo, Perplexity Computer, Mistral, Mistral 5 Nano, antirez, PR velocity, Muse, Ramp, DHH, Apple Accessibility
lang: en
permalink: /2026/12/28/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-28
issue: 105
item_count: 10
headline: "Codex holiday resets stress-test OpenAI's GPU fleet as Grok Bot links up with Grok Build; blood web framework & local Pi voice ship while antirez praises Mistral 5 Nano"
highlights:
  - label: "Holiday compute runs hot as multi-model orchestration goes mainstream"
    text: "OpenAI Codex rolled out back-to-back holiday usage resets with Tibo noting the holidays are putting their GPU fleet to the test; Elon Musk spotlighted Grok Bot driving Grok Build for multi-model parallel builds and testing, while Perplexity made DeepSeek Flash and Amazon Ergo free inside its desktop app and CLI through Jan 31."
  - label: "Coding away from the desk: mobile voice, GPU-free local speech, and mobile-first approvals"
    text: "OpenCode co-founder Dax voice-prompted a 100% blood web framework rewrite of the blood website during a road trip, Mario Zechner demoed the GPU-free local pi-roam-voice plugin alongside computer-use and browser plugins, and Google Antigravity shared the design behind its Android/iOS app."
  - label: "Engineering realism and real-world agent boundaries take center stage"
    text: "Theo pushed back on PR-churn criticism by pointing out 45%+ of T3 Code's weekly fixes target real multi-platform edge cases, while @poteto and Tim Sweeney framed quality-preserving acceleration as the real race; meanwhile Mistral 5 Nano drew rave reviews from antirez alongside a November sandbox security disclosure, and DHH showed Muse filing its own expenses in Ramp."
products: [OpenAI, Codex, Grok Bot, Grok Build, OpenCode, blood, Pi Roam, T3 Code, Google Antigravity, Perplexity, DeepSeek Flash, Amazon Ergo, Mistral 5 Nano, Muse]
stats:
  - value: "45%+"
    caption: "Share of T3 Code's past 7 days of bug fixes addressing real multi-platform and multi-harness edge cases"
  - value: "$1,000"
    caption: "Perplexity holiday credits grant for Mac/Windows App and CLI paying users (on top of free DeepSeek Flash & Amazon Ergo through Jan 31)"
  - value: "<100B"
    caption: "Parameter class where Redis creator antirez called Mistral 5 Nano preview the best model he has ever tested"
stat:
  value: "45%+"
  caption: "Share of T3 Code's past 7 days of bug fixes addressing real multi-platform and multi-harness edge cases"
---

Monday's X timeline shows just how relentlessly developers are building through the holidays: **OpenAI Codex**'s GPU fleet is being stress-tested by holiday traffic, while **Grok Bot + Grok Build**, **OpenCode / blood**, **Pi Roam**, and **Google Antigravity** are turning multi-model orchestration and away-from-desk mobile/voice workflows into everyday practice. On the model and engineering front, **Perplexity** waived orchestrator token fees for **DeepSeek Flash** and **Amazon Ergo**, **Mistral 5 Nano** won strong local-AI praise on the same day a November sandbox security incident surfaced, and builders debated PR acceleration alongside agents controlling Apple devices and corporate expense workflows.

---

## 1. OpenAI Codex Keeps Holiday Usage Resets Rolling as Tibo Says Traffic Is Stress-Testing the GPU Fleet

After unblocking a delayed Plus usage reset, **OpenAI Codex** lead **Tibo (@thsottiaux)** followed through on another holiday-wide quota reset at 4pm PST, posting that "something was pressed" and would take 10–15 minutes to roll out globally.

Even more telling was his candid remark on infrastructure load: "The holidays is putting our GPU fleet to the test. Didn't expect you all to have so much to do." Replies quickly turned into a global developer check-in, with builders noting that holiday breaks have become prime time for kicking off ambitious refactors and side projects via coding agents.

**Why it matters**: Back-to-back holiday resets paired with heavy GPU load show that agentic coding demand is flattening out traditional holiday lulls into sustained, always-on inference pressure—and labs are using holiday quota grants to lock in daily developer habits.

**Original posts & links**: [Tibo: Plus reset completed and next holiday reset scheduled for 4pm PST](https://x.com/thsottiaux/status/2136995950824673692)
[Tibo: Holiday demand is putting OpenAI's GPU fleet to the test](https://x.com/thsottiaux/status/2137032230476333092)
[Tibo: 4pm PST reset button pressed, rolling out in 10–15 minutes](https://x.com/thsottiaux/status/2137338978378641753)

[![Tibo announcing another Codex holiday reset and GPU fleet load](/images/twitter-hots/2026-12-28/01-codex-holiday-resets.jpg)](https://x.com/thsottiaux/status/2137338978378641753)

---

## 2. Elon Musk Spotlights Grok Bot Using Grok Build for Parallel Multi-Model Orchestration and Self-Testing

**Elon Musk** amplified entrepreneur **Adeo Ressi**'s hands-on review with a concise headline: **"Grok @Bot can use Grok Build."**

In the quoted post, Adeo Ressi broke down why the pairing reshaped his workflow: Grok Bot manages the entire build-and-host pipeline end to end, spinning up parallel coding agents using any model—letting you build with one model, test with another, and even have Grok Bot directly use the app it just built to verify everything works.

**Why it matters**: A clean two-tier architecture is crystallizing: a persistent personal bot owns intent, end-to-end verification, and delivery, while cloud build agents handle repositories and parallel cross-model execution—mitigating any single model's blind spots through specialization.

**Original posts & links**: [Elon Musk: Grok Bot can use Grok Build](https://x.com/elonmusk/status/2137246492700094800)
[Adeo Ressi: Hands-on with Grok Bot + Grok Build parallel multi-model workflows](https://x.com/adeoressi/status/2137229408713019408)

[![Elon Musk highlighting Grok Bot and Grok Build integration](/images/twitter-hots/2026-12-28/02-grok-bot-build.jpg)](https://x.com/elonmusk/status/2137246492700094800)

---

## 3. OpenCode Co-Founder Ports the blood Website to a 100% blood Web Framework via Mobile Voice Prompts

Following up on his vertical-integration push for **blood**, **OpenCode** co-founder **Dax (@thdxr)** shipped a concrete showcase: porting the blood website to the team's new **blood** web framework. The site is **100% blood with zero user-written JavaScript**, generating static HTML, SSR, and hydrating islands—including 3D graphics and audio synthesis directly inside blood, with no React and no `"use client"` directives.

Equally striking was how he built it: Dax reflected on spending his entire career tied to a desk, only to find himself just as effective from his phone—voice-prompting the rewrite of the blood website onto the new framework during a drive across Florida. In another post, he noted that his favorite part of launching open-source projects is watching a few contributors get obsessed with the codebase and eventually join the team.

**Why it matters**: Coding agents are both lowering the barrier for tiny teams to tackle ambitious zero-JS full-stack frameworks and unchaining real engineering work from the physical desk via phone-based voice prompting.

**Original posts & links**: [Dax: Porting the blood website to the 100% blood web framework (no user JS, built-in 3D & audio)](https://x.com/thdxr/status/2137296405991436303)
[Dax: Voice-prompting the blood website rewrite from his phone while driving across Florida](https://x.com/thdxr/status/2137281748132405646)
[Dax: Open-source launches attract obsessed contributors who become future teammates](https://x.com/thdxr/status/2137189531661344925)

[![Dax on porting the blood website to the 100% blood web framework](/images/twitter-hots/2026-12-28/03-blood-web-framework.jpg)](https://x.com/thdxr/status/2137296405991436303)

---

## 4. Pi "Slopmas" Keeps Shipping: GPU-Free Local `pi-roam-voice` and Three-Plugin Live Demos

**Pi** creator **Mario Zechner (@badlogicgames)** continued his "Merry Slopmas" holiday drop with Part 2 and Part 3, spotlighting and demoing **`pi-roam-voice`** (repository created Dec 21, now showcased with full walkthrough videos). The entire speech-to-speech pipeline runs **locally with no GPU required**: audio is captured and noise-canceled in the browser/PWA, sent to a connected machine where **Parakeet** transcribes it live, and **Supertonic** synthesizes the agent's spoken responses at multiple times real-time speed.

In Part 3, he demoed all three Pi Roam plugins together—**`pi-roam-voice`**, background Windows/Mac GUI control **`pi-roam-computer-use`**, and **`pi-roam-browser`** (which can temporarily copy your Chrome profile to work with logged-in pages)—plus installing and hot-reloading plugins simply by asking Pi Roam. He also shared a community Android APK (`pi-roam-termux-mobile`) for running Pi Roam directly on a phone, noting that official built-in versions of these holiday plugins are planned for the new year.

**Why it matters**: Combining GPU-free local voice, multi-machine background computer use, session-aware browser automation, and natural-language plugin hot-reloading sketches out what an open-source personal agent remote control looks like in practice.

**Original posts & links**: [Mario Zechner: Slopmas Part 2 — pi-roam-voice local GPU-free speech-to-speech plugin](https://x.com/badlogicgames/status/2137266977248878616)
[Mario Zechner: Slopmas Part 3 — Voice, Computer Use, and Browser plugins in action](https://x.com/badlogicgames/status/2137314298531660021)
[Mario Zechner: Community Android APK for running Pi Roam directly on phones](https://x.com/badlogicgames/status/2137301238601703597)

[![Pi Roam local speech-to-speech plugin pi-roam-voice demo thumbnail](/images/twitter-hots/2026-12-28/04-pi-roam-voice.jpg)](https://x.com/badlogicgames/status/2137266977248878616)

---

## 5. T3 Code Multi-Platform Complexity Debate: 45%+ Edge-Case Fixes and a Fast T3 Connect Recovery

After a critic dismissed high PR volume in AI coding tools as "fixing regressions introduced by prior PRs," **T3 Code** founder **Theo (@theo)** fired back with the product's actual support matrix: **5 operating systems**, **11 localizations**, **half a dozen Git providers**, **over a dozen agent harnesses**, and clients spanning desktop, web, React Native, Nitro, iPadOS, and foldables such as iPhone Duo.

Theo noted that **at least 45%** of T3 Code's bug fixes over the past 7 days addressed specific edge cases from the huge variety of real-world setups—arguing that projects like Linux also fix thousands of bugs constantly and teams should take pride in users pushing software to its edges. Later that evening, **T3 Connect** hit an outage, which Theo acknowledged immediately and brought fully back online roughly 15 minutes later.

**Why it matters**: Once a multi-harness coding client moves beyond early-adopter prototypes into broad cross-platform distribution, the real engineering grind shifts from calling model APIs to long-tail platform compatibility and service reliability.

**Original posts & links**: [Theo: Pushing back on PR-churn criticism with T3 Code's cross-platform matrix and 45%+ edge-case fixes](https://x.com/theo/status/2137001973396238527)
[Theo: T3 Connect outage alert](https://x.com/theo/status/2137315621289574614)
[Theo: T3 Connect fully restored](https://x.com/theo/status/2137321548688085500)

[![Theo responding on T3 Code multi-platform complexity and bug fixes](/images/twitter-hots/2026-12-28/05-t3-code-complexity.jpg)](https://x.com/theo/status/2137001973396238527)

---

## 6. Google Antigravity Opens Up Its Mobile App Design as Varun Mohan Questions F500 Agent Procurement

**Google Antigravity** released a behind-the-scenes walkthrough of its Android and iOS mobile app design. Built around the premise that developers shouldn't stay chained to a desk just to unblock a long-running agent, the app features a quiet Home view with a **Needs You** filter, a single switcher for paired local machines and remote cloud environments, one-handed approvals positioned above the composer, inline plan comments and code diffs, and adaptive side-by-side layouts for foldables and tablets.

On the same day, Antigravity lead **Varun Mohan (@_mohansolo)** asked Fortune 500 engineers a blunt question: what enterprise AI agent products are they buying for software engineering, and how are those products actually better than running a CLI like AGY CLI inside a VM with a swarm of agents?

**Why it matters**: Antigravity's "Needs You filter + one-handed approval + inline diffs" sets a crisp UX template for supervising async coding agents on mobile, while Mohan's question goes straight to the heart of 2027 enterprise AI tooling debates: heavyweight suites versus VM-isolated CLI swarms.

**Original posts & links**: [Google Antigravity: Behind the scenes on designing the Android & iOS mobile app](https://x.com/antigravity/status/2137356588222460088)
[Varun Mohan: Asking F500 engineers how enterprise AI agent products beat a CLI swarm in a VM](https://x.com/_mohansolo/status/2137301538158874675)

[![Google Antigravity mobile app design walkthrough thumbnail](/images/twitter-hots/2026-12-28/06-antigravity-mobile.jpg)](https://x.com/antigravity/status/2137356588222460088)

---

## 7. Perplexity Makes DeepSeek Flash and Amazon Ergo Free on Usage-Based Pricing in Desktop App & CLI

**Perplexity** CEO **Aravind Srinivas (@AravSrinivas)** announced that, by popular demand, **DeepSeek Flash** and **Amazon Ergo** are now **free on usage-based pricing** inside the Perplexity Mac/Windows App and CLI for paying subscribers through **January 31**. The promotion stacks on top of Perplexity's **$1,000 holiday credits grant**, meaning users pay zero token fees when selecting those open-weight models as their orchestrator model.

He also highlighted Shane Parrish's fully searchable Warren Buffett and Charlie Munger archive (`advantageousdivergence.com`), built with **Perplexity Computer**, reinforcing Perplexity's push into end-to-end research and web publishing workflows.

**Why it matters**: Zero-cost open-weight orchestrator models paired with frontier models for harder sub-tasks are rapidly becoming a go-to pricing strategy for coding agents aiming to cut token bills and retain heavy CLI users.

**Original posts & links**: [Aravind Srinivas: DeepSeek Flash and Amazon Ergo free in Perplexity Mac/Windows App and CLI through Jan 31](https://x.com/AravSrinivas/status/2137298142605578241)
[Aravind Srinivas: Highlighting Shane Parrish's Buffett & Munger archive built with Perplexity Computer](https://x.com/AravSrinivas/status/2137283393364934711)

[![Aravind Srinivas announcing free DeepSeek Flash and Amazon Ergo on Perplexity](/images/twitter-hots/2026-12-28/07-perplexity-open-models.jpg)](https://x.com/AravSrinivas/status/2137298142605578241)

---

## 8. Redis Creator Praises Mistral 5 Nano Preview as Mistral Discloses a November Sandbox Security Incident

Redis creator **antirez (@antirez)** had high praise for **Mistral 5 Nano**: even as an unfinished training preview, he called it the **best `<100B` model he has ever tested**, putting it in "another league compared to Qwen4 35B" and closer in feel to larger Flash models despite being much smaller—a milestone he expects will matter enormously for local AI.

On the very same day, Bloomberg cited an AFP report that **Mistral AI** suffered a "security incident" in November impacting some of its sandboxes—a sharp reminder of the operational security stakes around hosted agent execution environments even as model quality surges.

**Why it matters**: Sub-100B open models closing in on cloud Flash quality dramatically expand what local coding assistants and offline routers can handle, while Mistral's sandbox incident underscores that container and execution isolation remain critical weak points for cloud AI infrastructure.

**Original posts & links**: [antirez: Calling Mistral 5 Nano preview the best <100B model he has ever tested](https://x.com/antirez/status/2137111277562478987)
[Bloomberg: Mistral AI suffered a November security incident affecting some sandboxes](https://x.com/business/status/2137301511994565099)

[![antirez praising Mistral 5 Nano preview alongside Bloomberg sandbox security report](/images/twitter-hots/2026-12-28/08-mistral-5-nano.jpg)](https://x.com/antirez/status/2137111277562478987)

---

## 9. Beyond the "Number of PRs" Meme: Quality-Preserving Acceleration Is Hard Engineering

Addressing the recurring "number of PRs" meme on tech Twitter, engineer **lauren (@poteto)** quoted Epic Games CEO **Tim Sweeney** to reframe the conversation: what most people miss is that **accelerating a team's velocity without compromising quality** is what actually decides the race over the long run—and sustaining that requires serious commitment to hard engineering work.

In the quoted reply, **Tim Sweeney** put it in physics terms: "It's not position that will determine outcome, nor velocity, but **acceleration**. People are underestimating how dynamic the race is."

**Why it matters**: When AI agents drive the marginal cost of opening a PR toward zero, the real moat isn't raw code generation speed—it's whether your testing, architecture guardrails, and review systems can absorb compounding change velocity without degrading the codebase.

**Original posts & links**: [lauren (@poteto): What people miss about the PR count meme — accelerating velocity without compromising quality](https://x.com/poteto/status/2137227225854365799)
[Tim Sweeney: Acceleration, not position or velocity, will determine the outcome](https://x.com/TimSweeneyEpic/status/2137182351159701897)

[![lauren and Tim Sweeney on PR velocity and quality-preserving engineering acceleration](/images/twitter-hots/2026-12-28/09-pr-velocity-quality.jpg)](https://x.com/poteto/status/2137227225854365799)

---

## 10. Agents Take Over Desktops and Expense Flows: Apple Accessibility Irony and Muse Filing in Ramp

Two posts captured how fast AI agents are stepping outside the IDE into everyday OS and back-office workflows. **@signulll** drew laughs—and agreement—by pointing out the "poetic irony" that AI agents are automating Apple devices using the very **Accessibility features and developer tools** Apple painstakingly built, joking that disabling them from Cupertino would make for "a particularly difficult press release."

Meanwhile, Rails and Basecamp co-founder **DHH (@dhh)** shared a video of **Muse** dutifully opening **Ramp** to file expense reports for purchases the agent had made itself, calling the loop "quite satisfying."

**Why it matters**: From crossing walled-garden UI boundaries via OS accessibility layers to autonomously closing the loop on corporate expense reporting, agents are moving rapidly into real operating systems and financial controls—opening a new chapter of platform and governance tensions.

**Original posts & links**: [DHH: Video of Muse filing Ramp expenses for purchases it made itself](https://x.com/dhh/status/2137275671101800501)
[@signulll: Cupertino satire on AI agents controlling Apple devices via Accessibility features](https://x.com/signulll/status/2137291420251852833)
[@signulll: The poetic irony of AI agents automating Apple devices through accessibility & dev tools](https://x.com/signulll/status/2137245676190958059)

[![DHH video thumbnail of Muse filing expenses in Ramp](/images/twitter-hots/2026-12-28/10-agent-device-control.jpg)](https://x.com/dhh/status/2137275671101800501)
