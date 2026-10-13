# 12 · Reliability & Recovery

Reliability in Personal Finance ETL is not one `try/except` around the orchestrator. It is a collection of deliberately scoped guarantees: local transactions, SQLite savepoints, run-state persistence, stale-run handling, Bronze healing, worker failure propagation, snapshots, restore validation, and deterministic reconstruction.

## First: the uncomfortable transaction truth

SQLite and DuckDB each provide transactions. There is no distributed transaction coordinator spanning both.

The orchestrator therefore has a commit sequence:

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant D as DuckDB
    participant S as SQLite
    P->>D: BEGIN
    P->>S: BEGIN
    P->>D: analytical work
    P->>S: operational provenance
    P->>D: COMMIT
    P->>S: COMMIT
    Note over D,S: failure can occur between commits
```

If SQLite commit fails after DuckDB commits, the stores can temporarily diverge. The architecture relies on idempotency, operational history, and healing/convergence rather than claiming impossible distributed atomicity.

That limitation should be stated plainly because reliability begins where marketing language stops.

## Savepoints make nested SQLite work safer

Within SQLite, nested Control Plane operations can use savepoints. A scoped failure can roll back its own changes while preserving the outer transaction.

That is genuine atomicity, but only inside the SQLite boundary.

## Stale runs preserve uncertainty instead of pretending success

A process can disappear while a run is STARTED, RUNNING, or COMMITTING. On the next startup, stale-run handling can close or classify abandoned lifecycle state rather than leaving it permanently ambiguous.

COMMITTING deserves special care because durable work may already have occurred.

## Bronze healing is convergence, not magic rollback

Operational state can say an artifact was synchronized while the analytical contribution is missing. Healing makes the artifact actionable again so the normal synchronization path can restore consistency.

```mermaid
flowchart LR
    CP["Artifact history"] --> CHECK{"Bronze consistent?"}
    CHECK -->|yes| OK["continue"]
    CHECK -->|no| H["heal / reset"]
    H --> REPLAY["normal replay"]
    REPLAY --> CONSISTENT["converged state"]
```

This is a powerful pattern because recovery reuses normal deterministic machinery rather than inventing a special reconstruction universe.

## Worker failures must reach the parent

Parallel investment or extraction work is useful only if failures remain visible. A worker exception cannot be allowed to vanish while the parent publishes a successful portfolio.

The reliability contract therefore includes propagation and contextual error persistence, not just thread/process cleanup.

## Snapshots treat the databases as one recovery unit

SQLite and DuckDB are backed up together because restoring only one can create incoherent application state.

```mermaid
flowchart TD
    REQ["Snapshot request"] --> LOCK["Acquire production lock"]
    LOCK --> CK["Checkpoint / SQLite backup"]
    CK --> ARC["Create archive"]
    ARC --> VAL["Validate archive"]
    VAL --> PUB["Atomically publish snapshot"]
```

The snapshot process cares about consistency, not merely whether two files can be zipped.

## Restore distrusts the archive before touching production

A restore candidate is staged and validated before production replacement. Archive traversal, unexpected structure, invalid databases, and other integrity problems are reasons to stop.

> Recovery tooling handles some of the most sensitive files in the application, so “it's just a ZIP” is not a security model.

## Replacement aims for all-new or all-old

The restore flow preserves the current pair until the new pair is ready. If installation fails, partial restored state is removed and the prior pair is restored where possible.

This is application-level recovery engineering. It should not be confused with filesystem or distributed-transaction guarantees the platform does not have.

## Observability is part of recovery

Execution logs, run errors, step durations, artifact events, and lifecycle status are useful not because dashboards enjoy telemetry, but because recovery decisions need context.

A reliable system should be able to answer not only “did it fail?” but “where, with what durable state, and what should the next run do?”

## Reliability is ultimately about convergence

The strongest recurring pattern is:

```text
preserve evidence
→ fail visibly
→ keep operational history
→ replay deterministic work
→ converge to coherent state
```

That philosophy is a better fit for two local databases than pretending every failure can be erased perfectly.

## Go deeper

- [Reliability and Recovery](../docs/architecture/reliability-and-recovery.md)
- [Backup and Restore](../docs/architecture/backup-and-restore.md)
- [Control Plane Artifact Lifecycle](../docs/architecture/control-plane-artifact-lifecycle.md)

## Continue

← **Previous:** [11 · Warehouse & Power BI](11-Warehouse-and-Power-BI)  
**Next:** [13 · Engineering Decisions](13-Engineering-Decisions) →
