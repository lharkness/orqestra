# Orqestra Design

## Status and vocabulary

- **Accepted** means explicitly agreed and foundational.
- **Proposed** means a coherent design direction for review; it is not binding until accepted.
- **Open question** means intentionally undecided.

The architecture is layered so application intent remains independent of implementation and deployment choices.

## Accepted principles

1. **Model authority.** The Application Model is authoritative for application intent.
2. **Organization Profiles.** Organization Profiles are first-class, reusable, and inheritable; exceptions are governed and visible.
3. **Logical and physical separation.** Logical application components are distinct from physical deployment units.
4. **Behavior authority.** Behavior expressed by the model and its tests is authoritative. Generated implementation is replaceable if tests and applicable independent verification pass.

## Proposed architecture

The end-to-end flow is:

`Application Model + Organization Profile + Target Profile + Technology Providers`
→ **resolution**
→ **generation**
→ **independent verification**
→ candidate outputs and evidence.

### Application Model

Describes technology-independent application intent: domain entities and state, commands, queries, events, workflows, user-facing semantic intent, and model-level tests. It names logical components and their relationships. It does not prescribe physical process, container, cluster, or cloud boundaries.

### Organization Profiles

Reusable organizational defaults and constraints: security, privacy, accessibility, operational expectations, approved patterns, and governance rules. Profiles may inherit from other profiles. Resolution must explain the effective value and its provenance. Exceptions require an explicit scope, rationale, approver or policy authority, and review/expiry where appropriate.

### Target Profiles

Describe the intended deployment context and constraints without changing application meaning. They may express environments, capacity classes, or operational constraints. The exact schema and environment lifecycle are open.

### Technology Providers

Map model concepts and resolved constraints to supported technology capabilities. Providers expose compatibility and capability declarations. A provider does not silently weaken model intent or governance constraints.

### Resolution

Combines the model, selected organization and target profiles, and provider capabilities into an inspectable effective plan. It reports conflicts, unsatisfied requirements, inherited values, and approved exceptions. Resolution should be deterministic for fixed, versioned inputs.

### Generation

Turns a resolved plan into candidate artifacts. Each run records a generation manifest and input fingerprints (model, profiles, provider versions, generator/tool versions, and relevant configuration). Fingerprints identify inputs; they do not assert byte-identical AI output.

Generation is incremental where safe: unchanged inputs need not regenerate unaffected outputs. Accepted outputs are preserved. A run creates a candidate, never an automatic replacement. Review and acceptance are explicit. A manifest records output ownership, provenance, and decisions.

### Independent verification

Verification is separate from generation and evaluates candidates against model behavior, model tests, contracts, organizational rules, and applicable quality/security checks. It must not treat successful generation as evidence of correctness. Model-level tests are the primary behavioral contract; implementation-level checks add evidence.

### UI intent and design

The model expresses **semantic UI intent**: information, actions, relationships, accessibility meaning, and user-visible behavior. **Design Profiles** supply presentation choices such as visual system, layout, and interaction conventions. A design profile may shape presentation but must not alter domain behavior or erase required semantic intent. Exact profile composition remains open.

### Governance and external capabilities

Governance applies to profile inheritance, exceptions, providers, contracts, artifact ownership, generation acceptance, and changes to authoritative model behavior. External systems are represented by declared capabilities and versioned contracts (inputs, outputs, errors, guarantees, and obligations). Integrations are not implicit dependencies.

## Determinism and AI

**Accepted distinction:** model parsing, resolution where specified, validation, and in-memory model execution are deterministic for the same versioned inputs and environment. AI generation is nondeterministic and may produce different candidates for identical prompts or fingerprints. Orqestra will not claim byte-identical AI generation.

Reproducibility applies to builds of accepted, version-controlled source under documented, pinned build inputs. It does not imply that a future AI run recreates the same source bytes.

## Artifact ownership and reconciliation

**Proposed future capability:** every generated or maintained artifact has an ownership classification, such as model-owned, generated-owned, expert-authored, or shared-with-explicit-regions. Reconciliation compares current artifacts and manifests with newly generated candidates. It preserves accepted outputs and expert-authored content, explains conflicts, and asks for an explicit resolution instead of overwriting silently. The ownership taxonomy and merge/reconciliation algorithm are open.

## M1 boundary

M1 validates and executes the minimal model in memory and proves the model-test loop with a Todo slice. It does not implement generation, AI generation, persistence, message brokers, cloud, auth-provider integration, or infrastructure provisioning. The broader architecture is direction-setting; M1 must not pretend these later layers exist.
