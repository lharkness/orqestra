# Worklog

## Current status

**M0 documentation baseline prepared for review.** The repository began empty; this baseline establishes project intent and working agreements. M1 implementation has not started.

## Completed in this baseline

- Project overview and accepted principles.
- Architecture direction: Application Model, Organization Profiles, Target Profiles, Technology Providers, resolution, generation, independent verification, UI semantic intent and design profiles, governance, and external contracts.
- M1 DSL/runtime scope and Todo vertical slice aligned with the existing M1.1–M1.6 backlog.
- Explicit M1 exclusions.
- Deterministic model execution distinguished from nondeterministic AI generation.
- Generation manifests/fingerprints, candidates, preservation of accepted output, incremental regeneration, independent verification, expert-authored ownership, reconciliation, and reproducible builds of accepted source.
- ADR convention and foundational architecture record.

## Current open decisions

See the open-question sections in MODEL-SPEC.md and ADR-0001. In particular: implementation language/toolchain; exact grammar and type system; CLI output; failure/transaction semantics; profile schemas and inheritance rules; provider contracts; ownership/reconciliation mechanics; and the governance authority for exceptions.

## Next

Review and accept or revise the M0 baseline. Once M0 is accepted, begin M1.1 by fixing the CLI contract, then proceed through grammar, validation, runtime, model tests, and Todo slice with conventional PRs and CI.
