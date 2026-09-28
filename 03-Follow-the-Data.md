# 03 · Follow the Data

Architecture becomes easier to understand when we follow one piece of evidence through the system.

Imagine a new mutual-fund broker snapshot appears.

---

## 1 · Discover the evidence

The application first identifies the source and asks:

```text
Is this new?
Has it changed?
Was it renamed?
Is it already synchronized?
```

The Control Plane provides the operational memory needed to answer those questions.

---

## 2 · Preserve the evidence

Before the analytical model becomes the only representation of the source, actionable evidence is persisted behind the Control Plane boundary.

That gives the project a useful asymmetry:

> **Derived state can be disposable because evidence is not.**

---

## 3 · Synchronize Bronze

The artifact enters the normal Bronze synchronization lifecycle.

```mermaid
flowchart LR
    A["Actionable Artifact"] --> P["PENDING_BRONZE"]
    P --> E["Extract"]
    E --> B["Synchronize Bronze"]
    B --> S["SYNCED"]
```

Bronze has two broad replacement behaviors.

### Current/reference state

The complete Bronze table can be replaced.

### Historical/file-owned state

Only the rows owned by the changed artifact are replaced.

That distinction lets historical evidence accumulate without forcing every run to reload every source file.

---

## 4 · Read complete Bronze

Incremental ingestion stops at Bronze.

The analytical model does **not** try to incrementally patch every downstream table.

Instead:

```text
incremental evidence synchronization
        ↓
complete Bronze state
        ↓
deterministic analytical rebuild
```

For this local workload, that is a very attractive trade-off.

---

## 5 · Build canonical finance

Source-specific names and shapes are normalized into financial contracts.

The pipeline stops asking:

> What did this broker call the field?

and starts asking:

> What financial concept does this represent?

That is the anti-corruption boundary between vendor data and the financial model.

---

## 6 · Enter the financial engines

Canonical state then feeds the parts of the system that need richer behavior.

For investments:

```text
transactions
+
market state
+
instrument metadata
+
benchmark state
        ↓
FIFO / reconciliation / returns / tax-aware state
```

For the household:

```text
income
expenses
transfers
opening balances
investment state
        ↓
cash flow / wealth / planning
```

---

## 7 · Publish Silver and Gold

The analytical outputs are published through explicit contracts.

Silver preserves reusable canonical financial state.

Gold serves decision-oriented grains for Power BI and application consumption.

The current warehouse exposes:

```text
20 Silver contracts
17 Gold marts
```

but the important idea is not the count.

It is that every persistent analytical dataset has an explicit identity and grain.

---

## 8 · Reach the decision surface

The same financial engine can support:

```text
Power BI
CLI
Desktop
```

without reimplementing the financial methodology in each interface.

---

## What happens if analytical state disappears?

This is where the lifecycle becomes more interesting.

If the Control Plane says an artifact is synchronized but required Bronze/Meta state is missing, the artifact can be returned to:

```text
PENDING_BRONZE
```

The next run then sends it through the **same normal path**.

```text
new
+
changed
+
PENDING_BRONZE
        ↓
normal ingestion
```

Recovery therefore reuses production behavior.

---

## What happens if a source file is renamed?

A pure rename is treated as identity migration rather than new financial evidence.

The path-derived identity moves across the operational and analytical bookkeeping while the underlying evidence remains the same.

---

## The lifecycle in one sentence

> **Preserve evidence incrementally, reconstruct finance deterministically, publish decisions selectively.**

That sentence explains a surprising amount of the architecture.

---

## Go deeper

### Canonical docs

- [Data Lifecycle](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/data-lifecycle.md)
- [Bronze Data Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/bronze-data-contracts.md)
- [Adding a Data Source](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/adding-data-sources.md)

### Continue the tour

[[04 · Operational Truth →|04-Operational-Truth]]

[[← 02 · Architecture Tour|02-Architecture-Tour]]
