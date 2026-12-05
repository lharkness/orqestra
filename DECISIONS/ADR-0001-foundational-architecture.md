# ADR-0001: Foundational Architecture and Authority Boundaries

- **Status:** Accepted for the principles below; proposed for future mechanisms; open for implementation choices.
- **Date:** 2026-12-04
- **Decision owners:** project maintainers; specific governance roles remain open.

## Context

Orqestra aims to support model-based application development, including AI-assisted implementation over time. Without explicit authority boundaries, generated code, deployment technology, or local exceptions could silently become the de facto source of application intent. The repository needs a stable foundation while keeping M1 deliberately small.

## Accepted decisions

1. The model is authoritative for application intent.
2. Organization Profiles are first-class, reusable, inheritable, with governed exceptions.
3. Logical application components are distinct from physical deployment units.
4. Behavior expressed through the model and its tests is authoritative. Generated implementation is replaceable if tests and applicable verification pass.

These principles are accepted and apply across future milestones.

## Proposed architecture

The future system is organized around an Application Model, Organization Profiles, Target Profiles, and Technology Providers. Resolution combines those versioned inputs, reports provenance/conflicts, and produces an effective plan. Generation creates candidate artifacts. Independent verification assesses candidates against model behavior, model tests, contracts, governance, and applicable checks.

The model expresses UI semantic intent; Design Profiles control presentation. External capabilities are described through explicit contracts. Governance covers profile inheritance, exceptions, providers, contracts, ownership, and acceptance of generated candidates.

Generation manifests and fingerprints record inputs, tool/provider versions, provenance, and output ownership. Incremental regeneration is used where safe. Accepted outputs and expert-authored artifacts are preserved. A generation run creates a candidate and never automatically replaces accepted output. Reconciliation surfaces drift and conflicts for explicit resolution.

**Determinism boundary:** model parsing, defined resolution, validation, and model execution are deterministic for the same versioned inputs. AI generation is nondeterministic; byte-identical AI output is not promised. Reproducible builds apply to accepted, version-controlled source with documented and pinned build inputs.

These mechanisms are architectural direction; detailed schemas and algorithms are not yet accepted.

## Consequences

- M1 prioritizes the model language, deterministic in-memory runtime, model-level tests, and one Todo example.
- Generated output cannot be the authority for intent or be trusted without independent verification.
- Technology and deployment choices must not leak into logical application semantics.
- Governance must make inherited policy and exceptions inspectable.
- Future tooling needs manifests, ownership information, candidate review, and safe reconciliation.
- Accepted principles remain stable while syntax, implementation language, provider protocols, profile shapes, and generation tools can evolve through ADRs.

## Explicit M1 exclusions

AI generation, database/persistence integration, Kafka or another message broker, cloud services, authentication-provider integration, and infrastructure implementation/provisioning are outside M1. These exclusions do not preclude future proposals.

## Proposed process

Use conventional pull requests, CI/CD, and model-level TDD. Behavioral expectations are written as model tests first; implementation is judged against those expectations plus independent verification appropriate to the change.

## Open questions

- What implementation language, parser technology, packaging, and build system should M1 use?
- What exact model syntax, type system, workflow expressions, and failure semantics should be accepted?
- Who may approve organization-policy exceptions, and what review/expiry rules apply?
- How are profiles composed, versioned, and resolved when rules conflict?
- What is the shape of Target Profiles, Design Profiles, and Technology Provider capability declarations?
- What contract format represents external capabilities and guarantees?
- Which verification checks are required by artifact type and risk?
- How are expert-authored, generated-owned, model-owned, and shared artifacts classified and reconciled?
- How should nondeterministic generation be evaluated and approved beyond deterministic input/output build provenance?

## Alternatives considered

- **Generated implementation is authoritative:** rejected; conflicts with accepted model authority and replacement principle.
- **One profile per deployment target:** rejected; conflates organizational governance with target-specific constraints.
- **Logical components encode physical topology:** rejected; deployments may vary independently.
- **AI generation is deterministic/reproducible:** rejected as an unsupported promise. Record provenance and verify candidates instead.
- **Choose concrete infrastructure in M1:** rejected to keep the first vertical slice executable without external services.
