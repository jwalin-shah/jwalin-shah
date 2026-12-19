<picture>
  <source media="(prefers-color-scheme: dark)" srcset="hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="hero-light.svg" />
  <img alt="Jwalin Shah — AI systems engineer working on search evaluation, coding agents and local ML." src="hero-light.svg" />
</picture>

I build tools that check AI answers, isolate coding agents and run speech recognition on a Mac. At Break the Web, I work on evaluating live web search.

**[Portfolio & Case Studies](https://jwalin-shah.github.io)** · **[1-Page Résumé (PDF)](https://jwalin-shah.github.io/Jwalin_Shah_Resume.pdf)** · **[LinkedIn](https://linkedin.com/in/jwalin-shah)** · **[Email](mailto:jwalinshah13@gmail.com)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="stats-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="stats-light.svg" />
  <img alt="OfficeQA scored 75% for $1.71. I merged 83 PRs upstream in OpenHuman. HomeBase has 5 Dafny modules that verify with 0 errors. I built offline Mac dictation." src="stats-light.svg" />
</picture>

## Start with these projects

**[OfficeQA Arena](https://github.com/jwalin-shah/officeqa-arena) · Where financial answers go wrong**

I tested 12 ways to answer questions about Treasury Bulletins. A simple grep search beat an 11 GB database. Picking the wrong table, row or column accounted for 48% of failures. My best run scored 184.5/246 for $1.71. [Read the experiments](https://github.com/jwalin-shah/officeqa-arena/blob/2471ed0ce97e03bfc2ed8ad9f8587faab79853cd/README.md).

**[OpenHuman](https://github.com/tinyhumansai/openhuman) · Contributing to an existing agent platform**

My [83 merged PRs](https://github.com/tinyhumansai/openhuman/pulls?q=is%3Apr+author%3Ajwalin-shah+is%3Amerged) include [citations for recalled memories](https://github.com/tinyhumansai/openhuman/pull/803), [contact matching](https://github.com/tinyhumansai/openhuman/pull/1259) and [a fix for disappearing parts of assistant replies](https://github.com/tinyhumansai/openhuman/pull/1469).

**[HomeBase](https://github.com/jwalin-shah/homebase) and [Bridge](https://github.com/jwalin-shah/bridge-architecture) · Can a coding agent certify its own work?**

No. In my design a separate verifier checks the commit in a fresh checkout, and HomeBase keeps a signed, append-only record of who approved what. HomeBase's state reducers are modeled in Dafny, and all 5 modules verify with 0 errors, next to TLA+ specs and Go tests. Bridge's runtime is private. Its public slice is a [TLA+ model and Go tests](https://github.com/jwalin-shah/bridge-architecture/blob/558dade7aa004a7aaf8390451a2138e9cd87b6ed/README.md) for one of the 77 rules I cataloged: each valid lease must have one known owner.

**LiveLM · When should a search system ask for help?**

At Break the Web I replayed 300 saved questions, using Exa Lite only when Flash declined to answer. Accuracy rose from 94.0% with Exa Lite alone to 98.7%. Estimated retrieval and reading costs fell 78.8%. These are private benchmark results. [See the comparison](https://jwalin-shah.github.io/#story-livelm).

## On my Mac

- **[Inbox](https://github.com/jwalin-shah/inbox)** brings eight services into one terminal and runs transcription and autocomplete locally. [Try a fictional example](https://jwalin-shah.github.io/#story-inbox).
- **[Voice Engine](https://github.com/jwalin-shah/voice-engine-swift)** types what I dictate into the focused app. Core ML runs on the Mac without a network call or a clipboard round trip.
- **[M5 Tools](https://github.com/jwalin-shah/m5tools)** reads Apple Silicon sensors through AppleSMC, logs changes in C99 ([m5logd](https://github.com/jwalin-shah/m5tools/tree/main/m5logd), [m5fand](https://github.com/jwalin-shah/m5tools/tree/main/m5fand)) and displays them in a Go terminal monitor ([m5mon](https://github.com/jwalin-shah/m5tools/tree/main/m5mon)).

<details>
<summary>More repositories and attribution</summary>

I also work on [bounded execution](https://github.com/jwalin-shah/worldloop), [systems invariants](https://github.com/jwalin-shah/axioms), [tool routing](https://github.com/jwalin-shah/personal-assistant) and [data ingestion](https://github.com/jwalin-shah/data-connect-framework). In [trajectory](https://github.com/jwalin-shah/trajectory) I added Cursor and Gemini adapters and an enrichment layer to Letta's transcript normalizer ([letta-ai/trajectory](https://github.com/letta-ai/trajectory)).

- **Forks & archives:** Personal [jwalin-shah/openhuman](https://github.com/jwalin-shah/openhuman) is an archived fork of [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman); [jwalin-shah/firstmate](https://github.com/jwalin-shah/firstmate) is an upstream fork of [kunchenguid/firstmate](https://github.com/kunchenguid/firstmate).

</details>
