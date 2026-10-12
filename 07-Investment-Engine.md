# 07 · Investment Engine

The Investment Engine is where transaction evidence becomes stateful financial history. Purchases create acquisition lots. Sales consume those lots FIFO. Reconciliation can modify future reconstructed state. Benchmarks follow the timing of deployed capital. FX separates instrument economics from reporting-currency movement.

This is not simply a portfolio dashboard calculation. It is a reconstruction engine whose outputs become canonical evidence for performance, tax, wealth, and planning.

## The chapter in one picture

```mermaid
flowchart LR
    BUY["Purchase"] --> LOT["Acquisition Lot"]
    LOT --> HOLD["Active Inventory"]
    SALE["Sale"] --> FIFO["FIFO Consumption"]
    HOLD --> FIFO
    FIFO --> REAL["Realized Events"]
```

## Canonical investment evidence

**Canonical investment evidence** is easiest to understand as part of the wider investment engine story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

## Purchase to lot

**Purchase to lot** is easiest to understand as part of the wider investment engine story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

## FIFO disposal

**FIFO disposal** is easiest to understand as part of the wider investment engine story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **fifo disposal** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

```mermaid
flowchart TD
    SALE["One Sale"] --> L1["Lot A"]
    SALE --> L2["Lot B"]
    SALE --> L3["Lot C"]
    L1 --> E1["Realized component"]
    L2 --> E2["Realized component"]
    L3 --> E3["Realized component"]
```

## Partial and multi-lot sales

**Partial and multi-lot sales** is easiest to understand as part of the wider investment engine story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

## Holding periods

**Holding periods** is easiest to understand as part of the wider investment engine story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

## Realized-event lineage

**Realized-event lineage** is easiest to understand as part of the wider investment engine story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **realized-event lineage** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Broker reconciliation

**Broker reconciliation** is easiest to understand as part of the wider investment engine story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

```mermaid
flowchart LR
    CAPITAL["Capital deployed"] --> REAL["Real asset"]
    CAPITAL --> BM["Shadow benchmark"]
    REAL --> ACTIVE["Active return"]
    BM --> ACTIVE
```

## Benchmark shadow state

**Benchmark shadow state** is easiest to understand as part of the wider investment engine story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

## XIRR and performance

**XIRR and performance** is easiest to understand as part of the wider investment engine story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **xirr and performance** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Multi-currency attribution

**Multi-currency attribution** is easiest to understand as part of the wider investment engine story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

## Quant-to-Tax handoff

**Quant-to-Tax handoff** is easiest to understand as part of the wider investment engine story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

```mermaid
flowchart LR
    LOCAL["Local-currency economics"] --> INR["Reporting-currency economics"]
    FX["FX movement"] --> INR
    INR --> ATTR["Asset + FX attribution"]
```

## What the engine refuses to pretend

**What the engine refuses to pretend** is easiest to understand as part of the wider investment engine story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **what the engine refuses to pretend** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## The investment engine is a state machine

Vectorized dataframes are excellent for many transformations, but FIFO is inherently stateful. The meaning of the next sale depends on which lots remain after every previous event.

```mermaid
stateDiagram-v2
    [*] --> Empty
    Empty --> Holding: buy
    Holding --> Holding: buy
    Holding --> Holding: partial sale
    Holding --> Empty: full disposal
    Holding --> Holding: reconciliation
```

That is why the implementation does not force every financial workload into one dataframe abstraction.

## Partial disposal

Suppose Lot A contains 100 units and a sale disposes 30.

The remaining lot is still Lot A economically. Its quantity falls to 70, and benchmark-shadow exposure is reduced proportionally. Creating a brand-new lot for the remainder would unnecessarily break continuity.

## Multi-lot disposal and tax state

Now suppose the sale needs 120 units while the oldest lot contains only 50. FIFO consumes the 50, then continues into the next lot. Each consumed component receives its own realized identity and holding-period classification.

This matters because one sale can straddle long-term and short-term holding periods.

## Benchmark shadow portfolios

Every real capital deployment can create corresponding benchmark exposure. The comparison therefore preserves **when capital was deployed**, not merely whether two price series rose by different percentages.

A benchmark is useful when it answers:

> What would the same economic capital have done under the configured alternative?

not:

> What did an unrelated index do between two convenient dates?

## XIRR is reconstructed, not averaged

Money-weighted return depends on dated cash flows. Portfolio XIRR cannot be obtained by averaging security XIRRs.

```text
Portfolio XIRR
= solve(portfolio-level dated cash flows + terminal value)

not

average(ISIN XIRR)
```

The same principle applies to higher-level groupings.

## Typed failure is better than fake zero

When XIRR inputs are invalid, undefined, or non-convergent, the system preserves that state rather than converting failure to `0%`.

Zero is a valid financial answer. “Could not calculate” is a different answer.

## FX makes one return become several questions

For foreign assets, reporting-currency performance combines:

- local asset movement,
- FX translation,
- interaction between the two.

The system preserves local and INR economics so a strengthening asset and weakening currency do not collapse into one unexplained number.

## The Quant-to-Tax boundary

Quant knows which lots were sold and what gain/loss was realized. Tax should consume that evidence, not independently reconstruct FIFO.

Two engines independently calculating the same realized gain would not be redundancy. It would be two competing truths wearing matching shirts.

## A worked mental model

When reading this part of the system, follow the same sequence every time:

1. **Start with evidence.** Identify what was directly observed or configured.
2. **Identify the canonical fact.** Determine how source-specific vocabulary is normalized.
3. **Identify reconstructed state.** Ask whether the system inferred holdings, lots, valuations, classifications, or scenarios.
4. **Find the independent challenge.** Broker state, cash balances, contract validation, or runtime checks may disagree with reconstruction.
5. **Follow the provenance.** Determine which run, identity, event, rule snapshot, or simulation context explains the output.
6. **Only then read the presentation.** Gold and Power BI are the end of the reasoning chain, not the beginning.

That sequence is intentionally repetitive across the Wiki because it is the core habit that makes the architecture understandable.

## Common misconceptions

- **Derived does not mean observed.** Reconstructed state can be deterministic and still remain derived.
- **A successful calculation is not automatically a trustworthy financial answer.** Grain, inputs, and ownership still matter.
- **Current analytical state is not historical operational truth.** DuckDB Meta and the SQLite Control Plane answer different questions.
- **Configuration is not harmless metadata.** Some settings change financial interpretation or stochastic behavior.
- **Presentation is not authority.** A Power BI measure cannot repair upstream semantic ambiguity without creating a second model.

## Where the abstraction stops

This Wiki intentionally stops before physical column-by-column contracts, complete algorithms, and every validation branch. Those belong in `/docs`, where the implementation is specified precisely. The Wiki's job is to leave the reader with a correct mental model and enough vocabulary to read those specifications without getting ambushed by terminology.

## Go deeper in `/docs`

- [Fifo And Realized Events](../docs/finance/fifo-and-realized-events.md)
- [Investment Performance And Risk](../docs/finance/investment-performance-and-risk.md)

## Continue the journey

← **Previous:** [06 · Financial Model](06-Financial-Model)
**Next:** [08 · Cash Flow & Wealth](08-Cash-Flow-and-Wealth) →
