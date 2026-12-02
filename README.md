# Jwalin Shah

I build reliable AI systems with explicit boundaries: local-first tools, grounded retrieval, safe execution, and independent verification.

[Portfolio](https://jwalin-shah.github.io) · [LinkedIn](https://linkedin.com/in/jwalin-shah) · [Email](mailto:jwalinshah13@gmail.com)

## The system I am building

**LifeOps** is the intended user-facing coordination layer for personal work: one place to describe a task, decide what may happen, route it to a suitable worker, verify the result, and keep a durable record. Its design composes replaceable agents and tools while keeping owner authority explicit.

The intended boundaries are:

| Component | Responsibility |
| --- | --- |
| LifeOps *(private, in progress)* | Request, approval, routing, status, and evidence references across workflows |
| [HomeBase](https://github.com/jwalin-shah/homebase) | Owner decisions, grants, and durable signed receipts |
| agent-os *(private)* | Compile intent into typed workflows and checkable constraints |
| Bridge ([public architecture](https://github.com/jwalin-shah/bridge-architecture)) | Isolated worker execution and independent verification |
| Axioms ([invariant catalogue](https://github.com/jwalin-shah/axioms)) | Reusable engineering invariants and verification guidance |
| Rex *(operator tooling)* | Reconnectable terminal sessions for people and coding agents; it does not provide authorization |

This is a **target composition**, not a claim that all components are integrated or running as one service. The LifeOps work has a hermetic local execution proof; production access, HomeBase/Bridge acceptance, and OCI execution remain unproven.

## Selected projects

- [Bridge Architecture](https://github.com/jwalin-shah/bridge-architecture) — public, runnable assurance slice for leased execution and independent verification.
- [HomeBase](https://github.com/jwalin-shah/homebase) — local-first admission authority and durable signed-receipt source.
- [Axioms](https://github.com/jwalin-shah/axioms) — engineering invariants drawn from production systems and formal sources.
- [Personal Assistant](https://github.com/jwalin-shah/personal-assistant) — local-first assistant runtime with deterministic tool routing and provider choice.
- [Inbox](https://github.com/jwalin-shah/inbox) — local communication and productivity interface over selected personal-data sources.
- [Data Connect Framework](https://github.com/jwalin-shah/data-connect-framework) — privacy-conscious schemas and pipelines for normalizing personal data.
- [Trajectory](https://github.com/jwalin-shah/trajectory) — normalize agent transcripts into validated records for analysis and evaluation.
- [Voice Engine Swift](https://github.com/jwalin-shah/voice-engine-swift) — fully local macOS dictation using Swift and CoreML.
- [OfficeQA Arena](https://github.com/jwalin-shah/officeqa-arena) — grounded financial-document QA evaluation case study.
- [WorldLoop](https://github.com/jwalin-shah/worldloop) — research prototype for compiling workflow context and execution policies.
- [M5 Tools](https://github.com/jwalin-shah/m5tools) — Apple Silicon monitoring and thermal utilities.

## How the pieces fit

The direction is: **personal sources and project repositories → explicit request and owner decision → typed workflow → bounded worker → separate verification → durable receipt and readable status**. Rex can keep a human or agent connected to a terminal during this work. It is an optional session surface; the workflow policy and durable evidence belong in LifeOps and its authority/verification contracts.

## Current state

LifeOps is still being assembled from separate projects. The local proof demonstrates a bounded file operation, independent verification, and restart recovery in a hermetic fixture. It does not demonstrate access to every app or repository, production credentials, a live HomeBase/Bridge loop, or a deployed service.
