---
layout: post
title: "AI Twitter Hots · 2026-11-30"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, OpenCode, Claude Opus 5.5, Gemini 4 Neon, Antigravity, Grok Bot, Perplexity, Claude Code, Anthropic
lang: en
permalink: /2026/11/30/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-11-30
issue: 77
item_count: 10
headline: "OpenCode ships Automations on Desktop, DHH asks if Opus 5.5 was nerfed, and a Hangzhou Grok Bot meetup draws 1,500 sign-ups"
highlights:
  - label: "OpenCode"
    text: "The official changelog says v2.4.3 puts an Automations view in the Desktop sidebar, title bar, and Home, so you can inspect, pause, or delete scheduled and event-driven automations. The company also posted a demo video."
  - label: "Opus 5.5"
    text: "DHH publicly wondered whether Opus 5.5 had been nerfed, saying it had started making basic mistakes he had never seen before, such as opening PRs against dead branches. Addy Osmani replied that 5.5 is still going strong and asked him to run /feedback in the session where it felt off."
  - label: "Grok Bot"
    text: "Elon Musk wrote that people should give Grok Bot their hardest jobs, as though they had hired an exceptional employee. The same day, the organizers of a Hangzhou meetup reported 1,500 Luma sign-ups and 900 seats, then moved the event outdoors. Musk replied Cool to the organizers."
products: [OpenCode, Claude Opus 5.5, Anthropic, Gemini 4 Neon, Antigravity, Google, Grok Bot, Perplexity, Claude Code]
stats:
  - value: "1,500 sign-ups"
    caption: "The Luma registration count posted by the Hangzhou Grok Bot meetup organizers on the day of the event; the venue originally had 900 seats and was later moved outdoors"
  - value: "20%"
    caption: "Brian Roemmele's figure, attributed to Forter Intelligence, for Grok Bot's share of agentic orders on Forter's merchant network during Cyber Week"
  - value: "98%"
    caption: "The share of Simon Willison's code that Lenny's episode intro said had been written by AI over the past six months"
stat:
  value: "1,500 sign-ups"
  caption: "The Luma registration count posted by the Hangzhou Grok Bot meetup organizers on the day of the event; the venue originally had 900 seats and was later moved outdoors"
---

Monday's timeline mixed a product interface you can actually click with an argument about whether a familiar model had gotten worse. OpenCode turned Automations into a manageable view on Desktop and posted a short film about handing calendars, CI, and messages over to automation. DHH publicly wondered whether Opus 5.5 had been nerfed, saying it had started making basic mistakes he had never seen before. The same day, the organizers of a Hangzhou Grok Bot meetup reported 1,500 Luma sign-ups, and Elon Musk replied Cool to them.

## Today's picks

- **OpenCode**: v2.4.3 puts an Automations view in the Desktop sidebar and Home, so you can inspect, pause, or delete scheduled and event-driven automations.

- **Opus 5.5**: DHH asked whether the model had been nerfed. Addy Osmani said 5.5 is still going strong and asked him to file a /feedback report.

- **Grok Bot**: Musk told people to give it their hardest jobs. The Hangzhou meetup reported 1,500 sign-ups and 900 seats, then moved outdoors.

## 1. OpenCode: an Automations view on Desktop

The official OpenCode account posted a video with a one-word title: A U T O M A T I O N. It shows the Automations panel on Desktop. Tasks can be triggered by cron, a Slack message, a calendar invite, a daily timer, or iMessage. You can also see the last run, and pause, resume, or delete an automation. The examples in the film include a weekday standup chime, a check every two hours that fixes failing CI and merges green PRs, declining meetings that could have been an email, and auto-replies to family messages. It is a heightened comic demo. The later plot should not be read as real usage data.

On the same day, the OpenCode changelog said that v2.4.3 ships the Automations view to all Desktop builds, in the sidebar, the title bar, and Home, so you can see scheduled or event-driven automations across your servers, which session each one wakes, and pause, resume, or delete them directly. The underlying capability — running a prompt, a script, or a fixed shell command once, on an interval, on a cron schedule, or when a connected MCP server pushes an event — landed earlier in v2.4.0. What spread today is the Desktop management UI. If you do not want the feature, you can set `automations` to false in the config.

**Why it matters**: This is not another changelog dump. Officially, the company chose a full short film to argue that an agent should keep working when you are not watching. For people already on OpenCode, the concrete news is that those automations can now be seen and turned off in one Desktop view.

