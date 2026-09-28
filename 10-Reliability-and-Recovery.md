# 10 · Reliability & Recovery

Reliability in Personal Finance ETL does not mean:

> **Nothing ever fails.**

It means:

> **Failure becomes visible, partial success does not masquerade as complete financial truth, and recovery has a deterministic path.**

---

## A run has a lifecycle

The Control Plane creates run state before the analytical work begins.

Conceptually:

```text
STARTED
→ RUNNING
→ COMMITTING
→ SUCCESS
```

If something fails, the run becomes durable failure history instead of disappearing with the terminal session.

Abandoned in-progress runs can also be recognized and closed as failed later.

---

## Partial investment output is not success

Per-ISIN investment work can execute independently.

But the financial result is one portfolio.

So:

```text
19 successful instruments
+
1 failed instrument
≠
successful portfolio
```

The failed worker propagates its error and the analytical stage fails.

That protects completeness.

---

## Failure has two memories

```text
structured failure
→ what failed?

forensic execution log
→ what happened around it?
```

The run-scoped log can include stage, ISIN, process and source-location context.

This makes debugging possible even after the original process is gone.

---

## Recovery layer 1 · replay analytical drift

Suppose operational memory says an artifact synchronized successfully, but required Bronze state later disappears.

The system can challenge its own assumption:

```mermaid
flowchart LR
    S["SYNCED"] --> C{"Analytical state healthy?"}
    C -->|"Yes"| K["Keep state"]
    C -->|"No"| P["PENDING_BRONZE"]
    P --> N["Normal ingestion path"]
    N --> S
```

This is a powerful design property.

Recovery does not need a separate mini-ETL.

It reuses normal production semantics.

---

## Recovery layer 2 · deterministic rebuild

Silver and Gold are rebuilt from complete Bronze state.

That means downstream analytical state is intentionally disposable.

```text
durable evidence
+
persistent Bronze
        ↓
rebuild
        ↓
Silver / Gold
```

The architecture spends durability where replay would be expensive or impossible and uses reconstruction where determinism is cheaper.

---

## Recovery layer 3 · coordinated Snapshot / Restore

v6.5.3 treats SQLite and DuckDB as one logical recovery unit.

```text
SQLite Control Plane
+
DuckDB Warehouse
        ↓
one coordinated snapshot
```

Restore validates the archive before replacing production state.

The user-facing invariant is:

```text
success
→ complete restored pair

failure
→ complete previous pair
```

The detailed WAL/sidecar/backup mechanics live in the technical docs.

The important idea is that recovery should not leave operational truth from one generation beside analytical state from another.

---

## Financial reconciliation is also reliability

Not every failure throws an exception.

Some failures look like plausible numbers.

That is why financial identities matter:

```text
reconstructed investment state
↔ broker state

modelled cash
↔ observed cash
```

A technically successful pipeline can still reveal a financial discrepancy.

Reliability therefore includes both software correctness and financial reconciliation.

---

## Configuration provenance helps diagnosis

When a result changes, the question is not only:

> Did the source change?

It may also be:

> Did the financial policy change?

Content-addressed configuration snapshots make that distinction inspectable.

---

## What recovery does not promise

The architecture does not claim:

```text
distributed atomicity
immutable historical replay across arbitrary future code
zero operational failure
perfect source evidence
```

It provides a strong local recovery model appropriate to the application.

That is enough.

---

## The deeper idea

> **The best recovery path is often the normal path made deterministic and replayable.**

That principle explains `PENDING_BRONZE`, rebuilt analytical layers and much of the system's idempotency.

---

## Go deeper

### Canonical docs

- [Reliability & Recovery](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/reliability-and-recovery.md)
- [Meta & Control Plane Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/meta-data-contracts.md)
- [Data Lifecycle](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/data-lifecycle.md)

### Continue the tour

[[11-Engineering-Decisions|11 · Engineering Decisions →]]

[[09-Warehouse-and-Power-BI|← 09 · Warehouse & Power BI]]
