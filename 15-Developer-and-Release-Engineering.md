# Developer & Release Engineering

A sophisticated finance engine can still be maintained with “edit file → run once → ship it.”

It is also possible to store passwords in source code and eat soup with a fork.

Possible is not the target. 😄

The repository treats **change itself as a controlled state transition**.

## First: put the change in the right ownership layer

The developer loop begins before code.

Ask:

```text
financial meaning?        → domain
use-case sequencing?      → application
concrete technology?      → infrastructure
cross-boundary message?   → contracts
runtime / policy value?   → config
human interface?          → presentation
concrete assembly?        → bootstrap
```

This keeps new features from leaking into whichever file happened to be open.

## Stable shapes get named

The codebase uses multiple typing tools deliberately:

- dataclasses;
- `TypedDict`;
- Protocols;
- Pydantic models;
- enums;
- explicit package APIs.

The goal is not maximum typing ceremony.

The goal is to make important assumptions visible enough that static analysis and future maintainers can see them.

## Data engineering changes have their own extension paths

The Developer docs treat three common changes separately:

```mermaid
flowchart LR
    SRC["New source"] --> E["Evidence boundary"]
    TRANS["New transform"] --> C["Canonical meaning"]
    GOLD["New Gold mart"] --> P["Analytical presentation"]
```

Each has different failure modes.

A new source must prove completeness/provenance.

A transform must preserve grain/identity/validity.

A Gold mart must preserve analytical semantics and not become a secret second finance engine.

## Lazy execution is a policy, not a superstition

Polars lazy execution is preserved where it improves optimization and avoids unnecessary materialization.

Materialization remains legitimate at boundaries such as:

- stateful FIFO algorithms;
- publication;
- third-party libraries;
- scalar extraction;
- process boundaries;
- diagnostics.

The rule is not “never collect.”

The rule is “know why this collect exists.”

## Testing proves several different things

The repository has tests for:

- financial/domain behavior;
- contracts and schemas;
- pipeline phases;
- recovery and operational behavior;
- architecture boundaries;
- presentation;
- constitutional/cross-cutting invariants.

A single green unit test cannot prove all of those.

```mermaid
flowchart TB
    EDIT["Edit"] --> FOC["Focused tests"]
    FOC --> FAST["Fast static gate"]
    FAST --> REG["Affected regression suites"]
    REG --> FULL["Full quality gate"]
    FULL --> REAL["Real pipeline when risk warrants"]
```

## Quality gates are part of the repository

The main tooling includes:

- Ruff;
- Mypy;
- Pyright;
- Pylint;
- Pytest.

Additional audit/security tooling complements those gates.

The value is not tool count.

The value is complementary evidence about formatting/lint, typing, code quality, and runtime behavior.

## Git hooks make the workflow repeatable

Tracked hook scripts wire fast checks into pre-commit and fuller checks into pre-push.

That makes the expected development transaction part of the repository rather than part of one person's muscle memory.

## Structured audits feed automation

Quality results can be exported in machine-readable forms.

That allows PR tooling to include actual certification evidence rather than a ceremonial sentence saying “tests pass.”

## Conventional commits and PR automation reduce clerical entropy

Commit/PR tooling can preview proposed operations, derive structured summaries, and create/update PRs with quality context.

Automation is allowed to make suggestions.

The developer keeps judgment.

## Releases are changelog/tag driven

Release automation reads release context, resolves Git tags, supports preview/dry-run behavior, and avoids inventing a release when required evidence is missing.

```mermaid
flowchart LR
    C["Change"] --> Q["Quality gates"]
    Q --> PR["PR certification"]
    PR --> M["Merge"]
    M --> B["Build"]
    B --> R["GitHub release"]
    R --> P["PyPI publish"]
```

## Builds have different consumers

The project can produce Python package artifacts for installation/publishing and a PyInstaller desktop artifact.

Those are different distribution surfaces with different expectations.

## The goal is boring releases

The delivery system tries to make releases repeatable enough that they are uninteresting.

That is praise.

Exciting release days are often just undocumented state transitions revealing themselves in production.

## Now operate the thing

The next chapter leaves engineering internals and shows the practical user journey: installing, running, using CLI/Desktop, and exploring the built-in documentation.

[[Next: Running & Exploring →|16-Running-and-Exploring]]

For the full engineering workflow, see the [Developer docs](https://github.com/tks18/personal-finance-etl/tree/master/docs/developer).
