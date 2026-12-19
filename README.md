<picture>
  <source media="(prefers-color-scheme: dark)" srcset="hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="hero-light.svg" />
  <img alt="Jwalin Shah — Reliable agent systems, measured end to end." src="hero-light.svg" />
</picture>

# Jwalin Shah

I build reliable AI systems with explicit boundaries: local-first tools, grounded retrieval, safe execution, and independent verification.

[Portfolio](https://jwalin-shah.github.io) · [LinkedIn](https://linkedin.com/in/jwalin-shah) · [Email](mailto:jwalinshah13@gmail.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="stats-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="stats-light.svg" />
  <img alt="Capability strip: public source, local dictation, a public assurance slice, and unpublished private work." src="stats-light.svg" />
</picture>

## The system I am building

**LifeOps** is the intended user-facing coordination layer for personal work: one place to describe a task, decide what may happen, route it to a suitable worker, verify the result, and keep a durable record. Its design composes replaceable agents and tools while keeping owner authority explicit.

The intended boundaries are:

| Component | Responsibility |
| --- | --- |
| LifeOps *(private, in progress)* | Request, approval, routing, status, and evidence references across workflows |
| [HomeBase](https://github.com/jwalin-shah/homebase) | flagship. Owner decisions, grants, and durable signed receipts, as the public README describes them. Loopback admission is not a production deploy claim. |
| agent-os *(private, unpublished)* | Private work. No implementation contents are stated here. |
| Bridge ([public architecture](https://github.com/jwalin-shah/bridge-architecture)) | flagship. Public architecture and one assurance slice. The runtime implementation remains private. |
| Axioms ([invariant catalogue](https://github.com/jwalin-shah/axioms)) | supporting. Engineering invariants drawn from public systems and formal sources. Corpus counts are not repeated here. |

This is a **target composition**, not a claim that the components are integrated or running as one service. Production access, HomeBase/Bridge acceptance, OCI execution, and a public execution proof are unverified. This page does not upgrade any of those.

Dispositions were applied from `g1-inventory/inventory.json` sha256 `b6e56f99d82cabaacc6eb2a417b64197a596a04b1917c29b2a9c8266b87618f6`.

## flagship

- [WorldLoop](https://github.com/jwalin-shah/worldloop) — flagship. The README describes a compiler that turns open-ended agent behavior into a smaller typed program. The public demo text says sanitized fixtures. No OCI or production deployment is claimed.
- [HomeBase](https://github.com/jwalin-shah/homebase) — flagship. Local-first admission authority and durable signed receipts. Not a production deploy claim.
- [Inbox](https://github.com/jwalin-shah/inbox) — flagship. Privacy-first local inbox over personal communication sources, as the README describes it.
- [Personal Assistant](https://github.com/jwalin-shah/personal-assistant) — flagship. Local-first assistant runtime with deterministic tool routing and provider choice.
- [Voice Engine Swift](https://github.com/jwalin-shah/voice-engine-swift) — flagship. Fully local macOS dictation using Swift and CoreML. The README records that tests pass (`./bin/test` — 62/62). Rates that are absent from the README are omitted.
- [Bridge Architecture](https://github.com/jwalin-shah/bridge-architecture) — flagship. Public, runnable assurance slice for leased execution and independent verification. The runtime stays private.

## research_prototype

- [OfficeQA Arena](https://github.com/jwalin-shah/officeqa-arena) — research_prototype. Public grounded financial-document QA case study. The recorded score stays in that README.

## supporting

- [Trajectory](https://github.com/jwalin-shah/trajectory) — supporting. Normalizes agent transcripts into validated records. It is not a flagship.
- [Axioms](https://github.com/jwalin-shah/axioms) — supporting. Engineering invariants from public systems and formal sources. Corpus counts are not printed.
- [M5 Tools](https://github.com/jwalin-shah/m5tools) — supporting. The README says a one-line system description is still coming.

## consolidate

- [Data Connect Framework](https://github.com/jwalin-shah/data-connect-framework) — consolidate. Public schema template for the Personal Data Engine. The README excludes private account data.

## historical

Merged pull requests on [OpenHuman](https://github.com/tinyhumansai/openhuman) include [contact resolution and scoring](https://github.com/tinyhumansai/openhuman/pull/1259), [memory namespaces and recall citations](https://github.com/tinyhumansai/openhuman/pull/803), [capability privacy metadata](https://github.com/tinyhumansai/openhuman/pull/760), and [segmented chat reconciliation](https://github.com/tinyhumansai/openhuman/pull/1469). No pull-request total is stated here.

The personal fork [jwalin-shah/openhuman](https://github.com/jwalin-shah/openhuman) is historical: an archived fork of `tinyhumansai/openhuman`. It is not current work.

## upstream_fork

[firstmate](https://github.com/jwalin-shah/firstmate) is an upstream_fork of [kunchenguid/firstmate](https://github.com/kunchenguid/firstmate). It is not original work.

## Selected December 2026 work

### Break The Web / LiveLM 3-Pillar Benchmark & ChatGPT MCP Gateway *(private)*

- **3-Pillar Benchmark (Dec 18, 2026):** 600-Q Pillar 1 benchmark and 50-Q live prospective hybrid router achieving **98.7%–99.0%** accuracy at **45%–79%** lower cost.
- **Knowledge Density:** 100-dossier evaluation measuring **2,191–2,295** verified facts/$1 and **4.95/5** temporal accuracy.
- **Latency & Cost:** Deep Research **16.0s / $0.0611** vs **88.9s / 9.5m**; **263ms** warm `/api/flash`.
- **Verification & Lab:** `1,099` retrieval tests in `livelm-retrieval` and clean-room `btw-knowledge-measurement-lab`.

### ChatGPT & MCP Applications *(private)*

- **LinkTrail** — Node 24 / TypeScript 5.9 MCP research reader with single-file React 19 MCP UI, SQLite FTS5, pinned-DNS SSRF guard, and `interview_session.v1` (`26/26` tests).
- **Learning OS** — Python 3.13 + `wasi_python` WASI CPython sandbox with SHA-256 `runner_receipt.v1` and `strict_lock` FastMCP tutor across 17 drills (`25/25` WASI tests).

### Agent Infrastructure & Systems

- **LifeOps** *(private)* — `1,457+` tests; Mac↔OCI Ed25519 broker with single-use SQLite WAL CAS leases; `3.5 GiB → 566 MiB` (`-84%`) DB compaction and `-97.5%` dispatcher RSS.
- **HomeBase & Bridge** *(Bridge runtime private; [HomeBase](https://github.com/jwalin-shah/homebase) & [Bridge Architecture](https://github.com/jwalin-shah/bridge-architecture) public)* — Go 1.26, Ed25519, Dafny reducers, 8 TLA+ & 2 Dafny specs, Seatbelt `(deny default)`.
- **MintMux** *(private)* — Go 1.26 PTY multiplexer with `gopher-lua`.
- **[Inbox](https://github.com/jwalin-shah/inbox)** — `2,034` pytest tests.
- **[Voice Engine Swift](https://github.com/jwalin-shah/voice-engine-swift)** — Moonshine CoreML ANE+CPU, `62/62` tests (`./bin/test`).
- **[OfficeQA Arena](https://github.com/jwalin-shah/officeqa-arena)** — `184.5/246` (75.0%) @ `$1.71`.

## Private work

Private repositories (`LifeOps`, `Bridge` runtime, `LiveLM` / `btw-knowledge-measurement-lab`, `LinkTrail`, `Learning OS`, `MintMux`, `agent-os`) remain unlinked and proprietary datasets are omitted.

## How the pieces fit

The intended direction is: personal sources and project repositories, then an explicit request and owner decision, then a typed workflow, then a bounded worker, then separate verification, then a durable receipt. That is a design target. It is not a statement that the loop runs as one service.

## Current state

LifeOps is still a private composition of separate projects. Production access, a live HomeBase/Bridge loop, OCI execution, and a published execution proof are unverified.
