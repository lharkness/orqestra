# Orqestra

Orqestra is a model-based development project. Its purpose is to make an explicit application model the durable, reviewable source of application intent, then use that model to guide deterministic execution, implementation generation, and independent verification.

## Status

**M0 — project constitution and working agreements.** This repository is being established around a small, technology-independent model language. The M1 goal is a minimal executable Todo vertical slice. M1 does not include AI generation or infrastructure integration.

## Accepted principles

1. The model is authoritative for application intent.
2. Organization Profiles are first-class, reusable, inheritable, with governed exceptions.
3. Logical application components are distinct from physical deployment units.
4. Behavior expressed through the model and its tests is authoritative. Generated implementation may be replaced when tests and applicable independent verification pass.

## Architecture at a glance

The intended flow is Application Model + Organization Profiles + Target Profiles + Technology Providers → resolution → generation → independent verification. UI semantic intent is expressed separately from visual design profiles. Governance controls profile inheritance, exceptions, contracts, and changes. External capabilities are represented through explicit contracts.

A generation run produces a candidate. It does not automatically replace accepted output. Generation manifests and fingerprints support traceability and incremental regeneration; accepted outputs are preserved. Expert-authored artifacts have explicit ownership. Accepted, version-controlled source must support reproducible builds. Deterministic model execution is distinct from nondeterministic AI generation; byte-identical AI output is not promised.

## M1 scope

M1 defines the minimal DSL and in-memory runtime, then demonstrates them with a Todo application including an entity, command, query, event, workflow, and model-level tests. It excludes AI generation, databases, Kafka, cloud services, authentication-provider integration, and infrastructure implementation.

## Project documents

- [DESIGN.md](DESIGN.md) — architecture, boundaries, and governance.
- [MODEL-SPEC.md](MODEL-SPEC.md) — proposed M1 language and runtime contract.
- [ROADMAP.md](ROADMAP.md) — M0, M1, and later evolution.
- [AGENTS.md](AGENTS.md) — contributor and AI-agent working agreements.
- [WORKLOG.md](WORKLOG.md) — current status and progress.
- [DECISIONS/](DECISIONS/README.md) — ADR index and conventions.

## Decision labels

Documents distinguish **Accepted** decisions from **Proposed** designs and **Open questions**. A proposal is not a commitment until accepted and recorded in an ADR. See [ADR-0001](DECISIONS/ADR-0001-foundational-architecture.md).

## Getting started

M0 is documentation-only. M1 will define the CLI and executable language contract before implementation; exact commands and toolchain remain open until then.
