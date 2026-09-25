# 01 · Why This Exists

Personal Finance ETL began with a question that sounds much smaller than the system it eventually produced:

> **Where exactly do I stand financially?**

A collection of statements can answer pieces of that question.

It cannot automatically produce one coherent financial truth.

---

## The first problem was not ETL

Suppose I have:

```text
bank transactions
broker transactions
broker holdings
market prices
reference masters
opening balances
tax rules
```

Loading those into a database is useful.

But the questions I actually care about are closer to:

```text
What happened?
What does it mean financially?
Does the reconstructed state reconcile?
What is everything worth now?
What tax is embedded in that state?
How has the capital performed?
What does this mean for long-term planning?
```

Those are different questions.

The project grew because answering one exposed the next.

---

## The problem ladder

```mermaid
flowchart TB
    FILES["I have financial files"] --> INGEST["Can I ingest them reliably?"]
    INGEST --> SEM["What do the transactions mean?"]
    SEM --> STATE["Can I reconstruct financial state?"]
    STATE --> REC["Does it reconcile?"]
    REC --> VALUE["What is the current economic value?"]
    VALUE --> TAX["What is the tax-aware value?"]
    TAX --> PERF["How has the capital performed?"]
    PERF --> PLAN["What does this imply for future decisions?"]
```

That ladder is effectively the history of the project.

---

## Why a spreadsheet eventually stopped being enough

Spreadsheets are excellent interfaces.

I still use Excel and Power BI extensively.

The problem was not "Excel bad."

The problem was that the underlying financial state had become too connected for manual reconstruction to remain the right foundation.

Consider an investment sale.

It can affect:

```text
broker quantity
FIFO lot inventory
realized gain/loss
holding classification
tax state
benchmark state
portfolio return
household wealth
future FIRE state
```

That is one event crossing multiple analytical domains.

The answer was not a larger workbook.

It was a proper financial data model underneath the interfaces.

---

## Why reconciliation became a design principle

A financial model that only produces outputs from its own assumptions can look convincing while being wrong.

I wanted independent state capable of challenging it.

### Investments

```text
transaction-reconstructed quantity
        vs
broker-reported quantity
```

### Cash

```text
activity-reconstructed closing cash
        vs
actual closing cash-pool state
```

The difference is not noise to hide.

It is evidence.

That thinking influenced the architecture far beyond finance.

---

## Why raw evidence became important

Once the source population grew, another question appeared:

> If derived state is wrong or lost, what exactly can I rebuild from?

That led toward:

```text
source artifact
      ↓
identity
      ↓
content hash
      ↓
persisted payload
      ↓
derived analytical state
```

Eventually that became the SQLite Control Plane.

The project stopped treating the filesystem as the only memory of what had been ingested.

---

## The production workload

As of **24 September 2026**, my environment contains:

```text
1,608 source artifacts
```

The broker component alone grows by roughly:

```text
+1 stock snapshot/day
+1 mutual-fund snapshot/day
```

alongside:

```text
historical transactions
market/reference files
masters
mappings
opening-state inputs
personal-finance SQLite data
```

At that point:

```text
discover everything
≠
reprocess everything
```

became an important engineering distinction.

---

## The architecture followed the workload

```mermaid
flowchart LR
    GROW["Growing Source History"] --> HASH["Hash / Change Detection"]
    HASH --> RAW["Durable Raw Evidence"]
    RAW --> BR["Persistent Bronze"]
    BR --> FULL["Complete Analytical State"]
    FULL --> REBUILD["Deterministic Rebuild"]
```

The result is an intentionally asymmetric system:

> **Incrementalize expensive source synchronization. Rebuild derived financial truth from complete state.**

That trade-off is central to the current architecture.

---

## Why finance and data engineering merged

The more I built the system, the more similar the questions became.

| Finance / accounting question | Engineering equivalent |
| --- | --- |
| What evidence supports this? | Lineage / provenance |
| Does it reconcile? | Data quality / validation |
| What does this transaction mean? | Semantic modelling |
| What controls exist? | Reliability |
| What is the reporting grain? | Data modelling |
| What assumptions were used? | Configuration provenance |

This project lives in that overlap.

---

## Why the project is local-first

The data is financially sensitive.

The workload also does not require cloud infrastructure.

So the current system runs locally with:

```text
Python
SQLite
DuckDB
Polars
NumPy / Numba
Power BI
```

That gives the project:

```text
privacy
low operational overhead
fast local analytics
direct integration with desktop workflows
```

without adding infrastructure merely to make the architecture look larger.

---

## Why the project kept growing

The scope did not expand because I wanted more features on a README.

It expanded because the financial questions are connected.

```mermaid
flowchart LR
    LEDGER["Household Ledger"] --> WEALTH["Wealth"]
    INV["Investment State"] --> WEALTH
    INV --> TAX["Tax"]
    TAX --> WEALTH
    INV --> PERF["Performance"]
    WEALTH --> FIRE["FIRE"]
    PERF --> FIRE
```

If investment tax changes after-tax wealth, and after-tax wealth feeds FIRE, those cannot be completely isolated spreadsheets if I want one coherent state.

---

## The project today

Personal Finance ETL now combines:

```text
an operational Control Plane
a local analytical warehouse
canonical financial modelling
FIFO tax-lot accounting
broker reconciliation
shadow benchmark portfolios
cash-flow-aware performance
household cash reconciliation
tax-aware wealth
FIRE / Monte Carlo
Power BI
CLI + desktop surfaces
```

But the original question is still visible underneath all of it:

> **Can I trust the financial state enough to make decisions from it?**

Everything else exists in service of that.

---

## Go deeper

### Canonical docs

- [Project Overview](https://github.com/tks18/personal-finance-etl/blob/master/docs/about/project.md)
- [Financial Model](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/financial-model.md)
- [Design Decisions](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/design-decisions.md)

### Continue the tour

**← [[Home]] · Next → [[Architecture Tour|02-Architecture-Tour]]**
