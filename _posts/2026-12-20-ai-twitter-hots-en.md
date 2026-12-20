---
layout: post
title: "AI Twitter Hots · 2026-12-20"
categories: AI
description: "A digest of AI coding tools, models, and engineering discussions on X"
keywords: AI coding, Anthropic, Sam McCandlish, MITNC, OpenAI, GPT-6.3 Astra, Codex, Skydive, Grok Bot, PrimeIntellect, INTELLECT-4, vLLM, DeepSeek-V4.1-Flash, Google Antigravity, T3 Code, Claude Code, Ollama, Muse Glimmer 1.5, JetBrains, Junie Local, Qwen4-35B-A3B, Perplexity, Agent Skills, Vercel, Token Pass
lang: en
permalink: /2026/12/20/ai-twitter-hots-en
translation_key: ai-twitter-hots-2026-12-20
issue: 97
item_count: 11
headline: "Anthropic restricts public Claude for LLM pretraining research, sparking backlash and the MITNC license; OpenAI resets Codex limits and opens Skydive to Plus for the holidays; PrimeIntellect open-sources 284B recursive model INTELLECT-4"
highlights:
  - label: "Anthropic restricts LLM research on Claude"
    text: "Anthropic co-founder Sam McCandlish announced blocks on LLM pretraining research starting with the next Opus model and disclosed training changes since Fable 5.2 to slow public models' LLM research gains—while internal research models stay unrestricted—triggering widespread developer pushback and the 'MITNC' license."
  - label: "OpenAI holiday reset & Astra builds"
    text: "OpenAI reset Codex / GPT-6.3 Astra usage limits back to 100% and opened holiday Skydive access for Plus users, alongside viral Astra 6.3 builds including an interactive WebGL film, an 8-hour Unreal demo, and a 3D Civilization-style OpenClaw task tracker."
  - label: "Open-weight & inference milestones"
    text: "PrimeIntellect released MIT-licensed 284B/13B-active recursive language model INTELLECT-4 with day-0 vLLM support; Ollama added one-command Meta Muse Glimmer 1.5; and vLLM documented bitwise-identical DeepSeek-V4.1-Flash logits across GB200 and H200."
products: [Anthropic, Claude, OpenAI, GPT-6.3 Astra, Codex, Skydive, Grok Bot, PrimeIntellect, INTELLECT-4, vLLM, DeepSeek, Google Antigravity, T3 Code, Claude Code, Ollama, Muse Glimmer 1.5, JetBrains, Junie Local, Perplexity, Vercel]
stats:
  - value: "284B / 13B"
    caption: "Total and active parameter count of PrimeIntellect's MIT-licensed recursive language model INTELLECT-4"
  - value: "2,500+"
    caption: "Changes merged from 240 contributors in 6 days for T3 Code 0.1.17"
  - value: "11"
    caption: "Discussions curated in this issue"
stat:
  value: "284B / 13B"
  caption: "Total and active parameter count of PrimeIntellect's MIT-licensed recursive language model INTELLECT-4"
---

Sunday's timeline opened with a fierce clash over open research boundaries and compute economics. Anthropic co-founder and Chief Scientist Sam McCandlish announced tighter restrictions on using public Claude models for AI research—blocking LLM pretraining research starting with the next Opus model and revealing that since Fable 5.2, Anthropic has made training changes to slow how quickly public models improve at LLM research, while leaving its own internal research models unrestricted. The policy immediately drew sharp criticism across engineering and academic circles, prompting inference builders to call for migrating off Claude and inspiring a tongue-in-cheek "MITNC" open-source license explicitly excluding Anthropic.

