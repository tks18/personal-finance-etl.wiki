# Personal Finance ETL Wiki

I built Personal Finance ETL because “what is my financial position?” turned out to be a much harder question than opening a spreadsheet and adding a few balances.

This Wiki is the **guided learning layer** for the project. It explains how the system thinks: what counts as evidence, why operational history lives separately from analytics, how investment state is reconstructed, why reconciliation is explicit, how tax evidence is derived, and why FIRE sits at the very end of the chain.

If you want exact schemas, function-level behavior, invariants, or physical contracts, jump into the canonical [`/docs`](https://github.com/tks18/personal-finance-etl/blob/master/docs/README.md). Here, the goal is to build the mental model first.

## The whole system in one picture

```mermaid
flowchart TB
    SRC["Financial evidence<br/>SQLite · broker files · market data · mappings"]
    CP["SQLite Control Plane<br/>identity · payloads · runs · events · provenance"]
    BR["DuckDB Bronze<br/>persistent source-shaped state"]
    CAN["Canonical financial model<br/>household · investments · currency · benchmark"]
    Q["Quant reconstruction<br/>FIFO · realized events · reconciliation · performance"]
    TAX["Tax evidence<br/>ledger + Quant → TaxEvents"]
    W["Wealth & FIRE<br/>cash flow · net worth · stochastic planning"]
    PUB["Silver + Gold<br/>contract-governed analytical publication"]
    APP["Power BI · CLI · Desktop"]

    SRC --> CP --> BR --> CAN
    CAN --> Q --> TAX
    CAN --> W
    Q --> W
    TAX --> W
    CAN --> PUB
    Q --> PUB
    TAX --> PUB
    W --> PUB --> APP
```

The important idea is that this is not one long dataframe transformation. Different parts of the system own different kinds of truth.

## Choose a path

| If you want to understand… | Start here |
| --- | --- |
| Why this exists | [[Why This Exists|01-Why-This-Exists]] |
| The architecture | [[Architecture Tour|02-Architecture-Tour]] |
| How one source artifact becomes analytics | [[Follow the Data|03-Follow-the-Data]] |
| Control Plane and operational truth | [[Operational Truth|04-Operational-Truth]] |
| The financial ontology | [[Financial Model|05-Financial-Model]] |
| FIFO, returns and investment state | [[Investment Engine|06-Investment-Engine]] |
| Household cash flow and wealth | [[Cash Flow & Wealth|07-Cash-Flow-and-Wealth]] |
| FIRE and Monte Carlo | [[FIRE & Planning|08-FIRE-and-Planning]] |
| DuckDB and Power BI | [[Warehouse & Power BI|09-Warehouse-and-Power-BI]] |
| Failure, healing and restore | [[Reliability & Recovery|10-Reliability-and-Recovery]] |
| Why the architecture looks this way | [[Engineering Decisions|11-Engineering-Decisions]] |
| How the project evolved | [[Project Journey & What's Next|12-Project-Journey-and-Whats-Next]] |
| Identity and reconciliation | [[Evidence, Identity & Reconciliation|13-Evidence-Identity-and-Reconciliation]] |
| Tax evidence | [[Tax Evidence & Planning|14-Tax-Evidence-and-Planning]] |
| Configuration and extension | [[Configuration & Customization|15-Configuration-and-Customization]] |
| How to run and explore it | [[Running & Exploring|16-Running-and-Exploring]] |

## Four kinds of truth

The easiest way to understand the platform is to stop treating every row as the same kind of fact.

```mermaid
flowchart LR
    E["Observed evidence"] --> C["Canonical facts"]
    C --> R["Reconstructed state"]
    R --> P["Decision / presentation state"]
    E --> O["Operational provenance"]
```

- **Observed evidence** comes from source systems and files.
- **Canonical facts** normalize that evidence into stable financial concepts.
- **Reconstructed state** is computed when the world does not provide a complete observation, such as FIFO lots or historical US holdings.
- **Presentation state** answers decision questions for BI and planning.
- **Operational provenance** records how the system obtained, changed, synchronized, and published all of the above.

Keeping those categories separate is one of the reasons the system can be sophisticated without becoming intellectually slippery.

## The current analytical surface

The current registry contains **66 contracts**:

- **20 Bronze** contracts for source-shaped persistence,
- **24 Silver** contracts for canonical analytical state,
- **22 Gold** contracts for decision-facing outputs.

Those numbers are useful orientation, but the deeper point is contractual ownership. Every analytical output has a layer, physical destination, grain, producer, and publication order. A dataframe does not earn a warehouse table merely because it survived a function call.

## How this Wiki differs from the technical docs

The Wiki deliberately explains *why* before *exactly how*.

For example, this Wiki explains why deterministic identity matters when a broker file is renamed or when one sale consumes three acquisition lots. The technical docs then specify canonical serialization, namespaces, field order, hashing, and replay semantics.

That division keeps the learning path humane while preserving a very deep engineering reference underneath it.

## A guided tour, not a second technical manual

The Wiki is intentionally opinionated about sequence. Architecture comes before table schemas. Financial meaning comes before formulas. Reconciliation comes before FIRE. Reliability comes before “what's next.”

That ordering mirrors the dependency structure of the software and the dependency structure of financial trust.

## What you should be able to explain after the tour

By the end of the Wiki, you should be able to answer:

- Why are SQLite and DuckDB both present?
- Why is Bronze incremental while Silver/Gold rebuild?
- What is observed versus reconstructed financial state?
- Why are US historical holdings and canonical FIFO separate?
- What happens when broker state disagrees with reconstructed state?
- Why does Tax consume Quant realized events?
- What does FIRE actually model, and what does it not claim?
- How does the system recover from failures or restore a snapshot?
- Where should a new source, rule, contract or Gold mart be added?

If those answers are clear, the detailed docs become dramatically easier to navigate.

## The project in one sentence

Personal Finance ETL is a local-first system that turns fragmented financial evidence into reconciled, contract-governed analytical state and then uses that state for household, investment, tax and long-horizon planning decisions.

The rest of the Wiki is basically that sentence unfolded carefully.

## Go deeper

- [Technical documentation](https://github.com/tks18/personal-finance-etl/blob/master/docs/README.md)
- [Source repository](https://github.com/tks18/personal-finance-etl)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]


## Guided Wiki journey

1. [01 · Why This Exists](01-Why-This-Exists)
2. [02 · Architecture Tour](02-Architecture-Tour)
3. [03 · Follow the Data](03-Follow-the-Data)
4. [04 · Operational Truth](04-Operational-Truth)
5. [13 · Evidence, Identity & Reconciliation](05-Evidence-Identity-and-Reconciliation)
6. [05 · Financial Model](06-Financial-Model)
7. [06 · Investment Engine](07-Investment-Engine)
8. [07 · Cash Flow & Wealth](08-Cash-Flow-and-Wealth)
9. [14 · Tax Evidence & Planning](09-Tax-Evidence-and-Planning)
10. [08 · FIRE & Planning](10-FIRE-and-Planning)
11. [09 · Warehouse & Power BI](11-Warehouse-and-Power-BI)
12. [10 · Reliability & Recovery](12-Reliability-and-Recovery)
13. [11 · Engineering Decisions](13-Engineering-Decisions)
14. [15 · Configuration & Customization](14-Configuration-and-Customization)
15. [16 · Running & Exploring the System](15-Running-and-Exploring)
16. [12 · Project Journey & What's Next](16-Project-Journey-and-Whats-Next)

The final chapter, **Project Journey & What's Next**, is intentionally the epilogue after the system, finance, reliability, configuration, and operating model are understood.
