# 04 · Inside the Control Plane

The Control Plane is the operational memory of Personal Finance ETL.

It exists because an analytical database alone cannot answer every operational question the pipeline needs to ask.

```text
What evidence exists?
What changed?
What bytes were ingested?
What reached Bronze?
Which runs occurred?
What failed?
Which policy produced a run?
```

SQLite owns those answers.

---

## The facade

The public boundary is intentionally small:

```python
class ControlPlane:
    def __init__(self, base_path: str, db_name: str = "Raw_Documents.sqlite"):
        self.db = SQLiteManager(base_path, db_name)
        self.artifacts = ArtifactRepository(self.db)
        self.runs = RunRepository(self.db)
        self.file_sync = FileSyncService(self.artifacts)

    def begin_transaction(self) -> None:
        self.db.begin_transaction()

    def commit(self) -> None:
        self.db.commit()

    def rollback(self) -> None:
        self.db.rollback()
```

That gives the orchestrator one subsystem boundary while keeping responsibilities separated underneath it.

---

## Inside the subsystem

```mermaid
flowchart TB
    CP["ControlPlane"] --> DB["SQLiteManager"]
    CP --> ART["ArtifactRepository"]
    CP --> RUN["RunRepository"]
    CP --> SYNC["FileSyncService"]

    ART --> REG["Artifact Registry"]
    ART --> PAY["Raw Payloads"]
    RUN --> R["Runs"]
    RUN --> FAIL["Failures"]
    RUN --> CFG["Config / Rules Snapshots"]
    RUN --> LOG["Execution Logs"]
    SYNC --> ART
```

The facade coordinates.

The repositories own persistence responsibilities.

The synchronization service owns comparison logic.

---

## Artifact registry

A representative production table is:

```sql
CREATE TABLE IF NOT EXISTS cp_file_registry (
    file_id TEXT PRIMARY KEY,
    file_name TEXT NOT NULL,
    relative_path TEXT NOT NULL UNIQUE,
    file_category TEXT NOT NULL,
    file_type TEXT,
    file_hash TEXT NOT NULL,
    file_size_bytes BIGINT,
    sync_status TEXT DEFAULT 'PENDING_BRONZE',
    first_ingested TIMESTAMP NOT NULL,
    last_ingested TIMESTAMP NOT NULL
);
```

This table gives the pipeline a durable memory of source identity.

---

## Raw payloads

Metadata is not enough for recovery.

The bytes are persisted separately:

```sql
CREATE TABLE IF NOT EXISTS cp_file_payloads (
    file_id TEXT PRIMARY KEY,
    file_bytes BLOB,
    FOREIGN KEY(file_id)
        REFERENCES cp_file_registry(file_id)
        ON DELETE CASCADE
);
```

So the architecture stores:

```text
what the artifact was
+
what the artifact contained
```

not merely:

```text
where the file used to be
```

---

## Synchronization state

Two states are particularly important:

```text
PENDING_BRONZE
SYNCED
```

### `PENDING_BRONZE`

The raw evidence exists.

Bronze synchronization is not yet complete.

### `SYNCED`

The artifact has successfully reached Bronze.

That state machine creates a recovery seam.

```mermaid
stateDiagram-v2
    [*] --> PENDING_BRONZE
    PENDING_BRONZE --> SYNCED: Bronze write succeeds
    SYNCED --> PENDING_BRONZE: analytical state requires repair
```

---

## Change detection

`FileSyncService` compares discovered paths against the registry.

Conceptually:

```python
registry = self.artifact_repo.get_registry()

for category, filepaths in discovered_files.items():
    file_type = FILE_TYPE_MAP.get(category, "csv")
    should_check_hash = getattr(hash_policy, file_type, False)

    for filepath in filepaths:
        rel_path = filepath.replace("\\", "/")

        if rel_path not in registry:
            new_files[category].append(filepath)
```

Existing paths can also be rehashed according to configured policy.

That is how the pipeline separates:

```text
known
new
changed
```

without treating every discovered artifact as new work.

---

## Virtual artifacts

Not every source begins as a local file.

Provider/API data can still enter the same provenance model.

Canonical virtual identity is:

```text
virtual://<category>/<filename>
```

A virtual artifact can still receive:

```text
identity
hash
payload
sync state
```

This is important for benchmark history.

External acquisition should not become a provenance escape hatch.

---

## Run lifecycle

The Control Plane also owns execution history.

A run is created before the main analytical work:

```python
run_id = cp.runs.start_run(
    cfg_json=self.cfg.model_dump_json(),
    rules_json=self.rules.model_dump_json() if self.rules else None,
)
```

