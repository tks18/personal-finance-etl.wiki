# 02 · Architecture Tour

The architecture is easiest to understand as several cooperating planes rather than one ETL pipeline. Each plane owns a different responsibility, and the boundaries matter more than the technology logos.

## The major planes

```mermaid
flowchart TB
    UI["CLI / Desktop"] --> API["PersonalFinanceEngine"]
    API --> PIPE["ETLOrchestrator"]
    CFG["Settings + FinancialRules"] --> PIPE
    PIPE --> CP["SQLite Control Plane"]
    PIPE --> BR["DuckDB Bronze"]
    BR --> TR["Canonical transforms"]
    TR --> Q["Investment Quant"]
    Q --> T["Tax"]
    TR --> W["Wealth / Presentation"]
    Q --> W
    T --> W
    TR --> S["Silver"]
    Q --> S
    T --> S
    Q --> G["Gold"]
    T --> G
    W --> G
    CP --> M["DuckDB Meta"]
```

The frontend does not own financial logic. `PersonalFinanceEngine` acts as the application facade, and the pipeline coordinates the backend subsystems.

## Operational plane versus analytical plane

SQLite and DuckDB are not interchangeable stores.

**SQLite Control Plane** owns historical operational truth: runs, failures, artifacts, payload relationships, lifecycle events, configuration snapshots, and simulation provenance.

**DuckDB** owns analytical state: Bronze, Silver, Gold, and a lean Meta projection.

That separation prevents the analytical warehouse from becoming an accidental operational database and prevents operational history from being flattened into “whatever the latest run says.”

## The analytical layers

```mermaid
flowchart LR
    B["Bronze<br/>source-shaped persistent state"] --> S["Silver<br/>canonical financial state"] --> G["Gold<br/>decision-facing marts"]
```

Bronze is synchronization-aware and persistent. Silver and Gold are rebuilt analytical publications. This is a deliberate trade-off: source synchronization can be incremental without forcing every downstream financial dependency to become an incremental-state problem.

## The financial engines

The core transforms create canonical household and investment facts. Specialized engines then own higher-order semantics:

- **Investment Quant** owns FIFO lots, realized events, reconciliation, performance, benchmark state, and investment tax exposure.
- **Tax** consumes household income evidence and Quant realized evidence, normalizing them into canonical tax events.
- **Wealth/Presentation** combines household, investment, tax, and rules into net worth, cash-flow, budget, and FIRE outputs.

Ownership is explicit so the same financial fact is not independently recomputed in three places.

## Four architectural spines

A useful mental model is four spines running through the system:

1. **Evidence spine**: source → Control Plane → Bronze → canonical facts.
2. **Investment spine**: transactions → reconstruction → FIFO → reconciliation → performance.
3. **Decision spine**: canonical state → Tax/Wealth/FIRE → Gold → BI.
4. **Operational spine**: identity → provenance → validation → healing → backup/recovery.

Most advanced features make sense once you know which spine they belong to.

## Why the architecture stays inspectable

The system favors explicit contracts and small ownership boundaries over magical orchestration. Data contracts say where outputs live. Identity namespaces say what makes facts stable. Pydantic models say what configuration is legal. Repositories say who may mutate operational state.

The result is not “simple” in the sense of few components. It is simple in the more useful sense that each component has a job you can name.

## A request moving through the architecture

Imagine starting a run from the desktop application.

1. The desktop calls `PersonalFinanceEngine` rather than importing transformation modules directly.
2. The engine validates configuration and launches the orchestrator.
3. The orchestrator opens DuckDB and the SQLite Control Plane.
4. A run identity is created and configuration/rules are snapshotted.
5. Artifact state is reconciled and actionable evidence is extracted.
6. Bronze is synchronized.
7. Canonical transforms rebuild the financial model.
8. Quant, Tax and Wealth engines execute in dependency order.
9. Registered Silver/Gold outputs are validated and published.
10. Meta is refreshed and the run is finalized.

The important architectural lesson is not the exact number of steps. It is that the UI never needs to know the details of FIFO, Bronze replacement or TaxEvent construction.

## Dependency direction

The architecture tries to keep dependencies pointing toward stable concepts:

```mermaid
flowchart LR
    UI["Interfaces"] --> API["Application facade"] --> ORCH["Orchestration"]
    ORCH --> DOM["Domain engines"]
    ORCH --> IO["Persistence / extraction"]
    DOM --> TYPES["Contracts / rules / types"]
```

A Gold builder should not need to know how a broker XLSX was discovered. A file-discovery service should not know how LTCG is classified. Those separations are what keep a large personal codebase navigable.

## Why there are two databases

Using two databases creates coordination work, but it avoids a more subtle problem: forcing one storage model to represent two very different kinds of state.

Operational history is transactional, append/history-oriented and repository-shaped. Analytical state is columnar, scan-heavy and frequently rebuilt. SQLite and DuckDB each fit one side naturally.

The cost is a cross-database commit window. The benefit is much cleaner ownership. The reliability layer exists partly to manage that trade rather than pretending it disappeared.

## Why the architecture is still local

Nothing about repositories, deterministic identity, contract registries, Monte Carlo or recovery requires a distributed cloud platform. The workload is bounded, private and local. The architecture uses sophisticated *software* patterns without importing distributed-systems complexity that the problem does not need.

That is an important design theme throughout the project: sophistication should solve a pressure, not decorate the diagram.

## Go deeper

- [System Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/system-architecture.md)
- [Warehouse Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/warehouse-architecture.md)
- [Design Decisions](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/design-decisions.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [01 · Why This Exists](01-Why-This-Exists) · **Next:** [03 · Follow the Data](03-Follow-the-Data) →
