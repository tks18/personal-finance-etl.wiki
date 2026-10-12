# 05 · Evidence, Identity & Reconciliation

Financial systems constantly face competing forms of truth. A path can change while a file remains the same artifact. Transaction history can reconstruct one holding quantity while a broker reports another. A stochastic run can be reproducible without being a deterministic financial identity.

This chapter connects three ideas that are easy to document separately but easier to understand together: **identity preserves continuity, evidence establishes what was observed, and reconciliation records disagreement without rewriting history.**

## The chapter in one picture

```mermaid
flowchart LR
    OBS["Observed Evidence"] --> CMP["Compare"]
    REC["Reconstructed State"] --> CMP
    CMP -->|"agree"| KEEP["Keep state"]
    CMP -->|"disagree"| EVT["Reconciliation Event"]
    EVT --> FUT["Adjusted future state"]
```

## Identity is not a path

**Identity is not a path** is easiest to understand as part of the wider evidence, identity & reconciliation story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

## Canonical financial IDs

**Canonical financial IDs** is easiest to understand as part of the wider evidence, identity & reconciliation story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

## Observed versus reconstructed state

**Observed versus reconstructed state** is easiest to understand as part of the wider evidence, identity & reconciliation story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **observed versus reconstructed state** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

```mermaid
flowchart LR
    FIELDS["Canonical fields"] --> SER["Canonical serialization"]
    SER --> HASH["SHA-256"]
    HASH --> ID["Stable namespace ID"]
```

## Quantity reconciliation

**Quantity reconciliation** is easiest to understand as part of the wider evidence, identity & reconciliation story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

## Cost-basis reconciliation

**Cost-basis reconciliation** is easiest to understand as part of the wider evidence, identity & reconciliation story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

## Synthetic state and provenance

**Synthetic state and provenance** is easiest to understand as part of the wider evidence, identity & reconciliation story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **synthetic state and provenance** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Replay versus identity

**Replay versus identity** is easiest to understand as part of the wider evidence, identity & reconciliation story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

```mermaid
flowchart TD
    PATH["File path changes"] --> IDA["Artifact identity preserved"]
    IDA --> HIST["History continues"]
    HIST --> BR["Bronze ownership migrates"]
```

## Common misconceptions

**Common misconceptions** is easiest to understand as part of the wider evidence, identity & reconciliation story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

## Audit journey

**Audit journey** is easiest to understand as part of the wider evidence, identity & reconciliation story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

A useful mental model is to separate **evidence that happened** from **state reconstructed from that evidence**. A purchase transaction is evidence. An active acquisition lot is reconstructed state. A broker quantity is independent observed state. A reconciliation event records the relationship between them. Treating all four as the same thing would make the model simpler and the audit trail much worse.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **audit journey** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Three identities that should never be confused

The system deals with several kinds of identity:

1. **Artifact identity**: continuity of source evidence across discovery and path changes.
2. **Financial-event identity**: deterministic IDs for purchases, sales, lots, realized events, reconciliation events, and tax events.
3. **Simulation identity/provenance**: fingerprints and seeds describing a stochastic run.

They use related techniques, but they solve different problems.

## A sale across multiple lots

A single sale can consume several acquisition lots:

```text
Sale S1: 120 units
    ├── 50 from Lot A
    ├── 40 from Lot B
    └── 30 from Lot C
```

The economically useful result is not merely one aggregate gain. Each consumed lot can have a different acquisition date, basis, holding classification, FX context, and tax implication.

```mermaid
flowchart TD
    S["Sale S1"] --> A["REALIZED(S1, Lot A)"]
    S --> B["REALIZED(S1, Lot B)"]
    S --> C["REALIZED(S1, Lot C)"]
```

Deterministic identity makes those components stable enough to audit and consume downstream.

## Reconciliation is a statement about disagreement

Suppose transaction history reconstructs 90 shares but the broker reports 100.

The system has at least three possible bad choices:

- ignore the broker,
- overwrite history until it magically produces 100,
- invent an ordinary purchase that never happened.

Instead, reconciliation records that independent observed state disagrees with reconstruction and adjusts future reconstructed state explicitly.

That preserves both facts:

> **The history says 90. The broker says 100. The system knows those are not the same claim.**

## Quantity and cost basis are different disagreements

Matching quantity does not imply matching basis. A broker can report the same 100 shares with a different acquisition value.

Quantity reconciliation changes inventory. Cost-basis reconciliation changes the economic basis of that inventory. Combining them into one generic “adjustment” would destroy useful financial meaning.

## Synthetic state is not source evidence

A reconciliation-origin lot can participate in future FIFO state, but its provenance remains different from an observed purchase. That distinction is essential for audit and tax interpretation.

> Reconciliation does not rewrite inconvenient history. That would make the numbers prettier and the evidence worse, which is an impressive trade if the goal is to lose trust.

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

- [Deterministic Identity And Replay](../docs/architecture/deterministic-identity-and-replay.md)
- [Investment Reconciliation](../docs/finance/investment-reconciliation.md)

## Continue the journey

← **Previous:** [04 · Operational Truth](04-Operational-Truth)
**Next:** [06 · Financial Model](06-Financial-Model) →