**Posts and sources**: [OpenCode: AUTOMATION](https://x.com/opencode/status/2127112496519528559) · [Changelog: Automations in Desktop (v2.4.3)](https://opencode.ai/changelog)

[![The OpenCode Desktop Automations panel, with jobs triggered by cron, Slack, calendar, and daily timers](/images/twitter-hots/2026-11-30/01-opencode-automations.jpg)](https://x.com/opencode/status/2127112496519528559)

---

## 2. DHH asks: did they actually nerf Opus 5.5?

DHH wrote that he could not believe he was asking the question: did they actually nerf Opus 5.5? He said the model had suddenly started making basic mistakes he had never seen it make before, and joked that it might be cracking under the psychological pressure of competition from Neon. In a follow-up he made one example concrete: opening pull requests against dead branches. After using Opus 5.5 for a long stretch, those elementary slips felt wrong to him.

Addy Osmani replied that 5.5 is still going strong, and asked DHH to run /feedback in a session where it felt nerfed, then DM him the feedback id so he could take a look. DHH said he would do that next time, and that he hoped it was only rustling leaves. So far this is a user's impression plus a willingness to inspect a specific session. There has been no official statement that the model was changed.

**Why it matters**: When someone who has lived with a model long enough to know its habits says it has started making mistakes it never used to make, the argument moves from a release table to everyday feel. The path Addy offered is concrete — leave a /feedback trail that can be inspected — and more useful than a vague debate about whether the model was silently cut.

**Posts and sources**: [DHH: did they nerf Opus 5.5?](https://x.com/dhh/status/2127133986421981644) · [Addy Osmani: please run /feedback](https://x.com/addyosmani/status/2127147950984077341) · [DHH: for example, opening PRs against dead branches](https://x.com/dhh/status/2127149229596405914)

[![DHH asks whether Opus 5.5 was actually nerfed](/images/twitter-hots/2026-11-30/02-dhh-opus-nerf.jpg)](https://x.com/dhh/status/2127133986421981644)

---

## 3. Neon is still hard to recommend as a primary subscription: account risk and a thin ecosystem

A widely shared Google account ban was first read by many people as a story about Antigravity or Gemini. Google's Varun Mohan (@_mohansolo) later clarified that the ban was related to a long period of account inactivity and a trial that was activated after a long gap, not to Antigravity use. Theo followed up to say the account had been restored, and that the ban was not caused by Antigravity or Gemini; he also said the experience of losing an account this way is still terrible and needs a more lasting fix.

In the same window, injaneity posted a more complete piece of advice: he loves Gemini 4 Neon, but cannot in good faith recommend it to most people as a main subscription. He gave three reasons. First, if you work on anything remotely "risky" — security, the sciences, and so on — you often need a burner account, and a ban can mean losing your main email, which is enough to turn people away. Second, a burner account does not get Gmail, Drive, or Calendar integrations, which OpenAI and Anthropic offer through their connectors. Third, Neon can currently be used mainly through Antigravity (and t3code, which wraps it), which is not ideal as a base for personal agents. He wrote that he is rooting for Logan Kilpatrick's team, but that Neon is an incredible model crippled by the ecosystem around it.

**Why it matters**: Officials have already taken the viral ban out of the "Antigravity got an account shut down" narrative. What injaneity is pointing to is something else: even if that incident was not caused by the tool, account risk, missing integrations, and a narrow entry point still decide whether people will make Neon their default.

**Posts and sources**: [Varun Mohan: the ban was not about Antigravity](https://x.com/_mohansolo/status/2127065492393431175) · [Theo: it is fixed, but it still needs a lasting fix](https://x.com/theo/status/2127166757223928261) · [injaneity: I cannot recommend Neon as most people's main subscription](https://x.com/injaneity/status/2126874875348570352)

[![injaneity: I love Neon, but I cannot recommend it to most people as a main subscription](/images/twitter-hots/2026-11-30/03-neon-ecosystem.jpg)](https://x.com/injaneity/status/2126874875348570352)

---

## 4. Antigravity: handle your inbox with /gmail from the plugin marketplace

The official Google Antigravity account said you can now run your inbox from inside the product. Type /gmail to triage unread threads, draft replies, and label or archive them. The announcement is explicit that sending a reply requires explicit approval. The plugin is in the marketplace.

This is a feature you can go and try. It puts the permission boundary for "let an agent touch email" at the send step, rather than allowing only drafts and offering no send path at all. How quickly it works, and whether the approval prompt breaks the flow, will depend on real use. The official post does not give those numbers.

**Why it matters**: Email is one of the places where agent workflows most often stall. By making send an explicitly approved action, the official product is saying the job should be finishable, without making unattended sending the default.

**Posts and sources**: [Antigravity: run your inbox with /gmail](https://x.com/antigravity/status/2127085180875685897)

[![Official Antigravity demo: triage email with /gmail and confirm before sending](/images/twitter-hots/2026-11-30/04-antigravity-gmail.jpg)](https://x.com/antigravity/status/2127085180875685897)

---

## 5. Grok Bot: give it your hardest jobs, and a Hangzhou meetup reports 1,500 sign-ups

Elon Musk wrote that people should give Grok Bot their hardest jobs, as though they had hired an exceptional employee. The same day, he quote-posted a data thread from Brian Roemmele and replied with a single word: Cool. Brian said Forter Intelligence was tracking orders placed by AI agents themselves on its merchant network during Cyber Week (November 26–29): Grok Bot accounted for 20% of those agentic orders, with an average ticket of 281 dollars; ChatGPT accounted for 18%, with an average ticket of 241 dollars. This is a third-party figure from Forter's network, not an official xAI statistic, and Forter's own full public write-up has not been seen here. Treat the numbers as a payment-risk firm's flash report as relayed on X, not as a verified industry ranking.

The louder story on the Chinese timeline was an in-person event in Hangzhou. SpaceXSI community Build ambassadors Tiezhu (@cgnot996) and Jiuer (@li9292) organized a Grok Bot meetup on November 29. That morning, Tiezhu wrote that Luma had 1,500 sign-ups and the venue had 900 seats, first come first served; because interest was so high, they persuaded the venue overnight to move the event outdoors. At the time he said he would not claim it was the world's largest, but that it should be the largest Grok Bot meetup in the country. After the event he wrote that it was currently the world's largest by actual attendance, without giving a final headcount in that recap. Later the same day, Musk replied Cool directly to the two organizers. Tiezhu then posted a screenshot of the reply. In another reply, he also mentioned a meetup in Shenzhen on December 12.

**Why it matters**: On one side is a product claim — give hard work to an agent. On the other is a tool that is not cheap to subscribe to, and is not straightforward to use in China, filling a Hangzhou venue after 1,500 people signed up, and getting a reply from Musk himself. The organizers published registration and seat counts; "largest in the world by actual attendance" is their own later description, and no public final headcount has been given.

**Posts and sources**: [Musk: give Grok Bot your hardest jobs](https://x.com/elonmusk/status/2126964230603612423) · [Musk on the Forter figures: Cool](https://x.com/elonmusk/status/2126963783973077475) · [Brian Roemmele: Cyber Week agentic-order share](https://x.com/BrianRoemmele/status/2126876837020368972) · [Tiezhu: 1,500 sign-ups, 900 seats, moved outdoors](https://x.com/cgnot996/status/2126865631245140303) · [Tiezhu: the post-event recap](https://x.com/cgnot996/status/2127073387038319101) · [Musk replies Cool to the organizers](https://x.com/elonmusk/status/2127155634386911438) · [Tiezhu: Musk replied](https://x.com/cgnot996/status/2127173259900989510)

[![Organizers of the Hangzhou Grok Bot meetup: 1,500 Luma sign-ups, and the venue moved outdoors](/images/twitter-hots/2026-11-30/05-hangzhou-meetup.jpg)](https://x.com/cgnot996/status/2126865631245140303)

---

## 6. Dax asks: if agents are writing most of the code, should we look at formal verification?

Dax (@thdxr) of OpenCode wrote that his team is producing a lot of heavily agent-written software, but that he does not think any of them have really messed with formal proofs. "Is it actually useful, should we be looking into it?" He later added a joke: he had just used TLA+ to formally verify his app and fix 28 bugs that would never have triggered anyway.

The more practical replies clustered around a familiar split. Formal methods are more useful on paths where order is expensive to get wrong — races, retries, sync, and billing — than on ordinary CRUD and UI, where the cost of a specification often exceeds the bugs it would catch. Others argued that property tests, state machines, and model checking may be a better investment than translating an entire application into a proof language.

**Why it matters**: As more code is written by models, the testing strategy has to change with it. Dax's question is not whether proofs look impressive. It is whether a team that already ships a lot of agent-written software should put formal verification on the short list. The answer is still open, but the thread has already moved onto concrete cases.

**Posts and sources**: [Dax: are formal proofs useful?](https://x.com/thdxr/status/2127093586923528395) · [Dax: TLA+ fixed 28 bugs that would never have triggered](https://x.com/thdxr/status/2127118443015213377)

[![Dax asks whether formal proofs are worth it for a team that ships a lot of agent-written software](/images/twitter-hots/2026-11-30/06-dax-formal-proofs.jpg)](https://x.com/thdxr/status/2127093586923528395)

---

## 7. Perplexity: use Neon to audit code that Claude wrote

The official Perplexity account, AskPerplexity, announced a Teammate called Code Quality Auditor, which uses Gemini 4 Neon to audit AI-built repositories for hidden overrides, bugs, and wasted tokens. Aravind Srinivas quoted the post and wrote that they had built a Teammate that uses Neon to audit code generated by Claude, to catch potential bugs, hidden overrides, or misaligned token usage.

In the official demo, one run traced a 90-day Claude API spend ledger to three config leaks and cut projected annual burn by 66%, recovering 975,000 dollars a year. Those figures come from the company's own demo, not from an independent audit. The official post said it is now live on the web for all Perplexity Computer users. Aravind also posted an add link.

**Why it matters**: Using one model to review the code and spend produced by another has moved from informal advice to a Teammate you can add. Whether those savings show up in someone else's repository still has to be checked.

**Posts and sources**: [AskPerplexity: Code Quality Auditor](https://x.com/AskPerplexity/status/2127163475206218217) · [Aravind: audit Claude-generated code with Neon](https://x.com/AravSrinivas/status/2127165008266318202) · [Add the Teammate](https://www.perplexity.ai/teammates/t/3fe44481-7d17-438c-bd13-c9f0a0c8f68d?source=thread_share)

[![Perplexity launches Code Quality Auditor, which uses Gemini 4 Neon to audit AI-built repositories](/images/twitter-hots/2026-11-30/07-perplexity-auditor.jpg)](https://x.com/AskPerplexity/status/2127163475206218217)

---

## 8. Simon Willison: engineers who spent their careers avoiding management now find that this is the job

Lenny Rachitsky posted a clip from his interview with Simon Willison. In the intro, he wrote that Simon has been a software engineer for 27 years, that 98% of his code over the past six months was written by AI, and that he has never worked harder or felt more intellectually exhausted. The line in the clip is that a lot of engineers spent their careers avoiding the management track, "and suddenly that's what the job is." Lenny's framing is that people with management experience are adapting more easily to working with AI coding agents, and that lifelong individual contributors are more often at sea.

This is an observation from an interview, not a controlled comparison. The 98% figure also comes from the episode's description of Simon's own practice, and should not be treated as everyone's current split. What it states plainly is a role change that is already underway: once the model does most of the typing, the work that remains looks more like breaking down tasks, watching quality, and making calls.

**Why it matters**: There is no shortage of vague arguments about whether programmers will be replaced. This interview lands on a more specific point: not being able to write code does not automatically transfer the job, but people who are used to leading and making trade-offs may adapt to the new division of labor first.

**Posts and sources**: [Lenny: suddenly, that is the job](https://x.com/lennysan/status/2127179231037956572) · [Episode intro: 98% of the code was written by AI in the past six months](https://x.com/lennysan/status/2127139254367338638)

[![A Lenny interview clip: Simon Willison on how AI coding agents turn the work into management](/images/twitter-hots/2026-11-30/08-simonw-managers.jpg)](https://x.com/lennysan/status/2127179231037956572)

---

## 9. Someone has not opened Gmail by hand in about six months

signulll posted a list of how his life has changed over the past year, and it was bookmarked heavily. He wrote that he has not manually checked his email in probably six months, and has literally not opened Gmail; that he rarely browses the "open web" himself, and instead sends interesting links to his agent, which decides what to do and when based on his habits; that most of the software he needs he built with a handful of tools from the big labs; and that almost nothing in his life fails to pass through an LLM first, except for the feeds he still consumes. He said he is an outlier, but that he suspects these patterns will become normal for most people in one form or another. The post quotes Casey Newton's reporting on falling newsletter open rates, and on Substack and Beehiiv having explored a sale, as context for why he thinks the newsletter format is fading.

This is a personal account of a workflow, not a survey. It is worth recording because "email and browsing go through an agent first" is no longer only a demo. Someone is treating it as a stable daily habit.

**Why it matters**: If someone can go six months without opening Gmail, the default assumptions behind products and newsletters start to shift. That does not mean everyone should work this way. It does show that agent workflows are beginning to replace some of the entry points people used to have to watch themselves.

**Posts and sources**: [signulll: how my life has changed](https://x.com/signulll/status/2127145132570902816)

[![signulll: I have not manually checked email in about six months, and I rarely browse the open web myself](/images/twitter-hots/2026-11-30/09-signulll-agent-life.jpg)](https://x.com/signulll/status/2127145132570902816)

---

## 10. Claude Code on mobile still cannot queue messages

Will Depue complained that Claude Code on mobile cannot queue messages. On the desktop or CLI, many people already type the next instruction while the model is still answering; on the phone, the missing queue becomes a serious annoyance. This is a concrete product gap, not a verdict on the model. The post did not come with an official reply, and there is no public timeline for a fix.

**Why it matters**: Once the phone is used for long-running tasks, a queue decides whether you can hand off the next step while you wait for the last one. Without it, mobile looks more like a remote window you have to watch than an agent inbox you can keep stocking with work.

**Posts and sources**: [Will Depue: Claude Code mobile cannot queue messages](https://x.com/willdepue/status/2126924851151819013)

[![Will Depue complains that Claude Code on mobile has no message queue](/images/twitter-hots/2026-11-30/10-claude-code-mobile.jpg)](https://x.com/willdepue/status/2126924851151819013)
