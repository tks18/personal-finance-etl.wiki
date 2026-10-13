# 01 · Why This Exists

Personal Finance ETL did not begin as an architecture exercise. It began with a much less glamorous problem: financial evidence was scattered across household transactions, broker exports, market files, reference masters, and reporting workbooks, while the questions I wanted to answer crossed all of them.

A spreadsheet can total a column. The harder question is whether the total still means the same thing after a broker corrects history, a file moves, an FX observation is missing, a sale consumes three acquisition lots, or the current broker position disagrees with the position reconstructed from transactions. That is the gap this system gradually grew to fill.

## The original question kept getting harder

```mermaid
flowchart TD
    Q1["What did I earn and spend?"] --> Q2["What do I own and owe?"]
    Q2 --> Q3["What is it worth now?"]
    Q3 --> Q4["How did investments actually perform?"]
    Q4 --> Q5["Does reconstructed state agree with observed state?"]
    Q5 --> Q6["What is realized, taxable, liquid, or available for FIRE?"]
    Q6 --> Q7["Can every answer be explained later?"]
```

Each question introduced a different kind of truth. Cash movement is not market value. A broker snapshot is not transaction history. Reconstructed holdings are not independent observations. An indicative tax estimate is not statutory liability. A Monte Carlo path is not a forecast carved into granite.

Once those distinctions mattered, the project stopped being “an ETL script” in any useful sense.

## The real problem was fragmented evidence

The system consumes evidence with different shapes and different authority:

- household transactions and balances;
- Indian equity and mutual-fund snapshots;
- US purchase and sale history;
- historical market prices;
- benchmark observations;
- currency and FX history;
- financial rules and model assumptions.

The first architectural lesson was simple: **do not destroy source meaning too early**. Raw evidence needs to survive long enough to explain the canonical state built from it.

```mermaid
mindmap
  root((Financial evidence))
    Household
      Income
      Expenses
      Transfers
      Assets
      Liabilities
    Investments
      Purchases
      Sales
      Broker snapshots
      Market prices
      Benchmarks
    Context
      FX
      Macro data
      Financial rules
```

## Why reconciliation became a first-class idea

Transaction history can reconstruct a position. A broker can independently report a position. Those two values may disagree.

The tempting implementation is to overwrite one with the other and move on. That produces a tidy number and a terrible audit trail.

Personal Finance ETL instead treats disagreement as information. Quantity and cost-basis reconciliation become explicit events that alter future reconstructed state without pretending the original transaction evidence never existed.

That principle eventually spread beyond investments: cash-flow reconciliation, tax evidence quality, source freshness, and Control Plane healing all follow the same instinct. **Do not hide disagreement merely because dashboards prefer smooth surfaces.**

## Why local-first is part of the design

The data is personal, sensitive, and small enough to process comfortably on one machine. That makes local-first an unusually good fit:

```mermaid
flowchart LR
    E["Private financial evidence"] --> L["Local processing"]
    L --> S["Local operational state"]
    L --> W["Local analytical warehouse"]
    W --> BI["Power BI / local analysis"]
    S --> R["Replay / recovery"]
```

Local-first does not mean architecture-free. SQLite still needs transactional ownership. DuckDB still needs clear warehouse contracts. Parallel workers still need failure semantics. Financial calculations still need explicit grain and provenance.

It simply means those problems are solved without shipping the financial universe to somebody else's cloud because distributed infrastructure looks impressive in a diagram.

## The system that emerged

Over time the project accumulated four responsibilities:

| Responsibility | What it answers |
| --- | --- |
| **Preserve evidence** | What did the source actually say? |
| **Reconstruct financial state** | What holdings, lots, balances and values follow from that evidence? |
| **Support decisions** | What do performance, tax, wealth and FIRE analytics say? |
| **Preserve provenance** | Which run, artifact, rule and event produced the answer? |

These responsibilities form a loop rather than a pipeline with a dead end.

```mermaid
flowchart LR
    E["Preserve evidence"] --> R["Reconstruct state"]
    R --> D["Support decisions"]
    D --> P["Preserve provenance"]
    P --> E
```

## What this Wiki is going to teach

The repository README shows the system quickly. `/docs` specifies it in implementation-level detail. This Wiki sits between them.

The journey starts with architecture, then follows evidence through the pipeline, then separates operational truth from analytical truth. Only after those foundations are clear does it enter the financial engines: canonical semantics, investment reconstruction, household wealth, Tax, and FIRE. The final chapters explain the warehouse, reliability model, engineering trade-offs, configuration, day-to-day operation, and the project journey.

That order is deliberate. FIFO makes more sense after identity. FIRE makes more sense after wealth. Recovery makes more sense after the transaction boundary. Architecture is easier when the problems it solves are visible.

> The project became sophisticated gradually. The Wiki does not require the reader to experience that sophistication in the same chaotic order. 😄

## Go deeper

- [Project story](../docs/about/project.md)
- [System architecture](../docs/architecture/system-architecture.md)
- [Financial model](../docs/finance/financial-model.md)

## Continue

**Next:** [02 · Architecture Tour](02-Architecture-Tour) →
