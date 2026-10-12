# Personal Finance ETL Wiki

Personal Finance ETL is a local-first financial evidence, reconstruction, analytics, and planning system. This Wiki teaches **how to think about the system**: what kinds of truth it preserves, why the architecture is split the way it is, how financial state is reconstructed, and how that state becomes decisions.

If the repository README is the showcase and `/docs` is the engineering specification, this Wiki is the guided tour between them.

```mermaid
flowchart TB
    WHY["Why this exists"] --> ARCH["Architecture"]
    ARCH --> DATA["Follow the data"]
    DATA --> TRUTH["Operational truth"]
    TRUTH --> EVID["Evidence / identity / reconciliation"]
    EVID --> FIN["Financial model"]
    FIN --> INV["Investment engine"]
    FIN --> HH["Cash flow & wealth"]
    INV --> TAX["Tax evidence"]
    HH --> FIRE["FIRE"]
    TAX --> FIRE
    FIRE --> WH["Warehouse & Power BI"]
    WH --> REL["Reliability"]
    REL --> DEC["Engineering decisions"]
    DEC --> CFG["Configuration"]
    CFG --> RUN["Running the system"]
    RUN --> JOURNEY["Project journey & what's next"]
```

## How to use this Wiki

Read it front to back if you want the complete mental model. Jump directly to a domain if you already know the architecture. Every chapter ends with links into the deeper `/docs` specification.

The teaching sequence deliberately begins with **why** and ends with **where the project goes next**. The final chapter is an epilogue, not a surprise detour halfway through the architecture.

## Guided journey

1. [01 · Why This Exists](01-Why-This-Exists)
2. [02 · Architecture Tour](02-Architecture-Tour)
3. [03 · Follow the Data](03-Follow-the-Data)
4. [04 · Operational Truth](04-Operational-Truth)
5. [05 · Evidence, Identity & Reconciliation](05-Evidence-Identity-and-Reconciliation)
6. [06 · Financial Model](06-Financial-Model)
7. [07 · Investment Engine](07-Investment-Engine)
8. [08 · Cash Flow & Wealth](08-Cash-Flow-and-Wealth)
9. [09 · Tax Evidence & Planning](09-Tax-Evidence-and-Planning)
10. [10 · FIRE & Planning](10-FIRE-and-Planning)
11. [11 · Warehouse & Power BI](11-Warehouse-and-Power-BI)
12. [12 · Reliability & Recovery](12-Reliability-and-Recovery)
13. [13 · Engineering Decisions](13-Engineering-Decisions)
14. [14 · Configuration & Customization](14-Configuration-and-Customization)
15. [15 · Running & Exploring](15-Running-and-Exploring)
16. [16 · Project Journey & What's Next](16-Project-Journey-and-Whats-Next)

## Choose a route

| I want to understand... | Start here |
| --- | --- |
| Why the system became this complex | [Why This Exists](01-Why-This-Exists) |
| The complete topology | [Architecture Tour](02-Architecture-Tour) |
| How a file becomes a decision | [Follow the Data](03-Follow-the-Data) |
| Why SQLite and DuckDB have different jobs | [Operational Truth](04-Operational-Truth) |
| Identity, reconstruction and disagreement | [Evidence, Identity & Reconciliation](05-Evidence-Identity-and-Reconciliation) |
| Financial semantics | [Financial Model](06-Financial-Model) |
| FIFO, performance, FX and reconciliation | [Investment Engine](07-Investment-Engine) |
| Household state and net worth | [Cash Flow & Wealth](08-Cash-Flow-and-Wealth) |
| Tax preparation evidence | [Tax Evidence & Planning](09-Tax-Evidence-and-Planning) |
| FIRE and uncertainty | [FIRE & Planning](10-FIRE-and-Planning) |
| BI serving model | [Warehouse & Power BI](11-Warehouse-and-Power-BI) |
| Failure and recovery | [Reliability & Recovery](12-Reliability-and-Recovery) |
| Why the architecture makes these trade-offs | [Engineering Decisions](13-Engineering-Decisions) |
| How behavior is controlled or extended | [Configuration & Customization](14-Configuration-and-Customization) |
| How to actually run it | [Running & Exploring](15-Running-and-Exploring) |
| How it evolved and what comes next | [Project Journey & What's Next](16-Project-Journey-and-Whats-Next) |

## One rule for the whole Wiki

**Follow authority before following presentation.** When two numbers disagree, ask which layer owns the meaning, which evidence supports it, and what reconciliation or validation exists. That habit explains most of the architecture.
