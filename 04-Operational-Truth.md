# 04 · Operational Truth

Why does a local personal-finance application need a Control Plane?

Because analytical state alone cannot answer:

```text
What evidence have I seen?
What changed?
What synchronized?
What failed?
Which configuration produced this run?
Can the analytical plane still prove the state I think exists?
```

The Control Plane is the application's answer to those questions.

---

## Operational truth and analytical truth are different

The central ownership rule is:

```text
SQLite
→ operational truth + raw evidence

DuckDB
→ analytical state
```

DuckDB is excellent at analytical work.

That does not mean it should also be the historical memory of every ingestion event, run failure and configuration snapshot.

Separating those jobs keeps each database focused.

---

## Artifact memory

Every known source artifact has operational identity.

Conceptually, the Control Plane remembers:

```text
identity
path
category
content fingerprint
synchronization state
timestamps
```

That lets the application distinguish a genuinely new source from something it has already processed.

---

## Raw evidence

The Control Plane can also retain the source payload itself.

That means:

```text
source disappears later
≠
evidence necessarily disappears
```

This is one of the strongest durability boundaries in the system.

---

## Synchronization state

Two states matter conceptually:

### `PENDING_BRONZE`

The evidence exists operationally but analytical synchronization is incomplete or needs replay.

### `SYNCED`

The artifact has completed Bronze synchronization.

Crucially, `SYNCED` is challengeable.

If the analytical plane later loses required state, self-healing can move the artifact back to `PENDING_BRONZE`.

Operational memory can therefore challenge analytical memory.

---

## Run memory

A pipeline execution is itself an entity.

The Control Plane tracks a lifecycle such as:

```text
STARTED
→ RUNNING
→ COMMITTING
→ SUCCESS
```

or:

```text
STARTED / RUNNING / COMMITTING
→ FAILED
```

Abandoned in-progress runs can also be recovered as failed when a later execution starts.

A crashed terminal should not erase the fact that a run happened.

---

## Configuration provenance

Operational settings and financial policy are captured by content identity.

So a run can answer:

> **Which configuration produced me?**

That matters because two identical source datasets can produce different analytical meaning when financial policy changes.

---

## Failure history and forensic history

The system keeps two useful kinds of failure evidence.

```text
structured failure
→ what failed?

execution log
→ what happened around it?
```

Per-ISIN worker context can flow into the same run-scoped forensic history, including stage/process/source-location context.

The details live in `/docs`; the important mental model is that failure becomes durable evidence too.

---

## Control Plane vs Meta

DuckDB Meta is deliberately lean.

It answers current analytical questions such as:

```text
Which files are represented now?
How many rows were published?
Which settings/rules are current?
Which data contracts exist?
```

The Control Plane answers historical operational questions.

```text
Control Plane
→ memory

Meta
→ current projection
```

---

## Why this matters at 1,600+ artifacts

Without operational memory, every run would need to rediscover too much from physical files and analytical tables.

With it, the system can reason about change.

That is what turns:

```text
folder of financial files
```

into:

```text
managed evidence lifecycle
```

---

## The deeper design lesson

The Control Plane is not interesting because it uses SQLite.

It is interesting because it gives the system **memory about its own work**.

Once the application can remember what it believes happened, it can also detect when reality disagrees.

That is the foundation for self-healing and recovery.

---

## Go deeper

### Canonical docs

- [System Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/system-architecture.md)
- [Meta & Control Plane Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/meta-data-contracts.md)
- [Reliability & Recovery](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/reliability-and-recovery.md)

### Continue the tour

[[05-Financial-Model|05 · Financial Model →]]

[[03-Follow-the-Data|← 03 · Follow the Data]]