Elsewhere, major labs and toolmakers rolled out pre-holiday gifts and workflow upgrades. OpenAI reset Codex and GPT-6.3 Astra usage limits back to 100% and opened holiday Skydive access for ChatGPT Plus users, as builders showcased an interactive Mont-Saint-Michel Blender-to-WebGL film, an 8-hour Unreal Engine Wild West demo, and a 3D Civilization-style game built on OpenClaw open loops. Elon Musk spelled out the economic principle behind Grok Bot's usage limits ("break even or allow training") as Grok Bot launched a referral program offering two free weeks for friends and up to $500/month in credits. Google Antigravity shipped `/theme` to turn prompts or screenshots into shareable UI themes and animated wallpapers, while T3 Code 0.1.17 landed over 2,500 changes from 240 contributors in just six days.

Open weights, local execution, and agent engineering practices kept pace just as quickly. PrimeIntellect open-sourced INTELLECT-4—a 284B-total / 13B-active natively trained recursive language model under the MIT license—with day-0 vLLM support, while NVIDIA and Inferact published a vLLM deep dive proving all 480 full-vocabulary tensors of 552B DeepSeek-V4.1-Flash matched bit-for-bit across GB200 and H200. Ollama launched one-command `ollama run muse-glimmer-1.5`, JetBrains spotlighted Junie Local running 35B models with 500K context on 12 GB GPUs, Claude Code shipped Streamer Mode alongside viral E2E and `Stop hook` test-fixing recipes, Perplexity's Mac app added seamless Claude Code and Codex import, and Vercel rolled out a $10 holiday bundle pairing Pro with Token Pass.

## Top Picks

## 1. Anthropic restricts public Claude for LLM pretraining research, sparking backlash and the MITNC license

Anthropic co-founder and Chief Scientist Sam McCandlish announced expanded safeguards on using Claude for AI research. Starting with the next Opus model, Anthropic will visibly block LLM pretraining research, automatically falling back to an earlier Claude model in its apps (with opt-in fallback for API developers). He also disclosed that since Fable 5.2, Anthropic has made training changes that slow how quickly publicly released models improve at LLM research, aiming to keep public models from advancing substantially beyond Opus 5.5 in that domain.

What drew the sharpest pushback was the asymmetry: McCandlish noted that Anthropic's own internal research models do not carry these limits, arguing that internal teams can guard, test, and slow down around discovered "compute multipliers" in ways released models cannot. In parallel, Anthropic is delaying its next major pretraining run by at least six weeks and testing a two-week waiting period before using frontier models on internal capabilities work, while clarifying that everyday coding and non-LLM machine learning (such as finance, recommendation systems, or fraud prevention) are not targeted.

Developer and researcher reaction on X and Hacker News was swift. OpenCode and SST co-founder Dax Raad emphasized that his team's low-cost inference stack was built with heavy LLM-assisted research and optimization, urging teams with influence to move off Claude. Conviction founder Sarah Guo called the Friday-evening move "ladder-pulling" that rapidly alienates open and academic systems researchers, while Theo highlighted the training-slowdown clause in disbelief. Within hours, developers even posted "MITNC"—an MIT-style license for everyone except Anthropic—which quickly climbed Hacker News.

**Why it matters**: When a frontier lab treats AI-assisted systems and model research as a gated internal privilege, engineering teams face vendor-policy risk on top of price and latency—accelerating adoption of open-weight models and multi-provider routing across inference and research infrastructure.

