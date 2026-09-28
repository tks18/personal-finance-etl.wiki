# Personal Finance ETL Wiki

Welcome to the guided tour of **Personal Finance ETL**.

This Wiki has one job:

> **Help me explain how I think about the system.**

If you want the project snapshot, start with the repository README.

If you want exact schemas, formulas, contracts, configuration fields or implementation details, use [`/docs`](https://github.com/tks18/personal-finance-etl/tree/master/docs).

If you want the implementation itself, the source is the final authority.

```text
README  → SHOW
Wiki    → TEACH
/docs   → SPECIFY
Code    → PROVE
```

---

## What is Personal Finance ETL?

It started as a way to answer a personal question:

> **Where do I actually stand financially?**

That question eventually became a local financial data platform that combines:

```text
financial evidence
      ↓
data engineering
      ↓
financial reconstruction
      ↓
investment analytics
      ↓
cash flow + wealth
      ↓
planning
```

The current system uses an authoritative SQLite Control Plane, a DuckDB analytical warehouse, Polars transformations, stateful investment accounting, Power BI, CLI/Desktop surfaces and a fully local documentation runtime.

But the technology is not the interesting part by itself.

The interesting part is how those pieces work together to turn messy evidence into financial state I can inspect and challenge.

---

## The guided tour

| Stop | Question |
| --- | --- |
| [[01 · Why This Exists|01-Why-This-Exists]] | What problem forced this project to exist? |
| [[02 · Architecture Tour|02-Architecture-Tour]] | What are the major planes of the system? |
| [[03 · Follow the Data|03-Follow-the-Data]] | What happens to one piece of evidence from discovery to decision support? |
| [[04 · Operational Truth|04-Operational-Truth]] | Why does the application need memory outside the analytical warehouse? |
| [[05 · Financial Model|05-Financial-Model]] | How does raw activity become financial meaning? |
| [[06 · Investment Engine|06-Investment-Engine]] | How do lots, reconciliation, benchmarks and returns fit together? |
| [[07 · Cash Flow & Wealth|07-Cash-Flow-and-Wealth]] | How does the household model reconstruct cash and wealth? |
| [[08 · FIRE & Planning|08-FIRE-and-Planning]] | How does current financial state become planning state? |
| [[09 · Warehouse & Power BI|09-Warehouse-and-Power-BI]] | Why do Bronze, Silver and Gold exist? |
| [[10 · Reliability & Recovery|10-Reliability-and-Recovery]] | What happens when state drifts or execution fails? |
| [[11 · Engineering Decisions|11-Engineering-Decisions]] | Which design choices define the project? |
| [[12 · Project Journey & What's Next|12-Project-Journey-and-Whats-Next]] | How did the project get here, and what comes next? |

---

## The system in one picture

```mermaid
flowchart LR
    E["Financial Evidence"] --> O["Operational Truth"]
    O --> A["Analytical State"]
    A --> F["Financial Meaning"]
    F --> D["Decision Support"]
    D --> P["Planning"]
```

Every page in this Wiki is really an explanation of one transition in that chain.

---

## A few principles before entering

### Preserve evidence

Derived state can be rebuilt. Original evidence deserves a stronger durability boundary.

### Respect grain

A correct calculation at the wrong grain can still be financially wrong.

### Reconcile against independent truth

A model becomes more useful when something outside the model can challenge it.

### Keep policy explicit

Financial assumptions should be inspectable rather than buried in presentation logic.

### Use the compute model that fits

Tabular transformations, FIFO state transitions and Monte Carlo simulation are different problems. They do not need to pretend otherwise.

### Generalize from working behaviour

I would rather extract an abstraction from a system I use than design universality before the variation exists.

---

## Start here

[[Begin the guided tour →|01-Why-This-Exists]]

### Go deeper

- [Technical documentation](https://github.com/tks18/personal-finance-etl/tree/master/docs)
- [Source code](https://github.com/tks18/personal-finance-etl)
- [PyPI](https://pypi.org/project/personal-finance-etl/)
