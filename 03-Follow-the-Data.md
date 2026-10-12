# 03 · Follow the Data

A source file does not jump directly into a dashboard. It passes through several changes in meaning: first it is evidence, then synchronized source-shaped state, then canonical financial fact, then reconstructed or aggregated analytical state, and finally a decision-facing mart.

Following one piece of data end to end is the fastest way to understand why Personal Finance ETL separates Bronze, Silver, Gold, Meta, and the SQLite Control Plane instead of treating the database as one large cupboard with increasingly ambitious table names.

## The chapter in one picture

```mermaid
flowchart LR
    DISK["Disk / DB / Broker Evidence"] --> DISC["Discover + Identify"]
    DISC --> CP["Control Plane"]
    CP --> EXT["Extract actionable evidence"]
    EXT --> BR["Persistent Bronze"]
    BR --> CAN["Canonical transforms"]
    CAN --> ENG["Financial engines"]
    ENG --> PUB["Silver / Gold"]
```

## Discovery is not processing

**Discovery is not processing** is easiest to understand as part of the wider follow the data story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Artifact synchronization

**Artifact synchronization** is easiest to understand as part of the wider follow the data story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Persistent Bronze

**Persistent Bronze** is easiest to understand as part of the wider follow the data story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **persistent bronze** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

```mermaid
flowchart TD
    INC["Incremental source synchronization"] --> COMPLETE["Complete Bronze state"]
    COMPLETE --> REBUILD["Full analytical reconstruction"]
    REBUILD --> COHERENT["Coherent derived truth"]
```

## Canonical reconstruction

**Canonical reconstruction** is easiest to understand as part of the wider follow the data story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Financial-engine handoffs

**Financial-engine handoffs** is easiest to understand as part of the wider follow the data story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Publication

**Publication** is easiest to understand as part of the wider follow the data story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **publication** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## A worked source-to-decision journey

**A worked source-to-decision journey** is easiest to understand as part of the wider follow the data story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Failure paths

**Failure paths** is easiest to understand as part of the wider follow the data story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## A worked journey: one changed broker file

Imagine yesterday's broker statement is corrected.

1. Discovery sees the file.
2. Identity/hash comparison determines that the content changed.
3. The Control Plane records the lifecycle transition.
4. The artifact becomes actionable for Bronze synchronization.
5. Bronze replaces the affected source contribution according to its synchronization semantics.
6. The complete Bronze state feeds canonical reconstruction.
7. Silver and Gold rebuild from coherent current Bronze state.
8. Meta refreshes current context.
9. The run finishes with provenance explaining what happened.

```mermaid
sequenceDiagram
    participant F as File
    participant C as Control Plane
    participant B as Bronze
    participant T as Transform/Engines
    participant W as Silver/Gold
    F->>C: changed content observed
    C->>B: actionable artifact
    B->>B: synchronize affected state
    B->>T: complete Bronze state
    T->>W: rebuild analytical publication
    W-->>C: run reaches commit lifecycle
```

The important architectural move is that **source synchronization is incremental while derived financial truth is rebuilt coherently**.

## Why this avoids two opposite failure modes

Reprocessing every historical source on every run would be wasteful. Incrementally patching every downstream analytical table would be complex and easy to get subtly wrong.

The chosen middle path is:

> Incrementalize the expensive evidence synchronization; rebuild the derived model from complete synchronized evidence.

For this workload, that keeps the operational memory incremental and the financial model deterministic.

## Data changes meaning as it moves

A broker column named `Qty` is source vocabulary. A canonical purchase quantity is financial vocabulary. An active FIFO lot quantity is reconstructed state. A Gold allocation weight is presentation.

Those are not four copies of the same data. They are four different semantic stages.

A useful debugging habit is therefore to ask **at which stage did the meaning become wrong?** Looking only at the final dashboard skips most of the useful evidence.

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

- [Data Lifecycle](../docs/architecture/data-lifecycle.md)
- [Readme](../docs/reference/README.md)

## Continue the journey

← **Previous:** [02 · Architecture Tour](02-Architecture-Tour)
**Next:** [04 · Operational Truth](04-Operational-Truth) →
