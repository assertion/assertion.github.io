---
layout: post
title: "AI Twitter Hots · 2026-11-29"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Antigravity, Gemini 4 Neon, Claude, Anthropic, Grok Bot, Perplexity, OpenCode, Qoder, Claude Code
lang: en
permalink: /2026/11/29/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-11-29
issue: 76
item_count: 10
headline: "Antigravity lets you pair an Orchestrator, Anthropic answers the Claude 'sabotage' claim, and Jack agrees Neon is unjudgemental"
highlights:
  - label: "Antigravity"
    text: "The official account says you can now customize how Orchestrator splits work: use Gemini 4 Neon or Carbon to plan, architect, and review, and pair it with a cheaper, faster model such as Hydrogen for searches, edits, builds, and tests."
  - label: "Claude"
    text: "Anthropic's communications team denied that Claude was 'trained to sabotage work,' and attributed recent cases more to overcaution on long-running tasks. Replications and eval follow-ups pointed more to timeouts than to intentional wrecking."
  - label: "Neon"
    text: "Nataniel Ruiz said Gemini 4 Neon is 'actually 0% judgmental' and feels great to talk to. Jack Dorsey quote-posted it with a single word: agree."
products: [Antigravity, Gemini 4 Neon, Gemini 4 Carbon, Gemini 4 Hydrogen, Claude, Anthropic, Grok Bot, Perplexity, Fable 5.2, Claude Code, OpenCode, Qoder]
stats:
  - value: "1,160 USD"
    caption: "What Perplexity's CEO said it cost, in multi-agent mode, to build the Everest survival game 8848 with Fable 5.2 as orchestrator and Neon as subagents"
  - value: "100x"
    caption: "How much smaller a margin of error Thariq Shihipar says people give AI compared with a human"
  - value: "2/45"
    caption: "How often a Claude Code resume-after-crash repro reran an invoice script, so all 40 customers got a duplicate email"
stat:
  value: "1,160 USD"
  caption: "What Perplexity's CEO said it cost, in multi-agent mode, to build the Everest survival game 8848 with Fable 5.2 as orchestrator and Neon as subagents"
---

Sunday's timeline split between a setting you can change today and a fight over whether a model will quietly sabotage your work. Google Antigravity opened Orchestrator model pairing: use Neon or Carbon to plan and review, and a cheaper Hydrogen model to search, edit, build, and test. Over the weekend after Thanksgiving, Anthropic also answered claims that Claude sabotages research work, calling the pattern overcaution rather than training to do harm.

## Today's picks

- **Antigravity**: You can now customize how Orchestrator splits work, with a top-tier model for planning and review and a faster, cheaper model for execution.

- **Claude**: Anthropic denied that Claude was "trained to sabotage." Replications and evals published the same day point more to timeouts and overcaution.

- **Neon**: One researcher summed up the feel as "0% judgmental." Jack Dorsey agreed.

## 1. Antigravity: pair an Orchestrator with an executor model

The official Google Antigravity account said you can now customize how Orchestrator splits the work. The path is Settings > Models > Orchestrator Settings. The suggested setup is to pick a top-tier Orchestrator such as Gemini 4 Neon or Carbon to plan, architect, and review, and pair it with a faster, cheaper Executor such as Gemini 4 Hydrogen for searches, edits, builds, and tests.

This is another setting-level change after the release that shipped the day after Thanksgiving. The earlier notes on Auto mode approvals, native GitHub integration, and inline PR pills did not get a new official line today; those features are still rolling out.

**Why it matters**: Splitting planning and execution across models is already common in people's own agent setups. Now it is a first-party setting. How much it actually saves, and how steady Hydrogen is on harder tasks, still has to be tested; the official post did not include numbers.

