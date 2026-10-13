# 02 · Architecture Tour

The architecture is easiest to understand by asking **who owns which kind of truth**. Personal Finance ETL is not one giant pipeline where every module is equally authoritative. Operational history, synchronized source state, canonical financial facts, stateful investment reconstruction, decision marts, and presentation each have different owners.

## Start with the whole system

```mermaid
flowchart TB
    subgraph UI["Control surfaces"]
        CLI["CLI"]
        GUI["Desktop"]
    end

    API["PersonalFinanceEngine"]
    ORCH["ETLOrchestrator"]

    subgraph OP["Operational plane"]
        CP["SQLite Control Plane"]
        ART["Artifacts · runs · events · payloads"]
    end

    subgraph WH["Analytical plane · DuckDB"]
        B["Bronze"]
        S["Silver"]
        G["Gold"]
        M["Meta"]
    end

    subgraph EN["Financial engines"]
        Q["Investment Quant"]
        T["Tax"]
        W["Wealth / FIRE"]
    end

    CLI --> API
    GUI --> API
    API --> ORCH
    ORCH <--> CP
    CP --> ART
    ORCH --> B
    B --> S
    S --> Q --> T --> W
    Q --> G
    T --> G
    W --> G
    ORCH --> M
```

This diagram has two important axes. Vertically, evidence moves toward decisions. Horizontally, operational history remains separate from analytical state.

## The application façade keeps interfaces honest

Both CLI and Desktop route through `PersonalFinanceEngine`. The interfaces can differ in interaction style without becoming separate financial applications.

```mermaid
sequenceDiagram
    participant U as User
    participant I as CLI / Desktop
    participant A as PersonalFinanceEngine
    participant P as ETLOrchestrator
    U->>I: run / snapshot / restore
    I->>A: backend request
    A->>A: load + validate Settings / FinancialRules
    A->>P: execute pipeline
    P-->>A: status / result
    A-->>I: callback / response
```

This boundary matters because configuration validation, process execution, snapshots, and restores should not develop UI-specific semantics.

## The operational plane remembers what happened

SQLite owns historical operational truth: runs, artifact identities, artifact-run events, source payload relationships, logs, and errors.

That information is inherently transactional and historical. It answers questions such as:

- Was this artifact seen before?
- Did it change or merely move?
- Which run synchronized it?
- Did a run die while committing?
- Was missing Bronze state healed later?

DuckDB Meta can expose current analytical context, but it is not a substitute for that history.

> DuckDB is excellent at analytical scans. It does not need a side hustle as an artifact historian.

## The analytical plane rebuilds financial truth

DuckDB contains four layers with different jobs:

```mermaid
flowchart LR
    B["Bronze\nsource-shaped synchronized state"] --> S["Silver\ncanonical financial facts"]
    S --> G["Gold\ndecision-facing marts"]
    CP["Control Plane"] -. "current projection" .-> M["Meta"]
```

Bronze is persistent because source synchronization is expensive and incremental. Silver and Gold are rebuilt from complete Bronze state because deterministic reconstruction is simpler than maintaining a web of incremental downstream mutations.

That is a deliberate trade-off: **incrementalize evidence synchronization, rebuild derived truth**.

## Engine ordering is a financial contract

The specialized engines do not run in arbitrary order.

```mermaid
flowchart LR
    CAN["Canonical Silver facts"] --> Q["Investment Quant"]
    Q --> T["Tax"]
    Q --> W["Wealth"]
    T --> W
    W --> F["FIRE / presentation"]
```

Quant owns FIFO and realized investment events. Tax consumes those realized events instead of reconstructing gains independently. Wealth combines household state with investment and tax-aware state. FIRE sits downstream because simulation is only as trustworthy as the current state it starts from.

Reversing those dependencies would create competing authorities, not merely inconvenient code.

## Different compute models are allowed to coexist

The project deliberately does not force every workload into one abstraction:

| Workload | Natural model |
| --- | --- |
| Source normalization / joins / aggregations | Polars vectorized transformations |
| FIFO lot consumption | Stateful Python objects / ordered lot state |
| Monte Carlo paths | Numerical arrays / compiled simulation kernels |
| Operational history | SQLite transactions |
| Analytical serving | DuckDB |
| BI presentation | Power BI |

Architectural consistency does not mean using the same hammer on every screw because the hammer has a nice logo.

## Contracts close the loop

The Data Contract Registry defines the analytical publication universe. A producer cannot quietly create an unregistered Silver/Gold table, and a registered contract cannot simply vanish from output.

```mermaid
flowchart TD
    P["Producer outputs"] --> C{"Matches registry?"}
    R["Registered contracts"] --> C
    C -->|yes| PUB["Publish"]
    C -->|no| FAIL["Fail before incomplete warehouse becomes normal"]
```

This turns warehouse shape into an explicit system contract rather than an accidental consequence of whichever dictionary keys happen to exist today.

## The transaction boundary is coordinated, not magical

DuckDB and SQLite each provide local transactions. The orchestrator coordinates them, but there is no distributed transaction coordinator spanning both engines.

The commit order creates a narrow failure window. Reliability therefore depends on truthful commit-state handling, idempotent reconstruction, and healing on the next run rather than pretending two local databases somehow acquired distributed ACID through optimism.

That limitation becomes important later in [Reliability & Recovery](12-Reliability-and-Recovery).

## A compact ownership map

```mermaid
mindmap
  root((Ownership))
    Control Plane
      Run history
      Artifact identity
      Events
      Errors
    Bronze
      Synchronized evidence
    Silver
      Canonical facts
    Quant
      FIFO
      Realized events
      Reconciliation
    Tax
      Tax-event normalization
    Wealth / FIRE
      Household state
      Planning
    Gold
      Decision marts
```

If one idea from this chapter sticks, let it be this: **follow authority before following data movement**. The same row may appear in several representations, but only one layer should own its meaning at each stage.

## Go deeper

- [System Architecture](../docs/architecture/system-architecture.md)
- [Warehouse Architecture](../docs/architecture/warehouse-architecture.md)
- [Design Decisions](../docs/architecture/design-decisions.md)

## Continue

← **Previous:** [01 · Why This Exists](01-Why-This-Exists)  
**Next:** [03 · Follow the Data](03-Follow-the-Data) →
