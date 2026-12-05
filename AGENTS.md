# Contributor and Agent Instructions

## Authority and status

Read README.md, DESIGN.md, MODEL-SPEC.md, ROADMAP.md, WORKLOG.md, and relevant ADRs before changing architecture or model semantics.

Treat labels literally:
- **Accepted**: settled; change only through an explicit proposal and ADR update.
- **Proposed**: direction for review, not a settled technology or requirement.
- **Open**: do not silently decide; record evidence and suggest options.

The Application Model is authoritative for application intent. The four accepted principles in DESIGN.md and ADR-0001 govern all implementation work.

## Working agreements

- Make small, reviewable changes and use conventional pull requests and CI/CD.
- For behavior changes, first express expected behavior in model-level tests; implementation follows those expectations (model-level TDD).
- Keep syntax, validation, model semantics, runtime, providers, and generated artifacts distinct.
- Preserve logical component boundaries independently of deployment units.
- Never treat successful generation as correctness. Independent verification must evaluate candidates against model behavior, tests, contracts, and applicable governance.
- A generation run creates a candidate and must not automatically replace accepted outputs.
- Preserve accepted outputs and expert-authored artifacts. Track ownership and provenance; surface conflicts for explicit review.
- Do not claim byte-identical AI generation. Keep AI generation, when introduced, separate from deterministic model execution.
- Do not add M1 exclusions (AI generation, database, Kafka, cloud, authentication-provider integration, infrastructure implementation) under the guise of groundwork. Document future needs and raise a proposal.
- Avoid premature provider, cloud, framework, database, or authentication commitments.
- Keep external capabilities behind explicit contracts.
- Update WORKLOG.md for meaningful milestone or decision changes. Record material architecture decisions as ADRs.

## Change review checklist

Before opening a PR, confirm:
1. Documentation and code use the same terminology and decision labels.
2. Model behavior has model-level tests where applicable.
3. Tests and independent verification required by the change are described and run by CI.
4. Generated candidates cannot overwrite accepted output without explicit acceptance.
5. Profile inheritance and exceptions retain provenance and governance.
6. Logical architecture has not been coupled to a physical deployment assumption.
7. Reproducible-build claims apply to accepted version-controlled source and pinned/documented build inputs, not to AI output.
8. Open questions are preserved instead of silently resolved.
