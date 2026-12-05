# Roadmap

## M0 — Project constitution and working agreements

**Goal:** establish purpose, architecture, model direction, contributor guidance, worklog, and ADR practice.

**Deliverables:** README, DESIGN, MODEL-SPEC, ROADMAP, AGENTS, WORKLOG, and ADR-0001.

**Exit:** documents agree on authority boundaries, accepted principles, M1 scope, exclusions, and open decisions. M0 does not require implementation.

## M1 — Minimal executable model

M1 is a small, technology-independent executable model and one Todo vertical slice. The repository backlog already expresses this sequence:

1. **M1.1 CLI contract:** `orqestra validate <model>` and `orqestra test <model>`, actionable diagnostics and exit codes.
2. **M1.2 Grammar and AST:** application, entity/field/type, command, query, event, workflow, model test; source locations; syntax distinct from semantics.
3. **M1.3 Validation and core semantics:** reference resolution, duplicate/unknown reference detection, command/query/event/workflow relationships, deterministic diagnostics.
4. **M1.4 In-memory runtime:** state, workflows, commands, events, and basic queries without external infrastructure.
5. **M1.5 Model-level tests and fixtures:** arrange, invoke, assert state/results/events; deterministic execution and useful failures.
6. **M1.6 Todo vertical slice:** demonstrate parse, validate, state change, event observation, tests, and documented local run.

The exact implementation language and tooling remain open until chosen through review.

### M1 exclusions

No AI generation; database or persistence integration; Kafka or other broker; cloud services; authentication-provider integration; or infrastructure implementation/provisioning. No production UI framework or deployment topology is required.

**M1 exit:** contributor can run validation and model tests locally; Todo example passes against the in-memory runtime; contract and tests document supported semantics.

## Later milestones — proposed sequence

These are **proposals**, not commitments or technology selections:

- **M2 — Profiles and resolution:** reusable/inheritable Organization Profiles, Target Profiles, governed exceptions, provenance, conflict reporting, and a deterministic resolved plan.
- **M3 — Contracts and providers:** external capability contracts, Technology Provider capability declarations, and compatibility checks.
- **M4 — Candidate generation and verification:** manifest/fingerprints, candidate outputs, incremental regeneration, independent verification, review and acceptance. AI may be explored here as nondeterministic candidate generation.
- **M5 — UI semantics and design profiles:** semantic UI intent separated from presentation profiles, with accessibility verification.
- **M6 — Ownership and reconciliation:** artifact ownership, preserve accepted and expert-authored output, detect drift, explain conflicts, and reconcile through explicit decisions.

Milestones may be reordered after M1 learning. Production database, Kafka, cloud, auth integration, and infrastructure choices require separate proposals and acceptance.

## Delivery practice

Work proceeds in small conventional pull requests. CI validates documentation and runs relevant deterministic checks as implementation appears. No milestone is complete based on generation alone; model-level expectations and applicable independent verification must pass. Builds of accepted, version-controlled source should be reproducible with documented inputs.
