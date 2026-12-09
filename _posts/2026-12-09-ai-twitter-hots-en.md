---
layout: post
title: "AI Twitter Hots · 2026-12-09"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Antigravity, Codex, Claude Code, Bun, Workload Authorization Grant, GitHub Copilot Fusion, T3 Code, Gemini 4 Neon, software factory, gstack, Shipkey, prune-tests
lang: en
permalink: /2026/12/09/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-09
issue: 86
item_count: 10
headline: "Antigravity passes Codex in T3 Code usage, Claude Code is compiled to native code with Bun, and Copilot Fusion tops a leaderboard"
highlights:
  - label: "Antigravity rising"
    text: "Theo said the Antigravity desktop app now feels better to use than the ChatGPT/Codex app. In T3 Code's data, Antigravity beat Codex on message share for the second day in a row (16.5% vs 15.8%), while Claude Code still led at 62.5%. The same day, Google announced Nano Banana 3 in Antigravity."
  - label: "Claude Code native build"
    text: "Bun creator Jarred Sumner said Claude Code is now compiled ahead of time to native code with Bun: 40% less memory, 40% less CPU, 20% faster startup, and a 22% smaller binary. The attached chart shows the p50 reductions per platform."
  - label: "Copilot Fusion"
    text: "GitHub said Copilot Fusion Max ranks first on the Terminal-Bench-Science 0.1 leaderboard with a 78.1% resolution rate, 10 percentage points ahead of second-place GPT-6 Astra max and at 74% lower cost. Copilot Fusion is a runtime model router and orchestrator that picks a single-model, cascade, or critique pattern per task."
products: [Antigravity, Codex, Claude Code, Claude Managed Agents, Bun, GitHub Copilot, Copilot Fusion, T3 Code, Gemini 4 Neon, gstack, Capy, Shipkey, prune-tests, OpenAI]
stats:
  - value: "16.5%"
    caption: "Share of messages in T3 Code sent to Antigravity, vs 15.8% for Codex (in-product data shared by argofowl)"
  - value: "40%"
    caption: "Memory and CPU reduction Jarred Sumner reported after Claude Code was compiled to native code with Bun"
  - value: "78.1%"
    caption: "Resolution rate GitHub reported for Copilot Fusion Max on Terminal-Bench-Science 0.1 (vendor statement)"
stat:
  value: "78.1%"
  caption: "Resolution rate GitHub reported for Copilot Fusion Max on Terminal-Bench-Science 0.1 (vendor statement)"
---

Wednesday's timeline was led by shifts between coding agents. Theo publicly said the Antigravity desktop app feels better than the ChatGPT/Codex app, and in T3 Code Antigravity's message share passed Codex for the second day running; another chart showed Gemini 4 Neon's share of output tokens in T3 Code climbing to nearly all of it. On the engineering side, Claude Code was compiled to native code with Bun, and Anthropic introduced WAG, an open standard that gives agents their own identity; GitHub's Copilot Fusion reached first place on a benchmark of scientific research workflows. The software factory debate also had a sequel: Garry Tan said he open-sourced his own. From Chinese-speaking developers, Tulading launched Shipkey 1.0, and Chen Cheng released /prune-tests, which uses mutation testing to slim down test suites.

## Today's picks

## 1. Antigravity: Theo says the desktop app beats the Codex app, and its T3 Code usage passes Codex

Theo posted, "Oh man, I'm gonna get in trouble for this one": the Antigravity desktop app currently feels better to use than the ChatGPT/Codex app. Then argofowl shared in-product data from T3 Code: the day before, 16.5% of messages sent in T3 Code went to Antigravity and 15.8% to Codex, the second day in a row Antigravity was ahead; a month earlier Antigravity was under 1% and Codex had 24%; Claude Code was still first at 62.5%. Theo quoted it and replied: "Yep. Antigravity is more popular than Codex in T3 Code right now."

The same day, the official Google Antigravity account announced that Nano Banana 3 is rolling out in Antigravity: projects can generate assets with the built-in image generation subagent, with support for exact hex codes and font faces, transparent backgrounds, crisper text rendering, and stronger consistency across multi-turn edits. This brings an image model into a coding environment to generate project assets; it is not a new generation of the coding model itself.

**Why it matters**: A subjective experience report and a shift in in-product usage landed on the same day, suggesting Antigravity is moving from a fringe option to a desktop app people compare directly with Codex. Mind the scope: 16.5% is the message share inside T3 Code, not an industry-wide share, and Claude Code is still far ahead.

