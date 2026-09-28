# 09 · Warehouse & Power BI

The warehouse is Medallion-inspired, but the layers exist because they solve different problems in this application.

```text
Evidence
   ↓
Bronze
   ↓
Canonical Finance
   ↓
Silver
   ↓
Gold
   ↓
Power BI
```

---

## Bronze · persistent source state

Bronze is the incremental boundary.

It preserves source-shaped analytical state across runs.

The current system has **16 Bronze contracts** with two broad behaviors:

```text
current/reference data
→ full replace

historical/file-owned data
→ replace changed artifact partition
```

Bronze lets the expensive part of source history remain persistent while downstream finance stays deterministic.

---

## Silver · canonical financial state

Silver is where provider vocabulary disappears.

The current system has **20 Silver contracts** covering reusable financial dimensions, transactions, market state and deep investment analytics.

One especially important fact is the lot-grain investment state.

That grain survives because collapsing lots too early would destroy:

```text
purchase history
holding period
realized/unrealized distinction
tax state
lot-level performance
```

Silver exists to preserve reusable financial meaning, not dashboard convenience.

---

## Gold · decision support

Gold is intentionally curated.

The current system has **17 Gold marts** across areas such as:

```text
wealth
cash flow
planning
portfolio management
investment analytics
```

Gold should answer a decision question at a declared grain.

It should not become a warehouse attic where every intermediate calculation goes to retire. 😄

---

## Grain is part of the contract

Examples:

```text
Month
Month-Asset
Month-ISIN
Date-ISIN
Date-Portfolio
```

A table name alone is not enough.

Consumers need to know what one row means.

That is why grain is explicit in the analytical contract registry.

---

## Non-additive metrics stay upstream of BI

Some metrics cannot be safely averaged or summed.

XIRR is the classic example.

```text
Portfolio XIRR
≠
average(ISIN XIRR)
```

The financial engine reconstructs target-grain cash flows and computes the metric there.

Power BI receives a decision-ready result instead of being asked to recreate complex financial methodology in DAX.

---

## What Power BI should do

Power BI is excellent at:

```text
filtering
slicing
visual comparison
interaction
decision presentation
```

It should not need to become the canonical implementation of FIFO, tax lots or Monte Carlo simulation.

The boundary is:

> **Python computes financial meaning. Gold serves it. Power BI explores it.**

---

## Meta stays lean

DuckDB Meta contains current analytical context, including the current data-contract projection.

Historical operational memory stays in SQLite.

Again:

```text
Control Plane
→ history / operational truth

Meta
→ current analytical projection
```

---

## Physical contracts are interfaces

Once Power BI consumes a table, its schema is no longer merely an implementation detail.

Changing:

```text
column name
grain
metric semantics
```

can be a breaking interface change.

That is why the project treats persisted contracts with similar discipline to code interfaces.

---

## Go deeper

### Canonical docs

- [Warehouse Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/warehouse-architecture.md)
- [Bronze Data Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/bronze-data-contracts.md)
- [Silver Data Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/silver-data-contracts.md)
- [Gold Data Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/gold-data-contracts.md)

### Continue the tour

[[10 · Reliability & Recovery →|10-Reliability-and-Recovery]]

[[← 08 · FIRE & Planning|08-FIRE-and-Planning]]
