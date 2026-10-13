# 04 · Operational Truth

Analytical tables answer financial questions. They are not good at remembering the operational story of how those answers came to exist. Personal Finance ETL gives that job to the SQLite Control Plane.

## State is not history

Suppose two artifacts are currently synchronized:

```text
Artifact A: SYNCED
Artifact B: SYNCED
```

Those rows look identical if only current state is visible. Their histories may be completely different:

```mermaid
stateDiagram-v2
    state "Artifact A" as A {
      [*] --> DiscoveredA
      DiscoveredA --> SyncedA
    }
    state "Artifact B" as B {
      [*] --> DiscoveredB
      DiscoveredB --> SyncedB
      SyncedB --> ChangedB
      ChangedB --> ReingestedB
      ReingestedB --> SyncedAgainB
    }
```

Operational truth needs both current state and the events that produced it.

## The Control Plane owns the run lifecycle

A run exists before financial work begins. That gives every later log, artifact action, error, and synchronization decision a common execution identity.

```mermaid
stateDiagram-v2
    [*] --> STARTED
    STARTED --> RUNNING
    RUNNING --> COMMITTING
    COMMITTING --> SUCCESS
    STARTED --> FAILED
    RUNNING --> FAILED
    COMMITTING --> FAILED
```

`COMMITTING` matters because failure there is not equivalent to failure before durable work. The architecture therefore treats stale and failed runs as operational evidence, not just console noise.

## Artifact identity survives path changes

The Control Plane separates artifact identity from current path. This allows rename/move detection to preserve continuity when evidence remains the same.

```mermaid
flowchart LR
    P1["old/path/report.xlsx"] --> A["Artifact identity"]
    A --> H["Historical events"]
    P2["new/path/report.xlsx"] --> A
```

If path were identity, a rename would look like one deletion plus one unrelated new source. That would be technically easy and historically wrong.

## Payloads preserve what was observed

Operational provenance is stronger when the system can retain source payload relationships rather than only the latest analytical result. This is particularly important for evidence that later changes or disappears.

The Control Plane therefore acts as the durable memory around the warehouse rather than a thin “last run” table.

## Bronze synchronization closes the operational loop

An artifact can be known operationally but missing analytically. For example, Control Plane state may say it was synchronized while the corresponding Bronze contribution is absent because of an interrupted or manually damaged analytical store.

Healing detects that disagreement and makes the artifact actionable again.

```mermaid
flowchart TD
    CP["Control Plane: artifact says SYNCED"] --> CHECK{"Bronze contribution present?"}
    CHECK -->|yes| OK["No action"]
    CHECK -->|no| HEAL["Reset for replay / healing"]
    HEAL --> INGEST["Normal synchronization path"]
```

The important design choice is that healing returns the system to the ordinary ingestion path. It does not create a secret second mechanism for reconstructing Bronze.

## Virtual artifacts give external evidence the same operational grammar

FX, benchmarks, and market history may originate from APIs rather than files. The system can materialize them as virtual artifacts so they still participate in identity, synchronization, lineage, and run history.

That keeps “downloaded dynamically” from becoming “outside the provenance model.”

## SQLite savepoints provide scoped atomicity

Nested Control Plane operations use SQLite savepoints so a lower-level failure can roll back its own scoped work without destroying the outer transaction.

This is useful, but the guarantee is deliberately narrow:

```text
SQLite savepoint atomicity
        ≠
SQLite + DuckDB distributed ACID
```

That distinction becomes critical in the recovery chapter.

## Meta is a projection, not a rival authority

DuckDB Meta exposes current context useful to analytics and inspection. It can contain current settings, contract information, or latest-run context.

Historical operational authority remains in SQLite.

```mermaid
flowchart LR
    CP["SQLite history"] --> PROJ["Current projection"] --> M["DuckDB Meta"]
```

If the two disagree, the solution is not to choose whichever table is easier to query. Ownership determines which side is authoritative.

## Operational truth changes how debugging works

Without a Control Plane, debugging often starts at the final wrong number and works backward through logs that may no longer exist.

With durable operational history, the investigation can ask:

1. Which run produced the state?
2. Which artifacts were actionable?
3. Which artifact events occurred?
4. Which extraction or synchronization failed?
5. Did the system heal a prior inconsistency?
6. Did failure happen before or during commit?

That is a very different debugging posture. The system remembers enough of its own behavior to be interrogated later.

## Go deeper

- [Control Plane Artifact Lifecycle](../docs/architecture/control-plane-artifact-lifecycle.md)
- [Control Plane Data Contracts](../docs/reference/control-plane-data-contracts.md)
- [Reliability and Recovery](../docs/architecture/reliability-and-recovery.md)

## Continue

← **Previous:** [03 · Follow the Data](03-Follow-the-Data)  
**Next:** [05 · Evidence, Identity & Reconciliation](05-Evidence-Identity-and-Reconciliation) →