**Sources & links**: [Sam McCandlish: Expanding safeguards on Claude for AI research](https://x.com/Sam_McCandlish/status/2134118897267728668)
[Theo: Highlighting the training slowdown on LLM research](https://x.com/theo/status/2134157863656554565)
[Dax Raad: Reaction to Anthropic's restrictions and call to switch](https://x.com/thdxr/status/2134322394785349721)
[Dax Raad: How LLM-assisted research enabled cheap inference optimizations](https://x.com/thdxr/status/2134326188579471387)
[Sarah Guo: Criticism of Friday-evening ladder-pulling on AI-for-AI research](https://x.com/saranormous/status/2134316631728025785)
[Sarah Guo: Closing off systems research alienates open and academic communities](https://x.com/saranormous/status/2134163747434647753)
[TechCrunch: Anthropic says "We expect this approach to be unpopular"](https://x.com/TechCrunch/status/2134380521035645161)
[Hacker News: Mitnc – MIT for everyone except Anthropic license](https://x.com/newsycombinator/status/2134328062108205469)

[![Sam McCandlish announces expanded Claude restrictions on LLM pretraining research](/images/twitter-hots/2026-12-20/01-anthropic-llm-research-block.jpg)](https://x.com/Sam_McCandlish/status/2134118897267728668)

---

## 2. OpenAI holiday quota reset & rollout: Codex / GPT-6.3 Astra back to 100%, Skydive opens to Plus for the holidays

Responding to community requests, OpenAI Codex lead Thibault Sottiaux announced and rolled out a full holiday usage reset—bringing Codex and GPT-6.3 Astra users back to 100% quota—with DX head Romain Huet encouraging builders to put the weekend reset to work. At the same time, Sam Altman confirmed Skydive for Windows alongside holiday access for ChatGPT Plus subscribers.

Ambitious GPT-6.3 Astra and Codex demos flooded the timeline in parallel. Romain Huet shared an interactive film of Mont-Saint-Michel built by GPT-6.3 Astra in Codex, letting viewers grab the camera mid-flight and glide from a Blender render straight into WebGL exploration. Perplexity CEO Aravind Srinivas revealed Astra 6.3 has surpassed 2T tokens of usage on Perplexity, showcasing an 8-hour Unreal Engine Wild West film demo built for roughly $1,780 in Perplexity Computer credits. YC partner Harj Taggar used Astra 6.3 to turn his growing OpenClaw open loops into a 3D Civilization-style game—drawing a rare retweet from Paul Graham. Power users like Will Depue praised Astra 6.3 Ultra in weekly notes as perhaps the smartest model he has used, while Greg Brockman reported customers seeing individual engineers operate at "20-30x" output when fully leaning into the models.

**Why it matters**: Quota resets and Plus holiday previews do more than drive goodwill—they normalize long-horizon, cross-tool builds spanning Blender, WebGL, Unreal, and desktop automation, pushing engineers further into problem decomposition and interactive review.

**Sources & links**: [Thibault Sottiaux: Announcing the GPT-6.3 Astra holiday quota reset](https://x.com/thsottiaux/status/2134162240869916889)
[Thibault Sottiaux: Quotas back to 100%](https://x.com/thsottiaux/status/2134413765903069224)
[Sam Altman: Skydive for Windows and holiday access for Plus users](https://x.com/sama/status/2134404866571399541)
[Romain Huet: Mont-Saint-Michel interactive Blender-to-WebGL film built with GPT-6.3 Astra in Codex](https://x.com/romainhuet/status/2134115830837526898)
[Aravind Srinivas: Astra 6.3 passes 2T tokens on Perplexity + 8-hour Unreal Wild West demo](https://x.com/AravSrinivas/status/2134261314658726157)
[Harj Taggar: Turning OpenClaw open loops into a 3D Civilization-style game with Astra 6.3](https://x.com/harjtaggar/status/2134376096921739721)
[Paul Graham: Sharing Harj Taggar's 3D task-management game](https://x.com/paulg/status/2134388852693598414)
[Will Depue: Weekly LLM notes praising Astra 6.3 Ultra and Gemini Neon](https://x.com/willdepue/status/2134370790170567099)
[Greg Brockman: Customers seeing "20-30x engineers" emerging](https://x.com/gdb/status/2134104062589333829)

[![Interactive Mont-Saint-Michel film built by GPT-6.3 Astra in Codex](/images/twitter-hots/2026-12-20/02-openai-astra-codex.jpg)](https://x.com/romainhuet/status/2134115830837526898)

---

## 3. Grok Bot: Elon Musk lays out usage-limit economics as referral program offers 2 free weeks and up to $500/month in credits

Addressing community questions about Grok Bot usage limits, Elon Musk laid out a blunt operating principle: either revenue must be at least break-even, or the user must allow Grok to train on the data. Losing money on compute while also being unable to train to improve Grok, he argued, is unsustainable.

On the same day, the official Grok Bot account launched a referral program letting users gift friends two free weeks of Grok Bot while earning up to $500 per month in credits, amplified by team members including Eric Zakariasson.

**Why it matters**: Always-on personal and coding agents multiply per-user token burn, forcing the industry to confront the trade-off between compute subsidies, subscription pricing, and training opt-ins. Putting "pay full cost for zero-training, or share data for subsidized headroom" on the table may become the standard pricing split for heavy-duty agent products.

**Sources & links**: [Elon Musk: Explaining the break-even or training-data principle for Grok Bot limits](https://x.com/elonmusk/status/2134430783687499789)
[Grok Bot: Gift 2 free weeks and earn up to $500/month in credits](https://x.com/bot/status/2134352582831165901)
[Eric Zakariasson: Sharing the Grok Bot 2-week referral program](https://x.com/ericzakariasson/status/2134388946864140407)

[![Grok Bot referral program offering 2 free weeks and up to $500/month in credits](/images/twitter-hots/2026-12-20/03-grok-bot-referral.jpg)](https://x.com/bot/status/2134352582831165901)

---

## 4. PrimeIntellect open-sources 284B recursive model INTELLECT-4 (MIT); vLLM adds day-0 support and proves GB200/H200 bitwise parity on DeepSeek-V4.1-Flash

PrimeIntellect introduced **INTELLECT-4**, an MIT-licensed open-weight model natively trained as a Recursive Language Model (RLM). Built with 284B total parameters and 13B active parameters, it targets long-horizon coding, knowledge work, and multi-agent orchestration. It is available free in Prime Agent, with traces helping train INTELLECT-4.1.

vLLM shipped day-0 support for INTELLECT-4, adding a new `intellect4` tokenizer mode, reasoning and tool parsers, and ready-to-run deployment recipes for B200, H100, H200, B300, and GB200. Separately, vLLM published a joint engineering blog with NVIDIA and Inferact testing whether GB200 and H200 can produce bitwise-identical logits on DeepSeek's 552B **DeepSeek-V4.1-Flash**—finding that all 480 full-vocabulary tensors matched bit-for-bit, while breaking down the engineering trade-offs.

**Why it matters**: A 13B-active MIT-licensed RLM brings recursive planning and long-horizon coding into an affordable open-weight footprint, while bitwise-identical cross-architecture inference on a 552B MoE model is a major win for RL training-inference alignment, deterministic evaluation, and regulated deployments.

**Sources & links**: [PrimeIntellect: Introducing INTELLECT-4, an MIT-licensed 284B/13B recursive language model](https://x.com/PrimeIntellect/status/2134141352564969675)
[vLLM: Day-0 INTELLECT-4 support and multi-GPU deployment recipes](https://x.com/vllm_project/status/2134151216582304212)
[vLLM: NVIDIA and Inferact verify bitwise-identical DeepSeek-V4.1-Flash logits across GB200 and H200](https://x.com/vllm_project/status/2134187873650065601)

[![PrimeIntellect launches open-weight recursive language model INTELLECT-4](/images/twitter-hots/2026-12-20/04-intellect-4-vllm.jpg)](https://x.com/PrimeIntellect/status/2134141352564969675)

---

## 5. Google Antigravity ships `/theme` to turn prompts, mood boards, or screenshots into shareable themes

Google Antigravity rolled out `/theme` inside the app, letting developers type a prompt or drop in a mood board or screenshot to generate a complete, shareable theme package: light and dark palettes, syntax highlighting, and animated Home and Chat wallpapers applied in one click. Varun Mohan echoed the launch, noting how fun theme customization has been inside Antigravity.

**Why it matters**: As raw model performance converges across coding clients, developer surfaces compete on craft, ergonomics, and social shareability. Turning multimodal generation into a native `/theme` command lowers personalization friction while creating built-in community showcase loops.

**Sources & links**: [Google Antigravity: Build and share custom themes with /theme](https://x.com/antigravity/status/2134374159211741691)
[Varun Mohan: Sharing Antigravity custom theme customization](https://x.com/_mohansolo/status/2134405822805684345)

[![Google Antigravity introduces /theme custom themes and animated wallpapers](/images/twitter-hots/2026-12-20/05-antigravity-theme.jpg)](https://x.com/antigravity/status/2134374159211741691)

---

## 6. T3 Code 0.1.17 ships with 2,500+ changes from 240 contributors in 6 days, voice notes, and 500+ perf wins

Theo cut **T3 Code 0.1.17**, celebrating over 2,500 changes from 240 contributors in just six days. Working with Gemini Neon and GPT-6.3 Astra, he landed more than 500 performance improvements aimed at making the desktop coding client feel noticeably smoother.

The release packs a dense list of quality-of-life upgrades: "Voice notes" that send raw audio straight to the model without transcription; pinning distinct GitHub accounts per repository; opening remote Linux terminal links inside the thread's browser; improved cross-machine worktree and environment migration; Broadcast mode for screen recorders; `/fork`, `Ctrl+Tab` recent-thread switching, environment sidebar filters, and a "Needs you" thread status; `:` expansion for local skills; background MCP sign-in refresh; scheduled tasks that steer into active turns; and tab-complete suggestions for Pi and ACP agents. Theo also shared a video demo of a new agent skill he built.

**Why it matters**: Merging 2,500+ changes across 240 contributors in six days illustrates how fast AI-assisted open-source velocity has become—and features like "Needs you" status, remote worktree portability, and background MCP token refresh show coding clients maturing into true multi-session agent workspaces.

**Sources & links**: [Theo: T3 Code 0.1.17 release notes and 2,500+ changes](https://x.com/theo/status/2134132514877030684)
[Theo: Demoing a new agent skill](https://x.com/theo/status/2134164303947460643)

[![T3 Code 0.1.17 release highlights](/images/twitter-hots/2026-12-20/06-t3-code-0117.jpg)](https://x.com/theo/status/2134132514877030684)

---

## 7. Claude Code updates & workflows: Streamer Mode goes live alongside E2E `/verify` skills and exit-code-2 `Stop` hooks

Claude Code team member Thariq announced that **Streamer Mode** is now live to help protect sensitive details during demos and livestreams—joking that the model is already reluctant enough to print secrets that users may barely notice it, while inviting feedback on what the sidebar should hide.

On the engineering-workflow side, Addy Osmani shared two immediately practical Claude Code patterns. First, wrapping end-to-end (E2E) user journeys into a repo skill—using `/run` to launch and drive the app, `/verify` to run a verification loop, and `/run-skill-generator` to teach Claude how to build and start the project—so real browser checks run before every commit. Second, configuring a **`Stop` hook** in `.claude/settings.json` to run fast tests, type checks, and linters whenever Claude tries to finish: the crucial trick is returning **exit code `2`** (not the usual `1`) with errors on stderr so Claude Code actually sends the agent back to fix failures, capped at under a minute, skipped when no code changed, and bounded to three retries.

**Why it matters**: Instructions in `CLAUDE.md` can drift in long sessions, whereas a deterministic exit-code-2 `Stop` hook paired with an E2E `/verify` skill enforces a hard harness-level quality gate that refuses to accept broken code.

**Sources & links**: [Thariq: Streamer Mode is live in Claude Code](https://x.com/trq212/status/2134383291226787907)
[Addy Osmani: Using /run and /verify skills for Claude Code E2E testing](https://x.com/addyosmani/status/2134195032739754184)
[Addy Osmani: Configuring an exit-code-2 Stop hook to auto-fix failing tests](https://x.com/addyosmani/status/2134453729986560380)

[![Claude Code Streamer Mode launch](/images/twitter-hots/2026-12-20/07-claude-code-streamer-e2e.jpg)](https://x.com/trq212/status/2134383291226787907)

---

## 8. Local open-weight coding models gain momentum: Ollama ships Meta Muse Glimmer 1.5, JetBrains spotlights 500K-context 35B models on 12 GB GPUs

Following Meta's Apache 2.0 release of **Muse Glimmer 1.5**, Ollama rolled out instant local support via `ollama run muse-glimmer-1.5`, bringing the 30B local coding and agentic model to Macs and consumer GPUs with zero setup friction.

In parallel, JetBrains highlighted **Junie Local** (released December 17), which runs 35B-class coding models—including Alibaba's `Qwen4-35B-A3B` and Thinking Machines' `Inkling-2-Mini`—locally on 12 GB NVIDIA GPUs with under 20 GiB RAM, up to 500K context, and coding quality matching the FP8 server baseline on JetBrains' internal benchmark.

**Why it matters**: Between one-command Ollama support for Meta's 30B Apache 2.0 model and JetBrains squeezing 35B/500K-context models onto 12 GB consumer cards near FP8 fidelity, local coding models are moving well past autocomplete into serious repo-scale, privacy-preserving engineering.

**Sources & links**: [Ollama: Run Apache 2.0 30B coding model muse-glimmer-1.5 locally](https://x.com/ollama/status/2134403535123231102)
[JetBrains: Highlighting Junie Local's 35B / 500K-context performance on 12 GB GPUs](https://x.com/jetbrains/status/2134206058747117754)
[Junie AI: Dec 17 Junie Local release with Qwen4-35B-A3B and Inkling-2-Mini](https://x.com/junie_ai/status/2133615824258687444)

[![Ollama adds one-command support for Meta Muse Glimmer 1.5](/images/twitter-hots/2026-12-20/08-ollama-muse-glimmer.jpg)](https://x.com/ollama/status/2134403535123231102)

---

## 9. Perplexity expands coding & multi-model orchestration: Mac app imports Claude Code / Codex, Orchestrator API adds Gemini Helium

Perplexity pushed deeper into developer and multi-model workflows. CEO Aravind Srinivas announced that the Perplexity Mac app can now import existing **Claude Code** and **Codex** setups so developers can pick up seamlessly—and switch underlying models such as Gemini Helium or Neon without breaking their workflow.

On the API side, Perplexity's Agent API and Orchestrator API added **Gemini Helium** (alongside Neon and Carbon) with a 1M-token context window priced identically to Gemini 4 Hydrogen for high-volume coding and parallel subagents, plus multimodal additions including Seedance, GPT Image, and Nano Banana. Srinivas also highlighted how research firms like SemiAnalysis collaborate with Perplexity Computer directly inside Slack.

**Why it matters**: Importing Claude Code and Codex setups directly removes switching costs, turning multi-model orchestration into a low-friction layer over existing developer habits—a compelling hedge whenever a single model vendor changes pricing or policy.

**Sources & links**: [Aravind Srinivas: Import Claude Code and Codex setups into Perplexity Mac app](https://x.com/AravSrinivas/status/2134352605853954397)
[9to5Mac: Perplexity for Mac adds Codex and Claude Code setup import](https://x.com/9to5mac/status/2134346968423936477)
[Perplexity Developers: Gemini Helium live on Agent API and Orchestrator API](https://x.com/perplexitydevs/status/2134106718498099528)
[Aravind Srinivas: Seedance, GPT Image, and Nano Banana added to Orchestrator API](https://x.com/AravSrinivas/status/2134318553922670748)
[Aravind Srinivas: How SemiAnalysis works with Perplexity Computer on Slack](https://x.com/AravSrinivas/status/2134103373896876393)

[![Gemini Helium arrives on Perplexity Agent API and Orchestrator API](/images/twitter-hots/2026-12-20/09-perplexity-orchestrator.jpg)](https://x.com/perplexitydevs/status/2134106718498099528)

---

## 10. Agent engineering craft & verification: `/first-principles` skill, top Agent Skills breakdown, persistent-agent patterns, and TLA+/Lean checks

Practitioners shared a wave of concrete patterns for turning coding agents into dependable engineering partners. Developer Chen Cheng (`@chenchengpro`) published a **`/first-principles`** skill that pushes agents to break problems down to fundamental truths and challenge hidden assumptions inherited from copied solutions, while ByteByteGo's Alex Xu released a six-minute breakdown of the 12 most-starred Agent Skills.

On architecture and correctness, LangChain CEO Harrison Chase and team outlined five recurring UX patterns for building **persistent agents**, with Chase framing the industry arc as "2025: maximizing agent quality, 2026: minimizing agent cost, 2027: maximizing agent security." Meanwhile, AI Engineer featured SpaceX AI engineer Lauren Tan (`@poteto`) arguing that teams should spend the majority of their tokens on verification—combining TLA+, Lean formal verification, and UI tests to catch subtle agent-generated bugs early.

**Why it matters**: As code generation approaches zero marginal cost, engineering leverage shifts toward reusable reasoning abstractions (Skills), durable interaction patterns, and rigorous automated verification (TLA+, Lean, and UI test harnesses).

**Sources & links**: [Chen Cheng: /first-principles Agent Skill for breaking down stuck problems](https://x.com/chenchengpro/status/2134192547715289511)
[Alex Xu: The 12 Most Starred Agent Skills Explained in 6 Minutes](https://x.com/alexxubyte/status/2134317834838950210)
[Harrison Chase: 5 common patterns for building persistent agents](https://x.com/hwchase17/status/2134369402581864947)
[Nikhil Drezner: Persistent agent UX patterns thread](https://x.com/ndrezn/status/2134335659980521886)
[AI Engineer: Lauren Tan of SpaceX AI on spending tokens on TLA+, Lean, and UI verification](https://x.com/aiDotEngineer/status/2134378237711241729)

[![The 12 Most Starred Agent Skills Explained in 6 Minutes](/images/twitter-hots/2026-12-20/10-agent-skills-verify.jpg)](https://x.com/alexxubyte/status/2134317834838950210)

---

## 11. Vercel launches $10 holiday Pro + Token Pass bundle as CEO notes "designers now ship a lot of code"

Following its zero-data-retention Token Pass rollout, Vercel introduced a **$10 holiday bundle** (valid through January 3 for eligible accounts) combining a month of Vercel Pro ($20 in Pro credits plus a free domain) with Token Pass (up to $100 in model tokens), slashing the cost of shipping holiday side projects end-to-end.

On the same day, Vercel CEO Guillermo Rauch reflected on Vercel Wrapped data, remarking on how dramatically AI has reshaped design teams: "Designers now ship code. A lot of it."

**Why it matters**: Bundling up to $100 in model tokens with cloud hosting and a domain for $10 turns infrastructure providers into subsidized on-ramps for AI-native full-stack building—just as designers armed with coding agents permanently expand who ships production PRs.

**Sources & links**: [Vercel Developers: $10 holiday bundle with Vercel Pro, up to $100 Token Pass, and a free domain](https://x.com/vercel_dev/status/2134373744030146685)
[Guillermo Rauch: Sharing Vercel's $10 holiday Pro + Token Pass bundle](https://x.com/rauchg/status/2134396859146019225)
[Guillermo Rauch: Vercel Wrapped shows designers now shipping substantial production code](https://x.com/rauchg/status/2134366696794464481)

[![Vercel launches $10 holiday Pro + Token Pass bundle](/images/twitter-hots/2026-12-20/11-vercel-holiday-bundle.jpg)](https://x.com/vercel_dev/status/2134373744030146685)
