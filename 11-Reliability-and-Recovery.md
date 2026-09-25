# 11 · Reliability & Recovery

Financial systems have two kinds of failure.

```text
obvious failure
→ the pipeline crashes

quiet failure
→ the pipeline succeeds with incomplete financial state
```

The second is more dangerous.

Personal Finance ETL therefore treats failure semantics as part of the financial architecture.

---

## The run lifecycle

```mermaid
stateDiagram-v2
    [*] --> STARTED
    STARTED --> RUNNING
    RUNNING --> COMMITTING
    COMMITTING --> SUCCESS
    RUNNING --> FAILED
    COMMITTING --> FAILED
    SUCCESS --> [*]
    FAILED --> [*]
```

The lifecycle lives in the SQLite Control Plane.

---

## A run exists before analytics begin

The orchestrator first creates operational identity:

```python
run_id = cp.runs.start_run(
    cfg_json=self.cfg.model_dump_json(),
    rules_json=self.rules.model_dump_json() if self.rules else None,
)
```

That records the execution before the main analytical work.

So:

```text
analytical failure
≠ run disappeared
```

---

## Two local transactions

The application then starts both persistence transactions:

```python
self.db_manager.conn.execute("BEGIN TRANSACTION")
cp.begin_transaction()

cp.runs.update_run_status(run_id, "RUNNING")
```

The orchestrator coordinates them.

That gives a coherent local commit protocol, but the guarantee has a boundary.

> **This is application-coordinated transaction management, not distributed two-phase commit.**

SQLite and DuckDB remain independent embedded databases.

---

## Success path

When analytical publication is ready:

```python
cp.runs.update_run_status(
    run_id,
    "COMMITTING",
)

self.db_manager.conn.execute("COMMIT")
cp.commit()

cp.runs.finish_run(
    run_id,
    "SUCCESS",
)
```

`COMMITTING` is explicit because persistence finalization is part of the lifecycle.

---

## Failure path

If any stage raises:

```python
self.db_manager.conn.execute("ROLLBACK")
cp.rollback()
```

The system then records structured failure context and closes the run as failed.

```mermaid
flowchart LR
    ERR["Exception"] --> RB1["Rollback DuckDB"]
    ERR --> RB2["Rollback SQLite Transaction"]
    RB1 --> LOG["Persist Failure Context"]
    RB2 --> LOG
    LOG --> FAIL["Run = FAILED"]
```

Rollback errors are themselves logged.

The system does not assume recovery code cannot fail.

---

## Failure history survives

A representative failure record can preserve:

```text
run_id
failed_isin
stage
error_type
error_message
traceback
created_at
```

This separates:

```text
Did the run fail?
```

from:

```text
What failed?
```

Those are different operational questions.

---

## Per-ISIN failure is fatal

The investment engine processes instruments independently.

But independence is not permission to silently drop failures.

```mermaid
flowchart LR
    W["ISIN Worker"] --> P["ISIN Pipeline"]
    P --> Q["Investment Quant Engine"]
    Q --> O["ETL Orchestrator"]
    O --> RB["Rollback"]
    O --> HIST["Failure History"]
```

The financial rule is:

> **An incomplete portfolio must not look like a successful portfolio.**

If one instrument disappears because its worker failed, portfolio totals can still look plausible.

That is precisely why the error must propagate.

---

## Raw evidence creates a recovery boundary

The Control Plane stores both artifact metadata and raw payload bytes.

So derived analytical state can be rebuilt from durable evidence.

```mermaid
flowchart LR
    RAW["SQLite<br/>Raw Evidence"] --> BR["Rebuild Bronze"]
    BR --> SIL["Rebuild Silver"]
    SIL --> GOLD["Rebuild Gold"]
```

This is stronger than relying on the original filesystem location forever.

---

## `PENDING_BRONZE` supports replay

Artifact state distinguishes:

```text
raw evidence exists
```

from:

```text
analytical source state synchronized
```

The normal path is:

```text
PENDING_BRONZE
      ↓
successful Bronze write
      ↓
SYNCED
```

If analytical state needs repair, the artifact can return to:

```text
PENDING_BRONZE
```

and re-enter the normal synchronization path.

---

## Self-healing direction

If SQLite knows an artifact should exist but DuckDB's current registry does not contain it, the analytical side can be repaired from operational authority.

```text
SQLite Control Plane
        ↓
requeue
        ↓
Bronze
        ↓
Silver / Gold
```

The direction matters.

```text
operational truth
→ repairs analytical state
```

not the reverse.

---

## Deterministic rebuild simplifies recovery

Silver and Gold use the normal production reconstruction path during recovery.

There is no separate "repair every mart individually" algorithm.

```text
Complete Bronze
      ↓
Canonical Transform
      ↓
Financial Engines
      ↓
Silver
      ↓
Gold
```

The ordinary path is also the rebuild path.

That is a useful reliability property.

---

## Financial data quality is reliability too

A pipeline can execute perfectly and still produce financially unusable state.

For example, the Investment Master requires critical identity/tax context.

The Silver loader performs checks such as:

```python
if table_name == "silver.d_Investment_Master":
    if "ISIN" in df.columns:
        missing_isin = df.filter(
            pl.col("ISIN").is_null()
        )

    if "TAX_TYPE" in df.columns:
        missing_tax = df.filter(
            pl.col("TAX_TYPE").is_null()
        )
```

Reliability therefore includes:

```text
process correctness
+
semantic financial usability
```

---

## Reconciliation is another reliability layer

The financial model itself contains controls.

```text
reconstructed investment quantity
vs
broker quantity
```

and:

```text
calculated closing cash
vs
actual closing cash
```

These can expose problems that infrastructure monitoring cannot.

A successful database commit does not prove the financial model reconciles.

---

## Configuration provenance helps diagnosis

Every run can reference content-addressed:

```text
Settings
FinancialRules
```

snapshots.

That means a changed result can be investigated against:

```text
code version
schema version
operational configuration
financial policy
source evidence
```

This is not perfect immutable replay, but it is strong diagnostic provenance.

---

## What recovery does not guarantee

### Distributed atomicity

There is a narrow theoretical failure window between independent database commits.

### Immutable historical replay

Reprocessing old evidence later can use newer:

```text
code
schema
tax methodology
external reference state
```

unless those are separately frozen.

### Complete lineage graph

The current Control Plane does not normalize every:

```text
run → artifact → stage → output
```

edge.

### Complete system snapshot

The current snapshot utility protects DuckDB.

A stronger future backup model should protect:

```text
DuckDB
+
SQLite Control Plane
```

as one system bundle.

---

## Reliability is not zero failure

The goal is not:

```text
nothing ever fails
```

The goal is:

```text
failure is visible
partial financial truth does not masquerade as success
evidence survives
recovery follows explicit ownership
```

That is a much more useful reliability model.

---

## Go deeper

### Canonical docs

- [Reliability & Recovery](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/reliability-and-recovery.md)
- [Data Lifecycle](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/data-lifecycle.md)
- [Meta & Control-Plane Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/meta-data-contracts.md)

### Continue the tour

**← [[Warehouse & Power BI|10-Warehouse-and-Power-BI]] · Next → [[Extending the Platform|12-Extending-the-Platform]]**
