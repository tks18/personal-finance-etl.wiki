# Operational Truth

The warehouse answers:

> What analytical state exists now?

The Control Plane answers a different question:

> **What actually happened while producing it?**

Those are related questions, not interchangeable ones.

## Why DuckDB does not own operational history

DuckDB is optimized for analytical state.

Operational history needs different behavior:

- appendable run records;
- artifact identity over time;
- provider-request provenance;
- event history;
- synchronization summaries;
- simulation records;
- recovery context.

That authority lives in SQLite.

```mermaid
flowchart LR
    CP["SQLite Control Plane\nhistorical operations"]
    DDB["DuckDB\ncurrent analytical state"]

    CP -->|run context| DDB
    DDB -->|commit outcome| CP
```

Neither database is a backup copy of the other.

## The Control Plane remembers more than “run succeeded”

Its schema captures ten operational histories, including:

- runs;
- artifact registry/history;
- artifact-run events;
- execution logs/errors;
- external provider requests;
- run synchronization summaries;
- simulation runs.

The important point is not the table count.

It is that **operational behavior is queryable state**, not ephemeral log text.

## Artifacts have a lifecycle

An artifact can be:

- newly discovered;
- unchanged;
- changed;
- renamed;
- missing;
- repaired from retained payload;
- synchronized to Bronze;
- referenced by a run.

```mermaid
stateDiagram-v2
    [*] --> Discovered
    Discovered --> Known: first registration
    Known --> Unchanged: same evidence
    Known --> Changed: content differs
    Known --> Renamed: path changes, identity retained
    Known --> Missing: source absent
    Missing --> Known: returns / repaired
    Changed --> Known: accepted + synchronized
```

The lifecycle preserves continuity instead of treating every filename as a brand-new universe.

## Event vocabulary beats prose archaeology

Artifact-run events create an explicit vocabulary for what happened during a run.

That makes later questions answerable without scraping logs:

> Was this file skipped because it was unchanged?

> Was it renamed?

> Was the payload missing and repaired?

> Did synchronization happen?

Logs still matter for humans. Events matter for machines and audits.

## Provider requests are evidence too

Market/FX/provider integrations record request outcomes such as success, cached, empty response, partial failure, retry exhaustion, or invalid payload.

That distinction prevents a dangerous equivalence:

```text
“no data exists”
!=
“the provider failed to return data”
```

Financially, those can lead to very different decisions.

## SQLite savepoints give scoped atomicity

Within SQLite work, savepoints let related operations fail/roll back together without throwing away unrelated transaction state.

That improves artifact lifecycle consistency.

But it is important not to overclaim what this means.

A SQLite savepoint does **not** make SQLite + DuckDB one distributed ACID transaction.

## Cross-store commit state must remain truthful

The run lifecycle tracks which stores were started and committed.

Conceptually:

```mermaid
stateDiagram-v2
    [*] --> Started
    Started --> DuckDBCommitted
    Started --> SQLiteCommitted
    DuckDBCommitted --> FullyCommitted: SQLite commit succeeds
    SQLiteCommitted --> FullyCommitted: DuckDB commit succeeds
    DuckDBCommitted --> RecoveryRequired: SQLite commit fails
    SQLiteCommitted --> RecoveryRequired: DuckDB commit fails
    FullyCommitted --> [*]
```

The exact implementation has more nuance, but the key teaching point is simple:

> **A split commit is not “success with a warning.” It is a distinct operational state.**

## Why Meta is still useful

If Control Plane owns historical truth, why keep DuckDB Meta?

Because analytics benefits from a compact view of current context:

- current run identity;
- current publication context;
- current analytical metadata.

Historical audit and current query convenience are different use cases.

## Operational truth makes recovery possible

A recovery mechanism needs to know:

- what started;
- what committed;
- what state is durable;
- what evidence can be replayed;
- what previous recovery attempts happened.

Without structured operational history, recovery becomes educated guessing.

And that leads directly into a deeper question:

> If the system can replay and reconcile financial state, how does it know that two records across different runs refer to the **same economic event**?

That is an identity problem.

[[Next: Evidence, Identity & Reconciliation →|05-Evidence-Identity-and-Reconciliation]]

For the exact schema and event lifecycle, see the [Control Plane specification](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/control-plane-artifact-lifecycle.md).
