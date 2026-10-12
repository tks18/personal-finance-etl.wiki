# 12 · Reliability & Recovery

Reliability is not one `try/except` around the pipeline. It spans transactions, savepoints, stale-run recovery, Bronze healing, failure persistence, process isolation, file locking, snapshot creation, restore validation, and coordinated recovery across SQLite and DuckDB.

The design is pragmatic rather than magical: the two databases are coordinated, not distributed-ACID. Where a failure window exists, the architecture documents it and provides convergence behavior.

## The chapter in one picture

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant D as DuckDB
    participant S as SQLite
    P->>D: BEGIN
    P->>S: BEGIN
    P->>D: analytical work
    P->>S: provenance work
    P->>D: COMMIT
    P->>S: COMMIT
    Note over D,S: coordinated, not distributed ACID
```

## Failure is part of the model

**Failure is part of the model** is easiest to understand as part of the wider reliability & recovery story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Reliability therefore focuses on **convergence and explainability** as much as rollback. SQLite and DuckDB can each provide local transactions, but there is no distributed coordinator spanning them. The architecture documents that boundary and uses idempotency, healing, and recovery procedures instead of pretending the failure window disappeared.

## Transactions and savepoints

**Transactions and savepoints** is easiest to understand as part of the wider reliability & recovery story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Reliability therefore focuses on **convergence and explainability** as much as rollback. SQLite and DuckDB can each provide local transactions, but there is no distributed coordinator spanning them. The architecture documents that boundary and uses idempotency, healing, and recovery procedures instead of pretending the failure window disappeared.

## The cross-database commit window

**The cross-database commit window** is easiest to understand as part of the wider reliability & recovery story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Reliability therefore focuses on **convergence and explainability** as much as rollback. SQLite and DuckDB can each provide local transactions, but there is no distributed coordinator spanning them. The architecture documents that boundary and uses idempotency, healing, and recovery procedures instead of pretending the failure window disappeared.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **the cross-database commit window** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

```mermaid
flowchart LR
    BAD["Control Plane says SYNCED"] --> CHECK["Validate DuckDB"]
    CHECK -->|"healthy"| KEEP["Keep state"]
    CHECK -->|"missing / inconsistent"| PEND["Pending Bronze"]
    PEND --> REPLAY["Normal replay"]
```

## Stale-run recovery

**Stale-run recovery** is easiest to understand as part of the wider reliability & recovery story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Reliability therefore focuses on **convergence and explainability** as much as rollback. SQLite and DuckDB can each provide local transactions, but there is no distributed coordinator spanning them. The architecture documents that boundary and uses idempotency, healing, and recovery procedures instead of pretending the failure window disappeared.

## Bronze healing

**Bronze healing** is easiest to understand as part of the wider reliability & recovery story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Reliability therefore focuses on **convergence and explainability** as much as rollback. SQLite and DuckDB can each provide local transactions, but there is no distributed coordinator spanning them. The architecture documents that boundary and uses idempotency, healing, and recovery procedures instead of pretending the failure window disappeared.

## Worker failures

**Worker failures** is easiest to understand as part of the wider reliability & recovery story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Reliability therefore focuses on **convergence and explainability** as much as rollback. SQLite and DuckDB can each provide local transactions, but there is no distributed coordinator spanning them. The architecture documents that boundary and uses idempotency, healing, and recovery procedures instead of pretending the failure window disappeared.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **worker failures** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Observability

**Observability** is easiest to understand as part of the wider reliability & recovery story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Reliability therefore focuses on **convergence and explainability** as much as rollback. SQLite and DuckDB can each provide local transactions, but there is no distributed coordinator spanning them. The architecture documents that boundary and uses idempotency, healing, and recovery procedures instead of pretending the failure window disappeared.

```mermaid
flowchart TD
    SNAP["Snapshot request"] --> LOCK["Acquire lock"]
    LOCK --> CK["Checkpoint + SQLite backup"]
    CK --> ZIP["Validated archive"]
    ZIP --> REST["Restore staging"]
    REST --> SWAP["All-new or all-old replacement"]
```

## Snapshots

**Snapshots** is easiest to understand as part of the wider reliability & recovery story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Reliability therefore focuses on **convergence and explainability** as much as rollback. SQLite and DuckDB can each provide local transactions, but there is no distributed coordinator spanning them. The architecture documents that boundary and uses idempotency, healing, and recovery procedures instead of pretending the failure window disappeared.

## Restore validation

**Restore validation** is easiest to understand as part of the wider reliability & recovery story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Reliability therefore focuses on **convergence and explainability** as much as rollback. SQLite and DuckDB can each provide local transactions, but there is no distributed coordinator spanning them. The architecture documents that boundary and uses idempotency, healing, and recovery procedures instead of pretending the failure window disappeared.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **restore validation** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Rollback

**Rollback** is easiest to understand as part of the wider reliability & recovery story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Reliability therefore focuses on **convergence and explainability** as much as rollback. SQLite and DuckDB can each provide local transactions, but there is no distributed coordinator spanning them. The architecture documents that boundary and uses idempotency, healing, and recovery procedures instead of pretending the failure window disappeared.

## Guarantees and non-guarantees

**Guarantees and non-guarantees** is easiest to understand as part of the wider reliability & recovery story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Reliability therefore focuses on **convergence and explainability** as much as rollback. SQLite and DuckDB can each provide local transactions, but there is no distributed coordinator spanning them. The architecture documents that boundary and uses idempotency, healing, and recovery procedures instead of pretending the failure window disappeared.

## The cross-database failure window

The pipeline begins transactions in DuckDB and SQLite, but commits DuckDB first and SQLite second.

If SQLite commit fails after DuckDB has committed, there is a temporary divergence.

The architecture does not call that distributed atomicity. Instead, the next run can use idempotency and Bronze healing to converge state.

That is a more modest guarantee, and therefore a more useful one.

## Stale runs

A process can die while a run is `STARTED`, `RUNNING`, or `COMMITTING`. Stale-run recovery ensures that historical run state does not remain indefinitely ambiguous.

## Worker failures must reach the orchestrator

Per-instrument processing can run in parallel, but a failed worker cannot simply disappear while the portfolio publishes “success.” Failures propagate and are persisted with context.

## Snapshot is a coordinated recovery unit

SQLite and DuckDB are backed up together because restoring only one can create an incoherent application state.

The backup path includes:

- production locking,
- DuckDB checkpointing,
- SQLite backup API,
- archive validation,
- atomic archive publication.

## Restore distrusts the archive first

Before production files are replaced, restore checks archive structure and database validity. Unexpected files, traversal paths, corruption, and invalid databases are rejected.

> Recovery tooling handles some of the most sensitive files in the application, so “it's just a ZIP” is not a security model.

## All-new or all-old

During restore, the current pair is preserved until the new pair is installed. If installation fails, partial restored state is removed and the previous pair is restored.

This is application-level recovery engineering, not a claim of filesystem magic.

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

- [Reliability And Recovery](../docs/architecture/reliability-and-recovery.md)
- [Backup And Restore](../docs/architecture/backup-and-restore.md)

## Continue the journey

← **Previous:** [11 · Warehouse & Power BI](11-Warehouse-and-Power-BI)
**Next:** [13 · Engineering Decisions](13-Engineering-Decisions) →
