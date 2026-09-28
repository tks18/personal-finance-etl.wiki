# 02 · Architecture Tour

The easiest way to understand Personal Finance ETL is to stop thinking about folders and start thinking about **planes of responsibility**.

```mermaid
flowchart TB
    E["Financial Evidence"] --> CP["Operational Truth<br/>SQLite Control Plane"]
    CP --> B["Bronze<br/>Persistent Source State"]
    B --> C["Canonical Financial Model"]
    C --> I["Investment Engine"]
    C --> W["Wealth Engine"]
    I --> S["Silver + Gold"]
    W --> S
    S --> BI["Power BI / Applications"]

    R["FinancialRules"] --> C
    R --> I
    R --> W
```

---

## Plane 1 · Operational truth

SQLite remembers what happened operationally:

```text
which artifacts exist
which evidence belongs to them
what synchronized
which run produced what
what failed
which configuration was used
```

This is the Control Plane.

Its job is not analytical reporting.

Its job is to remember the lifecycle of the evidence and the run.

---

## Plane 2 · Analytical state

DuckDB owns the analytical warehouse.

The current physical surface is:

```text
16 Bronze contracts
20 Silver contracts
17 Gold marts
5 Meta tables
```

Those numbers matter less than the responsibilities.

### Bronze

Persistent, source-shaped state.

Bronze lets incremental source synchronization coexist with deterministic downstream rebuilds.

### Silver

Canonical financial contracts.

This is where provider vocabulary gives way to stable financial meaning.

### Gold

Decision-support marts.

Gold is curated for consumption rather than used as a dumping ground for every metric the engine can calculate.

### Meta

A lean projection of current analytical context.

Historical operational truth remains in SQLite.

---

## The compute plane

Different problems use different tools.

```text
Polars
→ canonical tabular transformation

Stateful Python
→ FIFO / lot accounting / reconciliation

Multiprocessing
→ independent per-ISIN investment work

NumPy / Numba
→ simulation-heavy planning
```

The architecture does not force every workload into one computational style merely for aesthetic consistency.

---

## The canonical boundary

Source systems are allowed to be messy.

Financial engines are not.

```text
broker vocabulary
bank vocabulary
spreadsheet vocabulary
        ↓
source normalization
        ↓
canonical financial contracts
        ↓
shared engines
```

That boundary is what lets stocks and mutual funds eventually enter the same investment methodology.

---

## Financial policy is explicit

Some things vary because the **value** changes.

Examples:

```text
cash pools
core-expense categories
target allocation
tax assumptions
FIRE assumptions
```

Those belong in validated `FinancialRules`.

Other things vary because the **algorithm** changes.

Those deserve code boundaries such as adapters, pipelines or strategies.

Keeping those two forms of variation separate prevents configuration from becoming a programming language.

---

## Reliability cuts across every plane

Reliability is not a box at the end of the architecture.

It appears everywhere:

```text
artifact identity
change detection
raw evidence
PENDING_BRONZE replay
self-healing
failure history
forensic logging
Snapshot / Restore
financial reconciliation
```

That is why recovery can usually re-enter the normal pipeline instead of requiring a separate repair architecture.

---

## Why this architecture exists

It optimizes for a few things that matter to this project:

### Evidence durability

The source survives beyond one analytical run.

### Analytical coherence

Canonical financial state is rebuilt as one connected model.

### Inspectability

Ownership, grain and policy are explicit.

### Local operation

The system remains useful without cloud infrastructure.

### Extensibility

New sources or behaviors have identifiable seams rather than requiring edits everywhere.

---

## What it deliberately does not optimize for

This is not a distributed multi-user platform.

It does not need:

```text
distributed transactions
stream processing
cluster scheduling
cloud object storage
microservices
```

The architecture is sophisticated where the financial workflow benefits from sophistication.

Elsewhere, boring is a feature.

---

## Go deeper

### Canonical docs

- [System Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/system-architecture.md)
- [Warehouse Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/warehouse-architecture.md)
- [Design Decisions](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/design-decisions.md)

### Continue the tour

[[03-Follow-the-Data|03 · Follow the Data →]]

[[01-Why-This-Exists|← 01 · Why This Exists]]