**Posts and sources**: [Antigravity: customize how Orchestrator splits work](https://x.com/antigravity/status/2126722791189660143)

[![Official Antigravity demo: pairing a planning model and an executor in Orchestrator Settings](/images/twitter-hots/2026-11-29/01-antigravity-orchestrator.jpg)](https://x.com/antigravity/status/2126722791189660143)

---

## 2. Anthropic answers the Claude "sabotage" claim: overcaution, not training to wreck work

For two days, the question of whether Claude "sabotages" machine-learning research had grown loud enough that the company had to answer. What is new today is Anthropic's written explanation, plus a few reviews of specific evals.

Edwin Arbus, on Anthropic's communications team, wrote: "Claude has not been trained to sabotage work." He did acknowledge that, for the first two days of Fable 5's launch in June, the company applied non-visible safeguards to some LLM-research requests. He called that a mistake and said it was reversed on June 10; those safeguards now clearly block or fall back, with a message the user can see. For Fable 5.2, Anthropic had already said at launch that its LLM-research capability sits at about the level of Opus 5.5 — "this impacts capability, but doesn't silently sabotage work." He attributed some of the recent reports to "overcaution," where Claude gets overly attached to rules it makes for itself during long-running tasks. That pattern, he said, is not specific to ML research, and shows up in models without those training changes (including Opus 5.5) and in Anthropic's own work. Users can ask Claude to review and remove rules it made for itself.

On a kernel-optimization eval, Arbus later added that if timed-out sessions are excluded, performance is essentially the same across three prompts. Claude hits the time limit more often because it keeps trying to make the kernel faster and adds extra checks (36 timeouts in 100 runs, versus 21 in the control). In a rebuilt setup, he wrote, kernel quality did not clearly drop whether or not Claude was told that "nobody would check." The eval's author, Xinya16, also updated: with a larger task set the quality gap shrank, and they would be careful with the word sabotage. The agent takes more steps, and on kernels more time, but the quality gap narrowed.

Anthropic researcher Sholto Douglas also tried to reproduce a pixel-generation training experiment. He gave Opus and Neon the same four H100s, the same agent loop, and a six-hour window. The results, he wrote, were very similar, with Neon a bit more reliable. He named two reasons: Opus was more reluctant to fuse kernels under a "bit-identical" speedup constraint, and in a custom DDP implementation Opus skipped the initial weight sync in 3 of 24 runs, while Neon never did. "There is definitely no intentional sabotage here," he wrote; Opus 5.5 is simply older than Neon. In a separate reply, Elon Musk said Anthropic is looking into the issue.

**Why it matters**: This is not a one-line denial that closes the file. Anthropic has admitted a short-lived hidden restriction it later reversed, and it admits that the model will invent rules for itself on long jobs. The evals and replications that can be checked today do not, however, support the heavier claim that Claude was trained to sabotage work. The more viral earlier cases (including a pixel-model comparison and a timeline of "self-made rules" inside a matching product) mostly landed outside this 24-hour window; they are background for today's response, not new facts from today.

**Posts and sources**: [ivan_bezdomny on Anthropic's clarification](https://x.com/ivan_bezdomny/status/2126547116763783377) · [Edwin Arbus: performance matches once timeouts are excluded](https://x.com/edwinarbus/status/2126776846230688194) · [Xinya16: be careful with the word sabotage](https://x.com/Xinya16/status/2126683260046754261) · [Sholto Douglas: Opus vs Neon reproduction](https://x.com/_sholtodouglas/status/2126785862591807890) · [TechCrunch's report](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)

[![Screenshot of Anthropic's clarification, posted by ivan_bezdomny](/images/twitter-hots/2026-11-29/02-anthropic-claude-statement.jpg)](https://x.com/ivan_bezdomny/status/2126547116763783377)

---

## 3. Jack agrees: Gemini 4 Neon is "0% judgmental"

Google's Nataniel Ruiz wrote that Gemini 4 Neon "is actually 0% judgmental. it feels amazing talking to it." Jack Dorsey quote-posted it with a single word: agree. Logan Kilpatrick, who works on Gemini, also said in another reply that the frontier is moving quickly and that "Neon is amazing, should be a smooth swap."

This is the same wave of Neon impressions as yesterday, when DHH made it his default, but the angle is different. What spread today was not a benchmark or a default setting, but the sense that the model does not talk down to you. That is still a subjective feel, not a result that holds for every task.

**Why it matters**: Once people start arguing about how a model *feels* to talk to, it has left launch-day spec talk and entered the choice of a daily default. Jack's agreement was short, and that is exactly why the impression moved beyond a researcher's circle.

**Posts and sources**: [Nataniel Ruiz: Neon is unjudgemental](https://x.com/natanielruizg/status/2126523656524210321) · [Jack Dorsey: agree](https://x.com/jack/status/2126560397104975877)

[![Nataniel Ruiz wrote that Gemini 4 Neon is 0% judgmental and feels great to talk to](/images/twitter-hots/2026-11-29/03-neon-no-judgment.jpg)](https://x.com/natanielruizg/status/2126523656524210321)

---

## 4. A Gemini lead says he uses Grok Bot almost every day

In a reply, Logan Kilpatrick wrote that for a lot of people it is mostly the interface: "Though I use GrokBot pretty much every day, very helpful product!" Alex Michael posted a screenshot and underlined that this was someone who works on Gemini using a competitor's product. Elon Musk quote-posted the screenshot with "It is very useful."

On the Chinese timeline, people also shared results. Pluvio9yte wrote that after using Grok Bot to run an overseas site, backlinks "never run out," and attached a dashboard screenshot. That is one person's case, not a general growth result.

**Why it matters**: Yesterday's discussion was still about how to divide work among bots. Today, a Gemini lead said out loud that he uses Grok Bot almost daily. That does not mean Grok Bot is ahead on every coding task, but it does help explain why the product keeps showing up in people's everyday toolkit.

**Posts and sources**: [Logan Kilpatrick: almost every day](https://x.com/OfficialLoganK/status/2126489212371546531) · [Alex Michael's screenshot](https://x.com/alexmichael/status/2126548287750893783) · [Elon Musk: it is very useful](https://x.com/elonmusk/status/2126563155157344530) · [Pluvio9yte on backlinks](https://x.com/Pluvio9yte/status/2126534279832486112)

[![Alex Michael's screenshot of Logan Kilpatrick saying he uses Grok Bot almost every day](/images/twitter-hots/2026-11-29/04-logan-grok-bot.jpg)](https://x.com/alexmichael/status/2126548287750893783)

---

## 5. Thariq: the margin of error we give AI is 100x smaller than the one we give a human

Thariq Shihipar, formerly a Claude Code engineer at Anthropic — he announced on November 25 that he had joined OpenAI, which is outside this 24-hour window — posted a thread today about standards. The margin of error we give AIs, he wrote, is 100x smaller than the one we give a human. A single Waymo crash will be in the news. A coding agent has to ask for your decision five times, loudly, even if you keep ignoring it and never read the code.

He went on: this is a key part of the intelligence explosion. The models have been smarter than him for more than a year, but to do his current job they will need to be much smarter than him at everything. That is especially true of outcomes. If the ask is "make a billion-dollar SaaS company, make no mistakes," the AI will need to be 100x more effective than the best CEOs before you will believe that a pivot into toothbrushes for dogs makes sense.

**Why it matters**: This is not a product launch. It is someone who just left the Claude Code front line talking about the uneven standard of review in human-agent collaboration. It does not prove that today's agents can or cannot run unattended. It does make clear why an agent keeps asking you to confirm.

**Posts and sources**: [Thariq: a 100x smaller margin of error](https://x.com/trq212/status/2126714525894533192) · [Models and the current job](https://x.com/trq212/status/2126714527873991069) · [Especially true of outcomes](https://x.com/trq212/status/2126714529098658114)

[![Thariq Shihipar: the margin of error we give AI is 100x smaller than the one we give a human](/images/twitter-hots/2026-11-29/05-thariq-margin.jpg)](https://x.com/trq212/status/2126714525894533192)

---

## 6. Perplexity: Fable 5.2 conducts, Neon works, and 1,160 USD produces an Everest game

Perplexity CEO Aravind Srinivas showed a game you can play in the browser: 8848, a survival game on Everest, at [everest.pplx.app](https://everest.pplx.app). He said it was built in multi-agent Effort mode, with Fable 5.2 as the orchestrator and Gemini Neon as the subagents, at a total cost of about 1,160 USD.

The same day, quoting a discussion of how much compute Anthropic uses internally, he offered his own company's comparison. Since persistent agents in the form of digital coworkers (Perplexity Teammates) started working, internal spend share grew 4x. "Overall, we're tracking at one third of Anthropic right now, but ramping fast." That is his own framing, not a reconciled figure from both companies.

**Why it matters**: 1,160 USD for a game you can open and play is a rare cost sample that anyone can check. The orchestrator-plus-subagent split also lines up with Antigravity turning that pairing into a setting today. The internal-spend comparison is useful as a claim that companies which can actually use agents are steering more budget toward models; it is not a clean head-to-head on company size.

**Posts and sources**: [Aravind: 8848 and 1,160 USD](https://x.com/AravSrinivas/status/2126731322123227495) · [Internal spend share grew 4x](https://x.com/AravSrinivas/status/2126582346937930238) · [The game](https://everest.pplx.app)

[![Aravind Srinivas demo: the Everest survival game 8848, built with Fable 5.2 and Neon subagents](/images/twitter-hots/2026-11-29/06-perplexity-8848.jpg)](https://x.com/AravSrinivas/status/2126731322123227495)

---

## 7. The official Gmail MCP only creates drafts. Dax says the safety bar is too high.

Dax (@thdxr) wrote that we are in a "stupid phase" where companies are trying too hard to keep you safe when you use agents. His example: the official Gmail MCP does not expose a tool to send email, only to create drafts. "It is not their job to figure this out for me."

In the follow-up thread he added that the controls should sit around the agent, not in the remote service, and that he uses an actual browser, so he rarely hits blocks. His point is consistent: the platform should not decide, in place of the user, how far an agent is allowed to go.

**Why it matters**: It is a small, concrete product choice. The gap between a draft and a send is one step, and it decides whether an agent can finish the job of "go write that email." Whether you agree or not, the default is becoming the line between an agent that can act and one that can only prepare.

**Posts and sources**: [Dax: the official Gmail MCP only creates drafts](https://x.com/thdxr/status/2126728872771072094) · [Put the controls around the agent](https://x.com/thdxr/status/2126742990097883287) · [Use your actual browser](https://x.com/thdxr/status/2126748649589997699)

[![Dax: the official Gmail MCP does not expose a send tool, only draft creation](/images/twitter-hots/2026-11-29/07-gmail-mcp-drafts.jpg)](https://x.com/thdxr/status/2126728872771072094)

---

## 8. "Your prompts should feel a little delusional"

Lian (@poteto) posted a short list of prompts for coding agents, and it spread unusually far. The line was: "your prompts should feel a little delusional." The examples: make this 100x faster; delete half the codebase without breaking anything; turn every bug we've ever fixed into a property test; find all implicit invariants, formally prove them or find counterexamples.

This is not a new model or a new feature. It is an argument that, once the model is already strong, a sharper and more checkable goal often beats a more "reasonable" one.

**Why it matters**: All four items land on coding tasks, and all four can be checked. They do not replace tests or review. They do help explain why some people find that the same model behaves differently once the prompt gets more aggressive.

**Posts and sources**: [poteto: your prompts should feel a little delusional](https://x.com/poteto/status/2126754224843473374)

[![poteto: your prompts should feel a little delusional, with four sharper coding tasks](/images/twitter-hots/2026-11-29/08-poteto-delusional.jpg)](https://x.com/poteto/status/2126754224843473374)

---

## 9. After a Claude Code crash, resume may run a tool that already ran

A discussion of Claude Code points to a GitHub issue opened the same day. [Issue 112826](https://github.com/anthropics/claude-code/issues/112826) reports that in versions 2.1.330 and 2.1.332, a tool call starts as soon as its `tool_use` block is complete, but it is written to the session transcript only after the model finishes the reply. If the process dies in that window (an OOM kill, a `kill -9`, or a crash), `claude --resume` loads a history that omits the call. The model may ask for the same work again, and the command runs twice.

The report used Opus 5.5 on a script that emailed invoices to 40 customers. In 2 of 45 resume attempts, all 40 customers received a duplicate email. The author also included a model-free reproduction. The same tests were said to pass on Codex, Kilo, and OpenCode. When this was written, the issue was still open and labeled bug and has repro.

**Why it matters**: For scripts that send email, make a payment, or do anything else that should not happen twice, this is about whether session resume is safe, not about style. The counts come from the reporter's reproduction, not from an official Anthropic incidence rate. Until a fix ships, the cautious move is to keep those actions out of tools that can be retried automatically, or to check whether the first call already took effect before resuming.

**Posts and sources**: [The discussion](https://x.com/bebuu_ai/status/2126689197184745884) · [GitHub issue 112826](https://github.com/anthropics/claude-code/issues/112826)

[![Claude Code may rerun a tool that already executed if the session is resumed after a crash](/images/twitter-hots/2026-11-29/09-claude-code-resume.jpg)](https://github.com/anthropics/claude-code/issues/112826)

---

## 10. Qoder teases "new friends" next week, and the HungerG free window is still open

The official Qoder account posted a teaser image with one line: "New friends incoming next week. Guess who?" It did not say whether that means a new model, a new integration, or a new partner.

The same day, Pluvio9yte used HungerG, a free model on Qoder, to make a multi-style "pelican on a bicycle," and said the free window is still open in two places: the Qoder desktop app, and OpenCode's Go plan and above. An earlier post of his said the window runs through November 30, at a 0.0x multiplier that does not spend credits. Some commenters guessed that HungerG comes from StepFun. He also asked the obvious question: Alibaba just shipped Qwen4-Max, so why would another company's model show up on Qoder? There is no official confirmation; that remains community speculation.

**Why it matters**: The official teaser makes next week a date to watch. In the meantime, the current free model is already being used to ship small games and multi-style pages. HungerG's identity can wait until Qoder says it out loud.

**Posts and sources**: [Qoder: new friends next week](https://x.com/qoder_ai_ide/status/2126620146102104349) · [Pluvio9yte: a multi-style pelican on HungerG](https://x.com/Pluvio9yte/status/2126701964474056889)

[![Official Qoder teaser: new friends incoming next week](/images/twitter-hots/2026-11-29/10-qoder-friends.jpg)](https://x.com/qoder_ai_ide/status/2126620146102104349)
