# Model Specification — M1

## Status

This is the initial language contract proposal informed by the M1 backlog. **Accepted** principles are listed separately from **Proposed** syntax and semantics. Anything marked **Open** requires a later decision or ADR. This document specifies an M1 executable model, not the future profile/generation language.

## Accepted constraints

- The model is authoritative for application intent.
- M1 includes a minimal DSL, parser/AST, validation, deterministic in-memory runtime, model-level tests, CLI, and Todo vertical slice.
- M1 execution needs no external infrastructure.
- Model behavior and model tests define expected behavior; implementation can later change if required verification passes.

## Proposed M1 constructs

The grammar will support:

- `application`
- `entity` with typed fields and state
- `command`
- `query`
- `event`
- `workflow`
- `test` (model-level behavioral test)

A model file declares intent in a readable, versionable syntax. The parser produces an AST with source locations. Syntax and semantics are separate: parsing establishes structure; validation resolves names and checks relationships; execution applies the defined semantics.

Illustrative shape only (not frozen grammar):

```text
application Todo {
  entity TodoItem {
    id: Id
    title: Text
    completed: Boolean
  }

  command CreateTodo { title: Text }
  event TodoCreated { id: Id }
  workflow createTodo handles CreateTodo {
    create TodoItem
    emit TodoCreated
  }

  query ListTodos returns TodoItem[*]

  test creates_a_todo {
    given no TodoItem
    when CreateTodo(title: "Draft M0")
    then one TodoItem exists
    and event TodoCreated was emitted
  }
}
```

## Proposed semantics

- Names are unique within their declared namespace; unresolved and ambiguous references are validation errors.
- Commands enter through a matching workflow.
- Workflow steps execute in declared order.
- A successful state change and its emitted events are observable within the same in-memory execution.
- A failed command does not leave partial state changes or success events. Exact error model is open.
- Queries observe current in-memory state and do not mutate it.
- Tests arrange initial state, invoke a command or query, and assert state, result, or emitted events.
- Runtime and test execution are deterministic for the same validated model and inputs.
- Diagnostics identify source locations where available.

These semantics must be refined by M1 tests before implementation is considered conformant.

## M1 runtime and CLI

The runtime maintains in-memory entity state, executes workflows, applies changes, exposes emitted events, and evaluates basic queries. No database, web server, message broker, or generated application code is required.

The planned CLI surface from the backlog is:

- `orqestra validate <model>`
- `orqestra test <model>`

Successful commands return exit code 0. Invalid input or failed tests return nonzero with actionable diagnostics. Exact output format, flags, packaging, and language/toolchain are **Open**.

## M1 Todo vertical slice

A deliberately small Todo model demonstrates an entity, command, query, event, workflow, model tests, validation, and runtime execution. It should demonstrate state change and event observation and serve as an executable language tutorial. A contributor should be able to run it locally using documented commands.

Acceptance: it parses and validates; model tests run against the in-memory runtime; tests demonstrate a state transition and event; and no external infrastructure is needed.

## Explicit M1 exclusions

M1 excludes AI generation, databases/persistence, Kafka or other message brokers, cloud services, authentication-provider integration, and infrastructure implementation/provisioning. It also does not implement the future Organization/Target/Design Profile resolution system or production external adapters.

## Determinism boundary

The parser, validator, resolution of any M1-defined references, runtime, and tests are deterministic. AI generation is a later, separate nondeterministic activity. A generation fingerprint records inputs and provenance; it does not promise byte-identical AI results. A generation run produces a candidate requiring review and acceptance.

## Open questions

- Concrete grammar, file extension, serialization, and versioning policy.
- Type system, optionality, collections, identifiers, and validation constraints.
- Transaction/error semantics and event ordering for failures.
- Workflow branching and expression language.
- CLI output and distribution strategy.
- Whether query ordering is defined absent an explicit order.
- Exact rule for test isolation and fixtures.
