# Architecture Tour

If the whole application were summarized as “ETL in, analytics out,” most of the interesting engineering would disappear.

The architecture is really a set of **ownership boundaries** around different kinds of truth.

```mermaid
flowchart TB
    PRES["Presentation\nCLI · Desktop · Docs UI"]
    APP["Application\nuse cases · orchestration"]
    DOM["Domain\nfinancial meaning"]
    INF["Infrastructure\nSQLite · DuckDB · files · providers · recovery"]
    CFG["Config\nvalidated runtime + financial policy"]
    CON["Contracts\ncross-boundary messages"]
    BOOT["Bootstrap\ncomposition root"]

    PRES --> APP
    APP --> DOM
    APP --> INF
    APP --> CON
    INF --> DOM
    CFG --> APP
    CFG --> DOM
    BOOT --> PRES
    BOOT --> APP
    BOOT --> INF
```

## Domain: where finance means something

The `domain/` package owns financial semantics.

This is where concepts such as these belong:

- household cash flow and wealth;
- market/FX semantics;
- investment lots;
- valuation;
- reconciliation;
- performance;
- Tax events;
- FIRE calculations.

The domain should not care whether a record came from Excel, SQLite, a broker API, or interpretive dance.

Its job is to decide what the financial evidence **means**.

## Application: where the work gets sequenced

The application layer answers questions like:

> What happens first?

> Which service is called next?

> What result crosses this use-case boundary?

> How is a run lifecycle coordinated?

It owns orchestration, not the financial formulas themselves.

A useful mental split is:

```text
Domain      = what is true financially?
Application = what sequence of work should happen?
```

That distinction is subtle until orchestration grows. Then it becomes the difference between maintainable workflows and a 900-line `run_everything_and_hope()` function.

## Infrastructure: concrete machinery

Infrastructure owns the things the financial model should not have to understand:

- SQLite repositories;
- DuckDB managers and publication;
- filesystem access;
- market/provider integrations;
- snapshots and restore;
- logging;
- preferences.

Infrastructure can **store** a Tax result. It does not own what the Tax result means.

## Contracts: only where a boundary deserves a name

The project does not put every type into one global `types.py` landfill.

Cross-layer messages live in `contracts/` when multiple architectural surfaces need the same stable vocabulary, for example lifecycle and extraction results.

Domain-native types stay with the domain that owns them.

```mermaid
flowchart LR
    D1["Domain-native type"] --> D["Owning domain"]
    X["Cross-boundary result"] --> C["contracts/"]
    C --> A["Application"]
    C --> I["Infrastructure"]
```

## Config: policy is not infrastructure

Configuration has two broad jobs:

1. tell the application where/how to run;
2. tell the financial model which validated rules and assumptions to use.

Those are different concerns, which is why financial rules deserve explicit models rather than being scattered string constants inside transforms.

## Presentation: two interfaces, one engine

CLI and Desktop are presentation surfaces over the same application behavior.

They should not each contain their own finance engine.

```mermaid
flowchart LR
    CLI["CLI"] --> F["PersonalFinanceEngine"]
    GUI["Desktop"] --> F
    F --> APP["Application services"]
```

That sounds obvious. Many applications discover this principle shortly after the second interface ships and both copies begin disagreeing. 😄

## Bootstrap: concrete assembly happens once

`bootstrap/container.py` is the composition root.

It knows which concrete infrastructure implementations satisfy the dependencies required by application services.

That keeps dependency assembly out of business logic.

The important idea is not dependency injection as ceremony. It is **making object ownership visible**.

## The engine facade

Presentation code enters through a stable application-facing facade rather than reaching directly into warehouse managers, providers, or domain internals.

That gives the product surfaces a smaller, more intentional API.

## A run crosses several kinds of ownership

```mermaid
sequenceDiagram
    participant UI as CLI/Desktop
    participant F as Engine Facade
    participant O as Orchestrator
    participant L as Lifecycle
    participant D as Domain Work
    participant I as Infrastructure

    UI->>F: run pipeline
    F->>O: execute use case
    O->>L: start lifecycle
    O->>I: acquire/persist evidence
    O->>D: transform/reconstruct financial state
    O->>I: publish analytical state
    O->>L: commit/finalize
    F-->>UI: typed result/status
```

No single box “owns the pipeline.”

The pipeline is the **composition of owned responsibilities**.

## Why the architecture is testable

The project has architecture tests that protect dependency direction and prevent retired package structures from quietly reappearing.

That matters because architectural diagrams are very persuasive right up until the first import violates them.

Executable boundaries turn architecture from taste into a regression surface.

## Four planes are useful for mental navigation

Another way to read the system is through four planes:

```mermaid
flowchart TB
    E["Evidence plane\nfiles · provider responses"]
    F["Financial plane\ncanonical + reconstructed meaning"]
    A["Analytical plane\nDuckDB · Gold · BI"]
    O["Operational plane\nControl Plane · lifecycle · recovery"]

    E --> F --> A
    E -. provenance .-> O
    F -. run context .-> O
    A -. commit state .-> O
```

The planes overlap during execution, but their authorities remain different.

That becomes especially important in failure and replay.

## So where should we follow next?

Architecture tells us **who owns what**.

But it still does not show what happens to one real piece of evidence as it moves through the system.

That is the next chapter.

[[Next: Follow the Data →|03-Follow-the-Data]]

For implementation-level ownership and dependency rules, see the [Application & Dependency Architecture specification](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/application-and-dependency-architecture.md).
