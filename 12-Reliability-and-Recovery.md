# Reliability & Recovery

Reliability is not “the pipeline usually finishes.”

For this project, reliability means:

> **When something fails, the system can explain what became durable, what did not, and what recovery action is justified.**

That is a much stricter standard.

## Failures happen at different boundaries

A run can fail while:

- discovering source artifacts;
- reading a provider;
- validating evidence;
- transforming finance;
- publishing DuckDB state;
- recording Control Plane history;
- creating a snapshot;
- restoring databases.

Those failures do not all have the same consequences.

## Run lifecycle is explicit

The application coordinates run start, execution, commits, failure, and teardown through a lifecycle component rather than scattering cleanup logic through domain code.

```mermaid
stateDiagram-v2
    [*] --> Started
    Started --> Running
    Running --> Committing
    Committing --> Succeeded
    Running --> Failed
    Committing --> RecoveryRequired
    Failed --> [*]
    Succeeded --> [*]
    RecoveryRequired --> [*]
```

The exact internal states are richer, but the principle is that **machine state should be structured**, not inferred from log wording.

## Cross-store atomicity has limits

SQLite and DuckDB have independent transaction engines.

The application coordinates them carefully, but it does not claim universal distributed ACID semantics.

That means a split commit can exist:

```mermaid
sequenceDiagram
    participant D as DuckDB
    participant S as SQLite Control Plane
    participant L as Lifecycle

    L->>D: commit analytical state
    D-->>L: committed
    L->>S: commit operational state
    S--xL: failure
    L->>L: mark recovery required
```

Calling that “success with a warning” would make the logs happier and the architecture less honest.

## Recovery is about convergence

The goal of recovery is not to erase the fact that failure happened.

It is to bring durable stores back to a known, consistent state while preserving the history of what occurred.

That may involve:

- rollback where still possible;
- replay from persistent evidence;
- restoring snapshots;
- repairing Bronze payload/state;
- marking uncertain states for operator action.

## Stale runs are operational evidence

If the process exits unexpectedly, a run can remain open/stale.

A future startup can detect that state and treat it as evidence requiring recovery/cleanup rather than silently pretending the previous run finished.

This is one of those small features that becomes very attractive the first time a machine crashes mid-run.

## Snapshots capture coordinated state

Backup/snapshot logic captures the relevant database state into a validated archive.

A safe snapshot process needs to think about:

- SQLite/WAL behavior;
- DuckDB checkpointing;
- archive completeness;
- staging;
- verification;
- restore installation order.

“It’s just a ZIP” is not a recovery architecture. 😄

## Restore is staged before replacement

A robust restore does not immediately overwrite live databases with whatever happens to be inside an archive.

Conceptually:

```mermaid
flowchart LR
    ZIP["Snapshot archive"] --> VALID["Validate archive"]
    VALID --> STAGE["Extract to staging"]
    STAGE --> CHECK["Check expected databases"]
    CHECK --> INSTALL["Install replacement state"]
    INSTALL --> VERIFY["Verify / reopen"]
```

Staging gives the system a chance to reject a bad backup before live state is destroyed.

## File locks and process boundaries matter

Local-first does not mean single-operation-at-a-time by magic.

The application uses locking/coordination to reduce conflicting operations around stateful resources.

The important lesson is that local software still has concurrency and lifecycle problems. They are simply wearing less cloud branding.

## Self-healing is constrained

Where evidence exists to repair missing derived state, the application can heal/rebuild.

Where evidence is insufficient, it should not invent it.

That distinction is the same philosophy used throughout finance:

```text
recover from known evidence
!=
fabricate plausible state
```

## Reliability is really an architecture property

The recovery story works because earlier architectural choices made it possible:

- persistent Bronze;
- deterministic identities;
- Control Plane history;
- explicit lifecycle state;
- separate authorities;
- snapshots;
- contract-driven publication.

Reliability is not one “recovery module.”

It is the consequence of the whole system being designed to admit that things can go wrong.

## Which design decisions made this possible?

Now that we have toured the system, the next chapter zooms out and asks why some choices were deliberately accepted over simpler alternatives.

[[Next: Engineering Decisions →|13-Engineering-Decisions]]

For detailed failure semantics, see the [Reliability & Recovery specification](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/reliability-and-recovery.md).
