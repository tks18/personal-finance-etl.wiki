# 04 · Operational Truth

The Control Plane exists because “the warehouse has data” is not enough to answer operational questions such as: Which source changed? Which run processed it? Was it renamed? Did synchronization complete? Which configuration governed the run?

## The Control Plane is historical memory

The SQLite Control Plane contains eight core tables covering runs, failures, configuration snapshots, artifact registry, retained payload relationships, artifact-run events, and simulation runs.

```mermaid
erDiagram
    CP_RUNS ||--o{ CP_RUN_FAILURES : records
    CP_RUNS ||--o{ CP_ARTIFACT_RUN_EVENTS : emits
    CP_RUNS ||--o{ CP_SIMULATION_RUNS : contains
    CP_SETTINGS_SNAPSHOTS ||--o{ CP_RUNS : configures
    CP_RULES_SNAPSHOTS ||--o{ CP_RUNS : governs
    CP_FILE_REGISTRY ||--o| CP_FILE_PAYLOADS : retains
    CP_FILE_REGISTRY ||--o{ CP_ARTIFACT_RUN_EVENTS : histories
```

## Identity is not path

An artifact has identity, location, content, synchronization state, and history. Those are related but different concepts.

A rename should not automatically become “old financial evidence deleted, brand-new evidence created.” The lifecycle machinery can migrate identity when the rename is unambiguous, preserving continuity across the Control Plane, Bronze ownership, and Meta projection.

## Events explain change

Artifact-run events record what happened during a run: discovery, content change, reingestion, rename, removal, healing, synchronization, and virtual-artifact transitions.

The event record can preserve observed path/hash and previous/new status, so operational history does not collapse into the latest registry row.

## Run provenance

A run is more than a timestamp. It is connected to Settings and FinancialRules snapshots, lifecycle state, failures, execution context, and simulation records.

That means “which rules produced this result?” is answerable without assuming today’s configuration was also yesterday’s configuration.

## Control Plane versus DuckDB Meta

DuckDB Meta exposes current analytical context beside the warehouse. It is useful for BI and inspection, but it is not the historical authority.

> SQLite remembers the operational story. DuckDB Meta tells the analytical database what the current story looks like.

Giving those jobs to different stores keeps both models cleaner.

## Current state and historical state

The artifact registry answers questions about the latest known state of an artifact. Artifact-run events answer how that state changed over time.

That distinction mirrors a common data-modeling pattern:

```text
current projection  ≠  event history
```

Both are useful. Current state is efficient for deciding what to do next. Event history is necessary for explaining how the system got there.

## Rename versus change

A rename changes location. A content change changes evidence. Those should not automatically have the same consequence.

When identity migration is safe, a rename can preserve continuity. When content changes, the artifact becomes actionable for re-ingestion. When rename evidence is ambiguous, the system should prefer explicitness over clever guessing.

## Payload retention

The Control Plane separates artifact registry metadata from retained payload bytes. This is important because “I remember that this artifact existed” and “I retain its exact binary payload” are different guarantees.

The Wiki deliberately keeps that distinction visible so historical provenance is not accidentally oversold as universal immutable source archiving.

## Savepoints and scoped atomicity

Control Plane repository operations can use SQLite savepoints for nested/scoped atomic work. Savepoints improve local transactional behavior inside SQLite; they do not create atomicity across SQLite and DuckDB.

This is a good example of why reliability vocabulary matters. A mechanism can be valuable without being magical.

## Operational questions the Control Plane answers

- What run is this?
- What configuration/rules governed it?
- Which artifact changed?
- What path/hash was observed?
- Was it synchronized to Bronze?
- Was a rename detected?
- Did a failure occur, and where?
- Which simulation belonged to the run?

Those are operational questions. Keeping them out of the analytical model is what lets the warehouse remain focused on finance.

## Go deeper

- [Control Plane Artifact Lifecycle](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/control-plane-artifact-lifecycle.md)
- [Control Plane Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/control-plane-data-contracts.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [03 · Follow the Data](03-Follow-the-Data) · **Next:** [13 · Evidence, Identity & Reconciliation](05-Evidence-Identity-and-Reconciliation) →
