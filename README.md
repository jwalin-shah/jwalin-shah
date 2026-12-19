<picture>
  <source media="(prefers-color-scheme: dark)" srcset="hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="hero-light.svg" />
  <img alt="Jwalin Shah — AI Systems Engineer: agent governance, grounded evaluation, MCP tools, and local inference." src="hero-light.svg" />
</picture>

I design and build reliable AI systems with explicit trust boundaries — formally verified agent execution, post-cutoff grounded evaluation, sandboxed MCP/WASI applications, and zero-network local inference. Every claim below links to public source or recorded test/benchmark evidence.

**[Portfolio & Case Studies](https://jwalin-shah.github.io)** · **[1-Page Résumé (PDF)](https://jwalin-shah.github.io/Jwalin_Shah_Resume.pdf)** · **[LinkedIn](https://linkedin.com/in/jwalin-shah)** · **[Email](mailto:jwalinshah13@gmail.com)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="stats-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="stats-light.svg" />
  <img alt="Verified engineering pillars: agent governance, grounded evaluation, sandboxed MCP and WASI apps, and local Rust, Swift, and C99 systems." src="stats-light.svg" />
</picture>

## Selected Systems by Domain

### 1. Agent Infrastructure, Formal Verification & Sandboxing

| System | Architecture & Technical Scope | Verified Evidence |
| --- | --- | --- |
| [Bridge Architecture](https://github.com/jwalin-shah/bridge-architecture) | Public runnable lease-exclusivity slice (Go 1.26, 8 TLA+ & 2 Dafny specs), macOS Seatbelt `(deny default)` isolation, and fresh-checkout independent verification; runtime stays private. | `77` invariants cataloged; runnable slice passes independent verification |
| [HomeBase](https://github.com/jwalin-shah/homebase) | Local-first owner admission authority (Go 1.26), loopback Ed25519 grant/contract ledger, and durable verification-receipt ingestion routes. | Public source & signed-receipt admission model |
| [WorldLoop](https://github.com/jwalin-shah/worldloop) | Context, resource, and execution compiler that distills open-ended agent trajectories into bounded typed programs. | Reproducible on sanitized fixtures |
| **LifeOps** *(private)* | Personal workflow coordination layer with Mac↔OCI Ed25519 signing broker and single-use SQLite WAL CAS leases. | `1,457+` tests; `-84%` DB compaction (`3.5 GiB → 566 MiB`), `-97.5%` dispatcher RSS |
| **MintMux** *(private)* | Scriptable Go 1.26 PTY terminal multiplexer with embedded `gopher-lua` automation. | `13/13` Go test packages |
| [Axioms](https://github.com/jwalin-shah/axioms) | Machine-readable catalog of systems engineering invariants extracted from production protocols (TCP, PostgreSQL, Linux, TLS) and formal references. | Public invariant catalog |

### 2. Evaluation Harnesses & Grounded Retrieval

| System | Architecture & Technical Scope | Verified Evidence |
| --- | --- | --- |
| **LiveLM / Break The Web** *(private)* | 3-Pillar live web benchmark (600-Q Pillar 1; 50-Q prospective hybrid router; 100-dossier Knowledge Density) and Streamable HTTP ChatGPT MCP Gateway with clean-room `btw-knowledge-measurement-lab`. | `98.7%–99.0%` hybrid router accuracy (`45%–79%` lower cost); `2,191–2,295` verified facts/$1 & `4.95/5` temporal accuracy; `263ms` warm `/api/flash`; `16.0s / $0.0611` Deep Research; `1,099` passing retrieval tests |
| [OfficeQA Arena](https://github.com/jwalin-shah/officeqa-arena) | Grounded numerical QA pipeline over 10k+ U.S. Treasury Bulletin documents across 12 architectural rounds. | `184.5 / 246` (`75.0%`) at `$1.71`; `0%` Python arithmetic error once table/row/column is grounded |
| [Trajectory](https://github.com/jwalin-shah/trajectory) | Cross-runtime TypeScript agent transcript normalizer and schema validator (`@letta-ai/trajectory`). | Public npm-style package & schema suite |

### 3. ChatGPT MCP Studios & Local-First Applications

| System | Architecture & Technical Scope | Verified Evidence |
| --- | --- | --- |
| **LinkTrail** *(private)* | Node 24 / TypeScript 5.9 MCP research reader with single-file React 19 MCP UI, SQLite FTS5 search, pinned-public-DNS SSRF guard, and `interview_session.v1` rubric handoff. | `26/26` tests |
| **Learning OS** *(private)* | Python 3.13 + capability-free `wasi_python` WASI CPython sandbox (`128MB / 8s / 1.5B` fuel), SHA-256 `runner_receipt.v1`, and `strict_lock` FastMCP coding tutor across 17 systems drills. | `25/25` WASI tests |
| [Inbox](https://github.com/jwalin-shah/inbox) | Local-first FastAPI + Textual TUI unifying iMessage, Gmail, Calendar, Drive, Notes, Reminders, and GitHub with local MLX Qwen 3.5 & MLX Whisper. | `2,034` pytest tests |
| [Personal Assistant](https://github.com/jwalin-shah/personal-assistant) | Local-first TypeScript tool-execution runtime with deterministic-first routing and explicit provider fallback. | Public source & deterministic router |
| [Data Connect Framework](https://github.com/jwalin-shah/data-connect-framework) | Schema-driven ingestion, canonical entity modeling, and privacy-safe export pipelines for heterogeneous personal data. | Public schema template (private account data excluded) |

### 4. On-Device ML, Open-Source Rust & Apple Silicon Systems

| System | Architecture & Technical Scope | Verified Evidence |
| --- | --- | --- |
| [Voice Engine Swift](https://github.com/jwalin-shah/voice-engine-swift) | Zero-network macOS dictation engine in native Swift + CoreML Moonshine (ANE+CPU). | `62/62` passing tests (`./bin/test`) |
| [OpenHuman](https://github.com/tinyhumansai/openhuman) | Core Rust & TypeScript contributions on `tinyhumansai/openhuman` (43k+★), including [contact resolution & scoring (#1259)](https://github.com/tinyhumansai/openhuman/pull/1259), [memory namespaces & recall citations (#803)](https://github.com/tinyhumansai/openhuman/pull/803), [capability privacy metadata (#760)](https://github.com/tinyhumansai/openhuman/pull/760), and [segmented chat reconciliation (#1469)](https://github.com/tinyhumansai/openhuman/pull/1469). | `69` merged upstream PRs |
| [M5 Tools](https://github.com/jwalin-shah/m5tools) | Apple Silicon IOKit/AppleSMC thermal control and telemetry suite: C99 `m5fand` sigmoid fan daemon, `m5logd` (`M5LOGv2` binary delta logger), and Go stdlib `m5mon` TUI. | Public README & implementation ([PR #1](https://github.com/jwalin-shah/m5tools/pull/1)) |

## Architecture & Scope Note

- **Target composition boundary:** `Sources → HomeBase admission → Bridge/WASI bounded worker → independent verification → durable receipt`. LifeOps remains an active private composition of separate components rather than a single deployed public cloud service.
- **Private work:** `LifeOps`, `Bridge` runtime, `LiveLM / btw-knowledge-measurement-lab`, `LinkTrail`, `Learning OS`, and `MintMux` remain private and unlinked; proprietary datasets are excluded.
- **Forks & archives:** Personal [jwalin-shah/openhuman](https://github.com/jwalin-shah/openhuman) is an archived fork of [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman); [jwalin-shah/firstmate](https://github.com/jwalin-shah/firstmate) is an upstream fork of [kunchenguid/firstmate](https://github.com/kunchenguid/firstmate).
