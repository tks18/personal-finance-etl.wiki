# Personal Finance ETL Wiki

> **A guided tour of how fragmented financial evidence becomes reconciled financial state, decision-ready analytics, and forward-looking planning.**

This Wiki is the **TEACH** layer of Personal Finance ETL.

The repository README shows what the project can do. The canonical `/docs` specifications define exactly how the implementation works. This Wiki sits between them: it builds the mental models that make the deeper engineering easier to understand.

```mermaid
flowchart LR
    E["Evidence\nfiles · broker observations · market data · config"]
    C["Canonical facts\nnormalized financial meaning"]
    R["Reconstructed state\nFIFO · valuations · reconciliation"]
    A["Analytics\nGold · Power BI · Tax"]
    P["Planning\nwealth · FIRE · simulation"]

    E --> C --> R --> A --> P
```

## Pick your route

| If you want to understand... | Start here |
| --- | --- |
| Why I built this instead of another spreadsheet | [[Why This Exists|01-Why-This-Exists]] |
| The full architecture without reading source code | [[Architecture Tour|02-Architecture-Tour]] |
| How one piece of evidence travels through the system | [[Follow the Data|03-Follow-the-Data]] |
| Why SQLite and DuckDB deliberately have different jobs | [[Operational Truth|04-Operational-Truth]] |
| Identity, replay, and reconciliation | [[Evidence, Identity & Reconciliation|05-Evidence-Identity-and-Reconciliation]] |
| The financial model itself | [[Financial Model|06-Financial-Model]] |
| FIFO, valuations, performance, FX, and benchmarks | [[Investment Engine|07-Investment-Engine]] |
| Household cash flow, budgets, and net worth | [[Cash Flow & Wealth|08-Cash-Flow-and-Wealth]] |
| Tax evidence and indicative estimation | [[Tax Evidence & Planning|09-Tax-Evidence-and-Planning]] |
| FI targets and Monte Carlo planning | [[FIRE & Planning|10-FIRE-and-Planning]] |
| Warehouse layers and Power BI | [[Warehouse & Power BI|11-Warehouse-and-Power-BI]] |
| Failure, recovery, snapshots, and convergence | [[Reliability & Recovery|12-Reliability-and-Recovery]] |
| Why the architecture is shaped this way | [[Engineering Decisions|13-Engineering-Decisions]] |
| What can be configured safely | [[Configuration & Customization|14-Configuration-and-Customization]] |
| How code moves from edit to trusted release | [[Developer & Release Engineering|15-Developer-and-Release-Engineering]] |
| How to install, run, and explore the application | [[Running & Exploring|16-Running-and-Exploring]] |
| How the project evolved and what deserves to come next | [[Project Journey & What's Next|17-Project-Journey-and-Whats-Next]] |

## One rule for reading the Wiki

Do not treat every number the system produces as the same kind of truth.

The project intentionally distinguishes **observed evidence**, **canonical facts**, **reconstructed state**, **estimates**, and **stochastic projections**. Much of the architecture exists to stop those categories from quietly collapsing into one suspiciously confident spreadsheet cell.

If you want exact schemas, source excerpts, algorithms, invariants, and failure semantics, jump into the [canonical docs](https://github.com/tks18/personal-finance-etl/blob/master/docs/README.md).

[[Start the tour →|01-Why-This-Exists]]