Then:

```text
STARTED
→ RUNNING
→ COMMITTING
→ SUCCESS
```

or:

```text
RUNNING / COMMITTING
→ FAILED
```

The run therefore exists even when analytical work does not survive.

---

## Configuration provenance

At run start, operational Settings and FinancialRules are serialized.

Their content is hashed:

```python
cfg_hash = hashlib.sha256(
    cfg_json.encode("utf-8")
).hexdigest()

settings_id = f"snap_set_{cfg_hash[:12]}"
```

Identical payloads map to identical snapshot identity.

```mermaid
flowchart LR
    CFG["Canonical Config Payload"] --> HASH["SHA-256"]
    HASH --> SNAP["Snapshot ID"]
    SNAP --> A["Run A"]
    SNAP --> B["Run B"]
```

This lets the system answer:

> **Which operational configuration and financial policy produced this run?**

---

## Why Settings and FinancialRules are separate

### Settings

```text
paths
databases
source policy
runtime configuration
```

### FinancialRules

```text
income semantics
expense semantics
cash pools
tax assumptions
allocation targets
FIRE assumptions
```

A folder moving should not imply that the financial methodology changed.

A withdrawal policy changing should.

The Control Plane preserves both identities.

---

## Structured failure history

A failed run is not just:

```text
status = FAILED
```

The failure table can preserve:

```text
run
failed ISIN
stage
exception type
message
traceback
timestamp
```

Representative DDL:

```sql
CREATE TABLE IF NOT EXISTS cp_run_failures (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    run_id TEXT NOT NULL,
    failed_isin TEXT,
    stage TEXT,
    error_type TEXT,
    error_message TEXT,
    traceback_log TEXT,
    created_at TIMESTAMP NOT NULL
);
```

That is especially useful for per-instrument analytical failures.

---

## Execution logs

Structured failure state answers:

```text
what failed?
where?
which instrument?
what exception?
```

The complete execution log answers:

```text
what happened around it?
```

Both are persisted.

Operational observability is therefore part of run history rather than something that disappears when the console closes.

---

## Control Plane vs DuckDB Meta

This is the distinction to remember:

| Question | Authority |
| --- | --- |
| What artifacts exist? | SQLite Control Plane |
| What raw bytes exist? | SQLite Control Plane |
| What is pending Bronze? | SQLite Control Plane |
| What runs occurred? | SQLite Control Plane |
| What failed? | SQLite Control Plane |
| Which rules produced run X? | SQLite Control Plane |
| What is the current warehouse registry projection? | DuckDB Meta |
| What are current table row counts? | DuckDB Meta |
| What current rules/settings should BI inspect? | DuckDB Meta |

DuckDB Meta is useful.

It is not a second Control Plane.

---

## Self-healing direction

If authoritative artifact state exists in SQLite but is missing from DuckDB's analytical registry, the artifact can be requeued:

```text
SYNCED
  ↓ analytical inconsistency detected
PENDING_BRONZE
  ↓
rebuild analytical state
```

Authority flows:

```text
SQLite
→ DuckDB repair
```

not:

```text
DuckDB
→ redefine SQLite history
```

---

## Why this matters with 1,608+ artifacts

That scale refers to the production snapshot **as of 24 September 2026**.

Without durable operational memory, every run would have to rediscover more than file paths.

It would need to infer:

```text
what was previously processed
what changed
what failed
what needs replay
```

from analytical state or ad-hoc logs.

The Control Plane makes those questions explicit.

That becomes more valuable as the source population keeps growing.

---

## What the Control Plane does not claim

It is **not yet** a normalized lineage graph connecting every:

```text
run
→ artifact
→ stage
→ Bronze partition
→ Silver output
→ Gold output
```

There are no complete row-level lineage semantics.

What exists today is strong operational provenance:

```text
artifacts
payloads
sync state
runs
failures
configuration snapshots
logs
```

That distinction is deliberate.

---

## The deeper design lesson

The Control Plane is not interesting because it uses SQLite.

It is interesting because the project eventually separated:

```text
operational truth
from
analytical truth
```

Once that boundary became explicit, the rest of the architecture became easier to reason about.

---

## Go deeper

### Canonical docs

- [System Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/system-architecture.md)
- [Data Lifecycle](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/data-lifecycle.md)
- [Meta & Control-Plane Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/meta-data-contracts.md)
- [Reliability & Recovery](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/reliability-and-recovery.md)

### Continue the tour

**← [[Follow the Data|03-Follow-the-Data]] · Next → [[Financial Model|05-Financial-Model]]**
