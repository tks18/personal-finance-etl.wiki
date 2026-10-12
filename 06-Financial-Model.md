# 06 · Financial Model

The financial model is the semantic bridge between messy source vocabulary and decision-ready state. It distinguishes income from transfers, book state from market state, observed evidence from reconstructed state, and realized economics from unrealized exposure.

The point is not to build the largest possible ontology. It is to create enough explicit financial meaning that downstream engines do not need to guess what a row represents.

## The chapter in one picture

```mermaid
flowchart TB
    HH["Household Evidence"] --> CF["Cash-flow facts"]
    INV["Investment Evidence"] --> IS["Investment state"]
    CF --> W["Wealth"]
    IS --> W
    W --> TAX["Tax-aware state"]
    TAX --> PLAN["Planning"]
```

## Financial truth hierarchy

**Financial truth hierarchy** is easiest to understand as part of the wider financial model story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Household facts

**Household facts** is easiest to understand as part of the wider financial model story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Transfers are not income

**Transfers are not income** is easiest to understand as part of the wider financial model story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **transfers are not income** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

```mermaid
flowchart LR
    OBS["Observed"] --> CAN["Canonical"]
    CAN --> REC["Reconstructed"]
    REC --> RECON["Reconciled"]
    RECON --> PRES["Presented"]
```

## Investment facts

**Investment facts** is easiest to understand as part of the wider financial model story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Book versus market state

**Book versus market state** is easiest to understand as part of the wider financial model story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Realized versus unrealized

**Realized versus unrealized** is easiest to understand as part of the wider financial model story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **realized versus unrealized** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Tax-aware state

**Tax-aware state** is easiest to understand as part of the wider financial model story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Grain

**Grain** is easiest to understand as part of the wider financial model story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## From facts to decisions

**From facts to decisions** is easiest to understand as part of the wider financial model story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **from facts to decisions** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Grain is part of financial meaning

Consider these values:

```text
₹50,000 income
12% XIRR
₹2,000 tax estimate
₹1.2M market value
```

None is fully meaningful without grain and context.

Is the income monthly, annual, or transaction-level? Is XIRR per ISIN or portfolio? Is the tax estimate one event or a year? Is market value one lot, one instrument, or total wealth?

The financial model treats grain as part of the contract rather than a reporting afterthought.

## Transfers are the classic semantic trap

Moving money from one owned account to another changes account balances but does not create household income or expense.

```mermaid
flowchart LR
    A["Bank A -₹10k"] --> T["Transfer"]
    T --> B["Bank B +₹10k"]
    T -. no household P&L .-> ZERO["Net income/expense = 0"]
```

Keeping transfers explicit prevents internal movement from manufacturing performance.

## Book, market, and after-tax wealth answer different questions

- **Book state** explains accounting accumulation.
- **Market state** answers what assets are economically worth now.
- **After-tax state** asks what remains after modeled tax exposure.

Collapsing them into one “net worth” number removes useful information.

## Realized and unrealized are also different states

A market gain on an unsold holding is not the same event as a gain crystallized through a disposal. Quant owns that distinction because FIFO determines which acquisition basis was actually consumed.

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

- [Financial Model](../docs/finance/financial-model.md)
- [Data Model](../docs/architecture/data-model.md)

## Continue the journey

← **Previous:** [05 · Evidence, Identity & Reconciliation](05-Evidence-Identity-and-Reconciliation)
**Next:** [07 · Investment Engine](07-Investment-Engine) →
