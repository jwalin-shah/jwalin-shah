<picture>
  <source media="(prefers-color-scheme: dark)" srcset="hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="hero-light.svg" />
  <img alt="Jwalin Shah — AI systems engineer working on search evaluation, coding agents and local ML." src="hero-light.svg" />
</picture>

I evaluate live web search at Break the Web. I also build ChatGPT apps, experiment with Gemma and work on ways to give an agent a task without losing track of what it did.

**[Portfolio & Case Studies](https://jwalin-shah.github.io)** · **[Download résumé (PDF)](https://raw.githubusercontent.com/jwalin-shah/jwalin-shah/main/Jwalin_Shah_Resume_General.pdf)** · **[LinkedIn](https://linkedin.com/in/jwalin-shah)** · **[Email](mailto:jwalinshah13@gmail.com)**

## What I’m building

**LifeOps** · I’m building a personal workspace for delegating work to agents. If I ask for a code change and the worker times out, I want to know whether it started, what changed and whether it’s safe to retry. I’m connecting [HomeBase](https://github.com/jwalin-shah/homebase) for approvals with [Bridge](https://github.com/jwalin-shah/bridge-architecture) for independent checks.

**ChatGPT apps and plugins** · I built **[LinkTrail](https://github.com/jwalin-shah/linktrail)** (**Built for ChatGPT Hackathon**, Dec 2026) to read papers inside ChatGPT and keep each question attached to the passage that prompted it. **[Learning OS](https://github.com/jwalin-shah/learning-os)** turns those research briefs into coding practice with sandboxed WASI Python tests. At Break the Web, I built a **LiveLM** ChatGPT plugin for searching news and following how a story changes.

## Gemma and hackathons

| Project | What I explored |
| --- | --- |
| **Gemma 4 Good** · Kaggle hackathon | Could one question connect a restaurant mentioned in a text, a menu photo and a free evening? I built local data connectors for a prototype on top of my Inbox stack. |
| [GemmaBot](https://github.com/jwalin-shah/gemmabot) · Gemma 4 / Cerebras hackathon | I connected Gemma 4 to a simulated robot arm and built a viewer to compare its proposed moves with human demonstrations. |
| [Squat Coach](https://github.com/jwalin-shah/squat-coach) · Standalone prototype | I paired pose tracking and movement rules with a local Gemma model for on-device coaching feedback. |
| [AGI House](https://github.com/jwalin-shah/agihouse) · AGI House hackathon | I built an assistant that turns speech into proposed actions on Even Realities G2 glasses. |
| [WorldLoop](https://github.com/jwalin-shah/worldloop) · CoreWeave Hacks | I turned agent runs into smaller workflows that can be replayed on sample data. |
| [RoboReplan](https://github.com/jwalin-shah/robo-replan) · OpenEnv hackathon | I built a tabletop environment where a robot revises its plan after seeing what its last move actually did. |
| [TrueConsent](https://github.com/Advittt/TrueConsent) · HackerSquad YC Agent Hack Day | I co-built a medical consent-form and claim-appeal assistant to help patients understand billing denials in plain English. |
| [Proof-of-Action](https://github.com/jwalin-shah/proof-of-action) · Ship to Prod 2026 | I built a personal AI agent with a four-layer privacy firewall so private context cannot leak into public execution proofs. |

## Engineering case studies

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="stats-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="stats-light.svg" />
  <img alt="OfficeQA scored 75% for $1.71. I merged 83 PRs upstream in OpenHuman. HomeBase models agent decisions in five Dafny modules. I built offline Mac dictation." src="stats-light.svg" />
</picture>

**[OfficeQA Arena](https://github.com/jwalin-shah/officeqa-arena) · Where financial answers go wrong**

I tested 12 ways to answer questions about Treasury Bulletins. A simple grep search beat an 11 GB database. In [15 of the 31 failed traces I reviewed](https://github.com/jwalin-shah/officeqa-arena/blob/2471ed0ce97e03bfc2ed8ad9f8587faab79853cd/docs/RESEARCH_REPORT.md), the agent picked the wrong table, row or column. My best run scored 184.5/246 for $1.71. [Read the experiments](https://github.com/jwalin-shah/officeqa-arena/blob/2471ed0ce97e03bfc2ed8ad9f8587faab79853cd/README.md).

**[OpenHuman](https://github.com/tinyhumansai/openhuman) · Contributing to an existing agent platform**

My [83 merged PRs](https://github.com/tinyhumansai/openhuman/pulls?q=is%3Apr+author%3Ajwalin-shah+is%3Amerged) include [citations for recalled memories](https://github.com/tinyhumansai/openhuman/pull/803), [contact matching](https://github.com/tinyhumansai/openhuman/pull/1259) and [a fix for disappearing parts of assistant replies](https://github.com/tinyhumansai/openhuman/pull/1469).

**[HomeBase](https://github.com/jwalin-shah/homebase) and [Bridge](https://github.com/jwalin-shah/bridge-architecture) · When can an agent safely try again?**

When a connection drops after an agent submits a request, a second attempt could repeat the action. I modeled [when to retry, look up the result or ask a person](https://github.com/jwalin-shah/homebase/blob/9a25e652df45095af167de3a61bd23f59a8c4b88/verification/dafny/EffectReducer.dfy) across five Dafny modules in HomeBase. Its Go ledger records approvals and signed receipts.

Bridge checks proposed changes in a separate checkout. The runtime is private, but you can [run the TLA+ model and Go tests](https://github.com/jwalin-shah/bridge-architecture/blob/558dade7aa004a7aaf8390451a2138e9cd87b6ed/README.md) for one rule. Each valid lease must have one known owner.

**LiveLM · When should a search system ask for help?**

At Break the Web I replayed 300 saved questions, using Exa Lite only when Flash declined to answer. Accuracy rose from 94.0% with Exa Lite alone to 98.7%. Estimated retrieval and reading costs fell 78.8%. [See the comparison](https://jwalin-shah.github.io/#story-livelm).

## On my Mac

- **[Inbox](https://github.com/jwalin-shah/inbox)** brings eight services into one terminal and runs transcription and autocomplete locally. [Try a fictional example](https://jwalin-shah.github.io/#story-inbox).
- **[Voice Engine](https://github.com/jwalin-shah/voice-engine-swift)** types what I dictate into the focused app. Core ML transcribes locally. [Paster](https://github.com/jwalin-shah/voice-engine-swift/blob/main/Sources/VoiceEngine/Paster.swift) puts the transcript on the clipboard and sends Command-V.
- **[M5 Tools](https://github.com/jwalin-shah/m5tools)** reads Apple Silicon sensors through AppleSMC, logs changes in C99 ([m5logd](https://github.com/jwalin-shah/m5tools/tree/main/m5logd), [m5fand](https://github.com/jwalin-shah/m5tools/tree/main/m5fand)) and displays them in a Go terminal monitor ([m5mon](https://github.com/jwalin-shah/m5tools/tree/main/m5mon)).

<details>
<summary>Preview the Inbox walkthrough with fictional data</summary>

<a href="https://jwalin-shah.github.io/#story-inbox"><img src="inbox-example.png" alt="Portfolio demo showing a fictional GitHub review alongside Gmail and Calendar in the Inbox walkthrough." /></a>

</details>

<details>
<summary>More repositories and attribution</summary>

Previously at **Skild AI**, I led data operations across five robotic platforms and supported 25+ live Series C investor demos. I also build **[MintMux](https://github.com/jwalin-shah/mintmux)** (a Go PTY multiplexer with Lua scripting), [systems invariants](https://github.com/jwalin-shah/axioms), [tool routing](https://github.com/jwalin-shah/personal-assistant) and [data ingestion](https://github.com/jwalin-shah/data-connect-framework). In [trajectory](https://github.com/jwalin-shah/trajectory) I added Cursor and Gemini adapters and an enrichment layer to Letta's transcript normalizer ([letta-ai/trajectory](https://github.com/letta-ai/trajectory)).

- **Forks & archives:** Personal [jwalin-shah/openhuman](https://github.com/jwalin-shah/openhuman) is an archived fork of [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman); [jwalin-shah/firstmate](https://github.com/jwalin-shah/firstmate) is an upstream fork of [kunchenguid/firstmate](https://github.com/kunchenguid/firstmate).

</details>
