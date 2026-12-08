# Jwalin Shah

I build reliable AI systems with explicit boundaries: local-first tools, grounded retrieval, safe execution, and independent verification.

[Portfolio](https://jwalin-shah.github.io) · [LinkedIn](https://linkedin.com/in/jwalin-shah) · [Email](mailto:jwalinshah13@gmail.com)

## The system I am building

**LifeOps** is the intended user-facing coordination layer for personal work: one place to describe a task, decide what may happen, route it to a suitable worker, verify the result, and keep a durable record. Its design composes replaceable agents and tools while keeping owner authority explicit.

The intended boundaries are:

| Component | Responsibility |
| --- | --- |
| LifeOps *(private, in progress)* | Request, approval, routing, status, and evidence references across workflows |
| [HomeBase](https://github.com/jwalin-shah/homebase) | Owner decisions, grants, and durable signed receipts, as the public README describes them. Loopback admission is not a production deploy claim. |
| agent-os *(private, unpublished)* | Private work. No implementation contents are stated here. |
| Bridge ([public architecture](https://github.com/jwalin-shah/bridge-architecture)) | Public architecture and one assurance slice. The runtime implementation remains private. |
| Axioms ([invariant catalogue](https://github.com/jwalin-shah/axioms)) | Engineering invariants drawn from public systems and formal sources. Corpus counts are not repeated here. |

This is a **target composition**, not a claim that the components are integrated or running as one service. Production access, HomeBase/Bridge acceptance, OCI execution, and a public execution proof are unverified. This page does not upgrade any of those.

## Selected public projects

Original public repositories checked with `gh repo view` for this revision. No inventory disposition file was available.

- [OfficeQA Arena](https://github.com/jwalin-shah/officeqa-arena) — public grounded financial-document QA case study. The recorded score stays in that README.
- [Voice Engine Swift](https://github.com/jwalin-shah/voice-engine-swift) — fully local macOS dictation using Swift and CoreML. Rates that are absent from the README are omitted.
- [Bridge Architecture](https://github.com/jwalin-shah/bridge-architecture) — public, runnable assurance slice for leased execution and independent verification. The runtime stays private.
- [HomeBase](https://github.com/jwalin-shah/homebase) — local-first admission authority and durable signed receipts. Not a production deploy claim.
- [Trajectory](https://github.com/jwalin-shah/trajectory) — normalizes agent transcripts into validated records.
- [Personal Assistant](https://github.com/jwalin-shah/personal-assistant) — local-first assistant runtime with deterministic tool routing and provider choice.
- [Inbox](https://github.com/jwalin-shah/inbox) — local communication interface over selected personal-data sources.
- [Data Connect Framework](https://github.com/jwalin-shah/data-connect-framework) — public schemas and pipelines. The README excludes private account data.
- [Axioms](https://github.com/jwalin-shah/axioms) — engineering invariants from public systems and formal sources.
- [WorldLoop](https://github.com/jwalin-shah/worldloop) — research prototype for compiling workflow context. The README describes sanitized fixtures. No OCI or production deployment is claimed.
- [M5 Tools](https://github.com/jwalin-shah/m5tools) — Apple Silicon monitoring utilities. The README describes the repository as actively maintained.

## Upstream work and forks

Merged pull requests on [OpenHuman](https://github.com/tinyhumansai/openhuman) include [contact resolution and scoring](https://github.com/tinyhumansai/openhuman/pull/1259), [memory namespaces and recall citations](https://github.com/tinyhumansai/openhuman/pull/803), [capability privacy metadata](https://github.com/tinyhumansai/openhuman/pull/760), and [segmented chat reconciliation](https://github.com/tinyhumansai/openhuman/pull/1469). No pull-request total is stated here.

The personal fork [jwalin-shah/openhuman](https://github.com/jwalin-shah/openhuman) is an archived fork of `tinyhumansai/openhuman`. It is not current work.

[firstmate](https://github.com/jwalin-shah/firstmate) is a fork of [kunchenguid/firstmate](https://github.com/kunchenguid/firstmate). It is not original work.

## Private work

One knowledge-measurement effort is private unpublished work. Results, datasets, and runtime details are omitted.

## How the pieces fit

The intended direction is: personal sources and project repositories, then an explicit request and owner decision, then a typed workflow, then a bounded worker, then separate verification, then a durable receipt. That is a design target. It is not a statement that the loop runs as one service.

## Current state

LifeOps is still a private composition of separate projects. Production access, a live HomeBase/Bridge loop, OCI execution, and a published execution proof are unverified.
