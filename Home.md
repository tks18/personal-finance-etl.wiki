# Personal Finance ETL Wiki

Personal Finance ETL is a local-first financial evidence, reconstruction, analytics, and planning system. This Wiki is the **conceptual learning path** through that system: why the architecture exists, how evidence becomes financial state, where authority lives, and how decisions remain traceable to their inputs.

```mermaid
flowchart TD
    WHY["Why this exists"] --> ARCH["Architecture"] --> DATA["Follow the data"] --> OP["Operational truth"]
    OP --> ID["Evidence · identity · reconciliation"] --> FM["Financial model"]
    FM --> INV["Investment engine"]
    FM --> HH["Cash flow & wealth"]
    INV --> TAX["Tax evidence"]
    HH --> FIRE["FIRE"]
    TAX --> FIRE
    FIRE --> WH["Warehouse & Power BI"] --> REL["Reliability"] --> DEC["Engineering decisions"]
    DEC --> CFG["Configuration"] --> RUN["Running"] --> J["Project journey"]
```

## Choose your route

| If you want to understand... | Start here |
| --- | --- |
| Why a personal-finance project needs this architecture | [01 · Why This Exists](01-Why-This-Exists) |
| The system topology and ownership boundaries | [02 · Architecture Tour](02-Architecture-Tour) |
| How one source becomes a decision | [03 · Follow the Data](03-Follow-the-Data) |
| Runs, artifacts, events and healing | [04 · Operational Truth](04-Operational-Truth) |
| Deterministic IDs and why reconciliation exists | [05 · Evidence, Identity & Reconciliation](05-Evidence-Identity-and-Reconciliation) |
| Household/investment financial semantics | [06 · Financial Model](06-Financial-Model) |
| FIFO, performance, benchmarks and FX | [07 · Investment Engine](07-Investment-Engine) |
| Cash flow, net worth and liquidity | [08 · Cash Flow & Wealth](08-Cash-Flow-and-Wealth) |
| Tax evidence and indicative planning | [09 · Tax Evidence & Planning](09-Tax-Evidence-and-Planning) |
| Deterministic FI + stochastic FIRE | [10 · FIRE & Planning](10-FIRE-and-Planning) |
| Bronze/Silver/Gold and BI serving | [11 · Warehouse & Power BI](11-Warehouse-and-Power-BI) |
| Transactions, healing, snapshots and restore | [12 · Reliability & Recovery](12-Reliability-and-Recovery) |
| Why the system makes these trade-offs | [13 · Engineering Decisions](13-Engineering-Decisions) |
| What is configurable and how to extend safely | [14 · Configuration & Customization](14-Configuration-and-Customization) |
| How to actually operate the application | [15 · Running & Exploring](15-Running-and-Exploring) |
| How the project evolved and where it goes next | [16 · Project Journey & What's Next](16-Project-Journey-and-Whats-Next) |

## How deep should you go?

The Wiki teaches mental models. When you need exact algorithms, schemas, invariants, source paths, or failure behavior, follow the **Go deeper** links into `/docs`. If you only want the fast project showcase, return to the repository README.

You do not need to understand deterministic lot identity before running the application. You *will* eventually understand why it exists if you keep clicking. 😄
