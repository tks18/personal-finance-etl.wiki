# 01 · Why This Exists

Personal Finance ETL started with a very ordinary frustration: financial information existed everywhere, but a trustworthy financial state existed nowhere.

A bank ledger knew cash movement. A broker knew positions. Market files knew prices. A spreadsheet knew classifications. None of them knew the whole story, and none of them could explain how their numbers reconciled with the others.

## The question became a system

```mermaid
flowchart TD
    A["Where do I stand financially?"] --> B["What actually happened?"]
    B --> C["What does it mean financially?"]
    C --> D["Can I reconcile it?"]
    D --> E["What is the current economic state?"]
    E --> F["What decisions does that state support?"]
```

Each new question demanded a stronger layer of engineering. The project grew because the previous answer stopped being sufficient, not because the roadmap needed more boxes.

## Why spreadsheets stopped being enough

Spreadsheets remain useful for inspection and ad-hoc analysis, but they become fragile when the job requires all of the following at once:

- repeatable ingestion across a growing history of files,
- stable identities across reruns,
- explicit financial grain,
- historical market and FX alignment,
- FIFO state across purchases and sales,
- reconciliation against independent broker truth,
- reproducible tax evidence,
- failure recovery,
- and consistent BI outputs.

At that point the problem is no longer “calculate a number.” It is “maintain a financial state whose lineage can be explained.”

## Why local-first matters

The data is personal, detailed, and long-lived. The workload does not require a cloud platform to feel important.

Local-first therefore became a design constraint rather than a deployment limitation:

```text
personal financial evidence
        ↓
local SQLite + DuckDB
        ↓
local transformation / analytics
        ↓
Power BI + CLI + Desktop
```

The system can still use sophisticated engineering patterns without outsourcing custody of the underlying financial history.

## The architecture grew from real pressure

Several design choices make more sense when viewed as responses to real pressure:

| Pressure | Architectural response |
| --- | --- |
| Source history keeps growing | Content-aware discovery + persistent Bronze |
| Reruns need continuity | Deterministic identities |
| Files move or change | Artifact lifecycle + events |
| Broker history is incomplete | Reconstruction + reconciliation |
| Analytics should be rebuildable | Full Silver/Gold publication |
| Financial policy changes | Pydantic FinancialRules + snapshots |
| Forecasts are stochastic | Seeded simulation + provenance |
| Two databases form one application state | Coordinated backup/restore |

This is why the system looks “too sophisticated” for personal finance until the requirements are viewed together. Then most of the machinery stops looking ornamental.

## The project is a vertical system

Personal Finance ETL is intentionally opinionated around one real financial environment. It is not pretending to be a universal accounting platform, tax product, broker, or SaaS.

That vertical focus made it possible to solve deeper problems: precise reconciliation, jurisdiction-aware holding periods, source-specific reconstruction, multi-currency attribution, and a FIRE model connected to actual financial state.

Generalization comes from working behavior. Architecture cosplay is expensive enough without paying interest on abstractions nobody needed.

## The five pressures that shaped the project

### 1. Evidence fragmentation

The source systems disagree about vocabulary, grain, history and even what counts as a transaction. A bank statement is optimized for banking. A broker export is optimized for brokerage operations. A market-data file is optimized for prices. None of those formats is a financial model.

The first architectural job is therefore translation without losing evidence. Source-specific mess belongs near ingestion; canonical financial meaning belongs downstream.

### 2. History keeps growing

A daily snapshot process creates a different engineering problem from a one-time import. Re-reading the entire source history on every run wastes work and makes it harder to explain what changed.

That pressure produced content-aware discovery, persistent Bronze state, synchronization status, and a Control Plane that remembers artifact history.

### 3. Financial state is stateful

Investment accounting cannot always be reduced to independent rows. FIFO lots depend on prior purchases and prior disposals. Reconciliation affects future lot state. Cash closing balances depend on prior balances and flows.

The project therefore uses vectorized dataframes where the problem is tabular and explicit state machines where history matters.

### 4. Independent truth can disagree

A reconstructed portfolio may disagree with a broker observation. Calculated closing cash may disagree with actual cash. Those disagreements are valuable signals.

The system treats reconciliation gaps as first-class information rather than smoothing them away for presentation.

### 5. Decisions need different views of the same truth

A canonical fact table is not always the best BI table. A tax reviewer, a portfolio dashboard and a FIRE model ask different questions. Gold therefore reshapes canonical state into decision-facing grains while leaving the deeper Silver state available.

## What “production” means in a personal project

Production does not require millions of users. It means the system is relied upon, the data matters, failures have consequences, and reruns must be explainable.

For this project that means:

- real personal financial evidence rather than toy fixtures,
- a growing artifact history,
- repeatable month-end and investment workflows,
- recovery when runs fail,
- stable analytical contracts for Power BI,
- and enough provenance to explain why a number changed.

That is why reliability work belongs here even though there is one primary user. The financial state still deserves engineering discipline.

## What success looks like

The goal is not maximum feature count. A successful run should leave the system in a state where:

1. source changes are known,
2. canonical facts are rebuilt coherently,
3. reconstructed state can be explained,
4. disagreements remain visible,
5. decision outputs are internally consistent,
6. operational history records what happened,
7. the whole database pair can be recovered.

That definition is much closer to financial control than to a conventional hobby ETL demo.

## Go deeper

- [Project story](https://github.com/tks18/personal-finance-etl/blob/master/docs/about/project.md)
- [System Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/system-architecture.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

**Next:** [02 · Architecture Tour](02-Architecture-Tour) →