**Posts and sources**: [Theo: Antigravity desktop feels better than the Codex app](https://x.com/theo/status/2130156396742414382)
[argofowl: Antigravity passes Codex in T3 Code](https://x.com/argofowl/status/2130251970028212673)
[Theo: replying to argofowl](https://x.com/theo/status/2130261204883165336)
[Google Antigravity: Nano Banana 3 in Antigravity](https://x.com/antigravity/status/2130383646628417612)

[![Google Antigravity blog card: Nano Banana 3 in Google Antigravity](/images/twitter-hots/2026-12-09/01-antigravity.jpg)](https://x.com/antigravity/status/2130383646628417612)

---

## 2. Claude Code: compiled ahead of time to native code with Bun, with about 40% less memory and CPU

Bun creator Jarred Sumner posted that Claude Code is now compiled ahead of time (AOT) to native code with Bun: 40% less memory, 40% less CPU, 20% faster startup, and a 22% smaller binary. The attached chart shows p50 by release: for memory, Linux dropped 41%, Windows 40%, and macOS 59%; for CPU, Windows dropped 40%, Linux 44%, and macOS 43%. The caption says the data covers interactive sessions under 19 hours old on each release's busiest day, compared with 2.1.337.

Theo quoted it and said this is going to reduce the number of "t3 code is eating my ram" reports by at least 50%.

**Why it matters**: Coding agents often stay open in a terminal for a long time, so memory and CPU use directly affect how many sessions you can run at once. This is a runtime-level improvement, not a change in model capability; the numbers come from the Bun creator's own statistics.

**Posts and sources**: [Jarred Sumner: Claude Code compiled to native code with Bun](https://x.com/jarredsumner/status/2130400680649359760)
[Theo: fewer RAM reports for T3 Code](https://x.com/theo/status/2130447846663172157)

[![Claude Code memory and CPU p50 by release, with the reductions after ahead-of-time compilation with Bun](/images/twitter-hots/2026-12-09/02-claude-code-bun.jpg)](https://x.com/jarredsumner/status/2130400680649359760)

---

## 3. Claude: WAG open standard lets agents access systems with their own identity

ClaudeDevs announced that Claude Managed Agents and Claude Tag now support Workload Authorization Grant (WAG) in beta. The official blog explains that authorization today often assumes a person is behind every request; when agents work on behalf of teams and organizations, they often rely on a shared API key or service account. As a result, systems can't tell which agent is calling, agents often get more access than they need, and cutting off one agent means replacing the key for all of them. WAG builds on OAuth: the platform issues each agent a short-lived credential, the agent presents it to the target system's authorization server, and the server returns an access token after checking that it came from a trusted platform. There are no shared keys, access is scoped to the agent, and revoking one doesn't affect other deployments.

The blog says WAG is proposed as an IETF draft, co-authored by engineers from Anthropic, Defakto, Okta, OpenAI, and Ping Identity; Datadog and PostHog support WAG in their MCP servers, and Okta is building support. Claude Tag has a public beta and Claude Managed Agents a private beta. Tulading quoted the post and said Claude's approach is exactly the same idea as Shipkey, and that he could adopt the standard right away.

**Why it matters**: As teams connect more cloud agents to internal systems, "which agent is this, what can it touch, and how do we revoke just this one" becomes an infrastructure question. WAG turns that into an open standard, with companies such as OpenAI among the co-authors, so it is worth watching whether it becomes a common approach.

**Posts and sources**: [ClaudeDevs: WAG beta](https://x.com/ClaudeDevs/status/2130359349377986909)
[Claude blog: Workload Authorization Grant](https://claude.com/blog/workload-authorization-grant)
[Tulading: same idea as Shipkey](https://x.com/turingou/status/2130393215459303571)

[![WAG diagram: the agent platform issues a WAG, the agent exchanges it with the auth server for an access token, then calls an MCP server or API](/images/twitter-hots/2026-12-09/03-claude-wag.jpg)](https://x.com/ClaudeDevs/status/2130359349377986909)

---

## 4. GitHub Copilot Fusion: orchestrates multiple models at runtime and ranks first on Terminal-Bench-Science

GitHub posted that Copilot Fusion Max ranks first on the Terminal-Bench-Science 0.1 leaderboard with a 78.1% resolution rate, 10 percentage points ahead of second-place GPT-6 Astra max (Codex) and at 74% lower cost; third place was Opus 5.5 on Claude Code. GitHub's docs describe Copilot Fusion as an intelligent runtime model router and orchestrator: in the model picker you aren't selecting a specific model, but a system that chooses models and execution patterns for your task. It has three execution patterns: single, where one model completes the task; cascade, where an efficient model drafts a solution and a judge decides whether to accept it or escalate to a stronger model; and critique, where multiple models independently critique a draft in parallel and the original model revises it. The docs also say that through December 31, 2026, users on paid Copilot plans receive a 30% discount on model costs when using Copilot Fusion. The official VS Code account showed using Compare Models in VS Code to evaluate Fusion alongside other models, and GitHub promoted its GitHub Copilot Day livestream.

**Why it matters**: This is a productized attempt to hand "which model should I use" to a system that decides at runtime. The leaderboard result and cost comparison are GitHub's own figures; treat them as material for understanding its positioning, not as a reason on their own to switch tools.

**Posts and sources**: [GitHub: Copilot Fusion Max ranks first](https://x.com/github/status/2130398686069035060)
[VS Code: comparing Copilot Fusion in VS Code](https://x.com/code/status/2130407068670599228)
[GitHub docs: About GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)

[![Terminal-Bench-Science 0.1 leaderboard: Copilot Fusion Max ranks first at 78.1%](/images/twitter-hots/2026-12-09/04-copilot-fusion.jpg)](https://x.com/github/status/2130398686069035060)

---

## 5. T3 Code: Gemini 4 Neon's usage share keeps climbing, plus 0.1.15 and thread groups

Theo shared a stacked bar chart titled "Daily Usage Share Takeover (Nov 10 to Dec 6)" with the caption "Neon has taken over my T3 Code contributions." In the chart, Gemini 4 Neon appears on November 18 and its share of output tokens in T3 Code keeps rising, reaching nearly all of it by December 6.

On product updates, Theo released T3 Code 0.1.15: overhauled onboarding that makes it much easier to set up Claude, Codex, and Antigravity; faster thread loading, with "infinite scroll" that fetches the next chunk as you scroll up; cmd+enter to send and go to the next thread; Antigravity now defaults to using your agy cli when available; a significant reduction in RAM and CPU usage on the desktop app and server; pinning environments; and auto-connecting to your machines with T3 Connect. Later he announced that thread groups are live on nightly and can be turned on in labs.

**Why it matters**: T3 Code is a client that connects to several agents, so shifts in model usage inside it offer one side view of how user preferences move. 0.1.15 and thread groups are iterations on the client experience.

**Posts and sources**: [Theo: Neon has taken over T3 Code usage](https://x.com/theo/status/2130204400924926424)
[Theo: T3 Code 0.1.15 released](https://x.com/theo/status/2130140976459219361)
[Theo: thread groups live on nightly](https://x.com/theo/status/2130221161799942436)

[![T3 Code daily usage share chart: Gemini 4 Neon rising steadily since November 18](/images/twitter-hots/2026-12-09/05-t3-code-neon.jpg)](https://x.com/theo/status/2130204400924926424)

---

## 6. Garry Tan: open-sources his own software factory, built with Capy and gstack

Continuing the software factory debate of the previous two days, Garry Tan quoted poteto's "last thing I'll say about software factory" post and wrote: "I run my own software factory and fully open sourced it." His suggested way to try it is to use Capy to make a captain and tell it to use gstack. In his description, Capy gives every repo a persistent Captain with its own cloud VMs and parallel worker threads, and gstack gives those workers real engineering habits: plain-English plans before building, cross-model code review (models never grade their own homework), automated QA, and merge-on-green. Later he added that GStack now runs in an automated loop that is purely eval-based, where every line earns whether it is kept or removed, and linked the gstack-evals repository.

**Why it matters**: Yesterday poteto argued for grounding the "factory" in deterministic techniques inside your own codebase; today Garry Tan offers an open-source implementation you can try. The angles differ: one is a list of engineering techniques, the other wires multiple workers, review, and merging into a pipeline. It is the author's introduction to his own system, so the results need to be checked yourself.

**Posts and sources**: [Garry Tan: open-sourcing his software factory](https://x.com/garrytan/status/2130339030223159538)
[Garry Tan: GStack's eval-based loop](https://x.com/garrytan/status/2130340290791903384)
[GitHub: garrytan/gstack-evals](https://github.com/garrytan/gstack-evals)

[![Card based on Garry Tan's post: open-sourcing his own software factory, built with Capy and gstack](/images/twitter-hots/2026-12-09/06-gstack.jpg)](https://x.com/garrytan/status/2130339030223159538)

---

## 7. OpenAI: Codex helped find and trace a serious .NET Framework vulnerability that Microsoft patched

OpenAI posted that Microsoft patched a serious vulnerability in .NET Framework on Windows, discovered by Searchlight Cyber using Codex and OpenAI's Daybreak models, with OpenAI coordinating the response. OpenAI said one of the hardest parts of investigating a flaw in widely used software is figuring out what the same bug lets an attacker do in different products; together, they used Codex to trace the flaw through Microsoft Exchange and SharePoint, verified its impact in their lab, and reported their findings to Microsoft. OpenAI argued that as models improve, one of the clearest measures of AI's progress in cybersecurity will be how much the time between finding a flaw and patching the last affected machine can be shortened.

**Why it matters**: This is a public case of a coding agent being used in vulnerability research and coordinated disclosure. It is about the response process, not the details of the flaw; the description of impact comes from OpenAI's own account.

**Posts and sources**: [OpenAI: Codex helped find a .NET Framework vulnerability](https://x.com/OpenAI/status/2130429982266843333)

[![OpenAI image: Scaling a coordinated response to critical vulnerabilities](/images/twitter-hots/2026-12-09/07-openai-codex-vuln.jpg)](https://x.com/OpenAI/status/2130429982266843333)

---

## 8. Shipkey 1.0: keep cloud agents' secrets out of the sandbox and issue short-lived tokens on demand

Tulading (@turingou) announced that Shipkey 1.0, his 26th app of the year, is on the App Store. He said that after moving fully to cloud development environments, all his work runs in Claude Projects and Codex Cloud, and the most troublesome part is secrets: every new cloud environment has to be configured by hand, and putting a long-lived key into a sandbox he doesn't control means one prompt injection or a bad dependency can leak it. Early this year Shipkey was a CLI that scanned keys scattered across .env files into 1Password; this time he rebuilt it to manage startup scripts and secrets for all cloud environments in one place. No keys sit in the cloud environment; the real keys live only in a gateway in your own Cloudflare account. A new environment runs the same startup script, asks for the permissions it needs, and receives tokens that expire in a few hours, with each authorization signed by passkey. The project remains MIT-licensed and open source, needs no Shipkey account, and has plugins for Claude Code, Codex, Cursor, and Gemini CLI.

**Why it matters**: The more cloud agents there are, the bigger the risk of long-lived keys scattered across sandboxes. Shipkey and WAG, announced the same day, point at the same problem: give agents short-lived, controlled, revocable access instead of long-lived keys.

**Posts and sources**: [Tulading: Shipkey 1.0 launches](https://x.com/turingou/status/2130216217697042522)

[![Card based on Tulading's post: Shipkey 1.0 manages startup scripts and secrets for cloud environments](/images/twitter-hots/2026-12-09/08-shipkey.jpg)](https://x.com/turingou/status/2130216217697042522)

---

## 9. /prune-tests: use mutation testing to shrink a test suite to just what still catches the same bugs

Chen Cheng (@chenchengpro, Qoder) released a new skill, /prune-tests, that cuts a test suite to the smallest set that still catches every bug it catches today. It runs every test against every mutant, keeps the tests that are the only ones catching some bug, and deletes the rest; the goal is 10x fewer tests and 10x less runtime. He said he ran it on his own project that afternoon and it deleted 40% of test cases. Later he ran it on a package in qodercli, again deleting 40% of cases, and explained the kill-matrix process using Stryker as an example: mutate the source to create mutants, record which mutants each test catches, then pick greedily. Because mutation types are limited and timeouts occur, he added a final AI review pass to restore tests deleted by mistake.

**Why it matters**: The faster agents write code, the more slow test runs become a bottleneck. Using mutation testing to decide which tests are redundant is an actionable idea; the 40% figure is the author's result on his own projects.

**Posts and sources**: [Chen Cheng: New skill /prune-tests](https://x.com/chenchengpro/status/2130241141488693370)
[Chen Cheng: qodercli run and kill-matrix notes](https://x.com/chenchengpro/status/2130266105277247763)

[![Card based on Chen Cheng's post: /prune-tests uses mutation testing to slim down a test suite](/images/twitter-hots/2026-12-09/09-prune-tests.jpg)](https://x.com/chenchengpro/status/2130241141488693370)

---

## 10. Gemini 4 Neon cleaning up code: 38% removed from one project, "can't be deleted" on a million-line one

tualatrix asked Gemini 4 Neon to "clean up half the code without affecting functionality" on a project written almost 100% with GPT. Neon concluded that the pure Swift code could be reliably reduced by 40%–48% (about 58,000–70,000 lines). A few hours later he updated: 56,000 lines had been deleted in total, about 38% of the codebase, and the app kept working.

He also gave a counterexample. Responding to a claim that "AI is the boss's favorite employee: it executes unconditionally," he said Gemini 4 Neon isn't like that and is much smarter. On his million-line PopAgent project, given the same prompt, Neon told him it couldn't be deleted and could only be optimized by a few thousand lines.

**Why it matters**: The same model and the same prompt produced completely different judgments on two projects, suggesting the outcome of "have AI delete half the code" depends more on the quality of the original code. These are the author's personal cases, not a model evaluation.

**Posts and sources**: [tualatrix: Neon estimates a 40%–48% reduction](https://x.com/tualatrix/status/2130112909523202230)
[tualatrix: 56,000 lines actually deleted](https://x.com/tualatrix/status/2130238612411490324)
[tualatrix: the million-line project couldn't be cut](https://x.com/tualatrix/status/2130133265893949736)

[![tualatrix screenshot: Gemini 4 Neon's conclusion on a full code cleanup and refactor](/images/twitter-hots/2026-12-09/10-neon-cleanup.jpg)](https://x.com/tualatrix/status/2130112909523202230)
