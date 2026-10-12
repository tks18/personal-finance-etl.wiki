# 01 · Why This Exists

Personal Finance ETL started with a deceptively ordinary question: **where exactly do I stand financially?** The difficult part was never summing transactions. It was deciding which evidence to trust, preserving enough history to explain the answer later, and connecting household cash flow, investments, tax state, and long-horizon planning without allowing each subsystem to invent its own version of reality.

This chapter explains why the system grew from a local ETL workflow into a financial evidence and decision-support platform. It is the conceptual starting point for the Wiki: not a release history, not a feature checklist, but the chain of problems that forced the architecture to become more rigorous.

## The chapter in one picture

```mermaid
flowchart TD
    Q["Where do I stand financially?"] --> E["Can I trust the evidence?"]
    E --> R["Can I reconcile the state?"]
    R --> V["Can I value it economically?"]
    V --> D["Can it support decisions?"]
    D --> P["Can I explain the answer later?"]
```

## The question became a system

**The question became a system** is easiest to understand as part of the wider why this exists story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Why spreadsheets and dashboards were not enough

**Why spreadsheets and dashboards were not enough** is easiest to understand as part of the wider why this exists story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Evidence before analytics

**Evidence before analytics** is easiest to understand as part of the wider why this exists story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **evidence before analytics** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

```mermaid
flowchart LR
    FILES["Fragmented Evidence"] --> MODEL["Canonical Financial Model"]
    MODEL --> STATE["Reconstructed State"]
    STATE --> DEC["Decision Support"]
    DEC --> AUDIT["Provenance / Replay"]
```

## Why local-first matters

**Why local-first matters** is easiest to understand as part of the wider why this exists story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## What the platform now connects

**What the platform now connects** is easiest to understand as part of the wider why this exists story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## The mental model to carry forward

**The mental model to carry forward** is easiest to understand as part of the wider why this exists story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **the mental model to carry forward** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## From a finance question to an evidence problem

A personal-finance dashboard can answer *what is the balance today?* long before it can answer *why is that the balance, what evidence supports it, and can the same answer be reconstructed next month?* That difference drove most of the project's evolution.

Consider a simple investment balance. A displayed market value can depend on purchase history, sale history, current quantity, market price, currency translation, broker reconciliation, tax state, and the date at which each observation was valid. The arithmetic is easy. The provenance is the hard part.

```mermaid
flowchart LR
    TX["Transactions"] --> HOLD["Holdings"]
    PX["Market prices"] --> VAL["Valuation"]
    HOLD --> VAL
    FX["FX evidence"] --> VAL
    BROKER["Broker state"] --> RECON["Reconciliation"]
    HOLD --> RECON
    RECON --> VAL
    VAL --> DEC["Decision"]
```

This is why the system treats financial evidence as something to preserve rather than something to immediately flatten into a report.

## Why one spreadsheet eventually stops being enough

Spreadsheets are excellent tools, but a growing evidence history creates several questions that are awkward to answer through workbook convention alone:

| Question | Why it matters |
| --- | --- |
| Has this source already been processed? | Re-reading all history wastes time and obscures what changed. |
| Did a file move or did the evidence change? | Path and identity are different concepts. |
| Which transaction created this realized gain? | Tax and performance require lineage. |
| Why does broker quantity disagree with reconstructed quantity? | Disagreement should become evidence, not silent correction. |
| Which rules produced this result? | Configuration changes financial meaning. |
| Can the current warehouse be rebuilt? | Derived state should not become irreplaceable truth. |

The application grew by answering those questions one at a time.

## What “personal” changes, and what it does not

The workload is personal, but the engineering problems are not toy problems. Personal data increases the incentive to remain local and private. It does not remove the need for contracts, transactions, lineage, deterministic identities, reconciliation, recovery, or testing.

The useful constraint is that the system can optimize for one real financial environment rather than pretending to be a universal fintech platform. That keeps abstractions tied to observed variation.

> The project is sophisticated because the financial questions became sophisticated, not because a personal project needed an enterprise costume.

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

- [Project](../docs/about/project.md)
- [System Architecture](../docs/architecture/system-architecture.md)

## Continue the journey

**Next:** [02 · Architecture Tour](02-Architecture-Tour) →
