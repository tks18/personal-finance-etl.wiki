# 03 · Follow the Data

Let's follow one source artifact through the system.

This is where the architecture stops being boxes and becomes a lifecycle.

```text
file
→ evidence
→ synchronized source state
→ canonical finance
→ analytical state
→ decision contract
```

---

## Our example

Imagine today's mutual-fund broker snapshot arrives.

It joins a production environment that already contained **1,608 source artifacts as of 24 September 2026**.

The question is not:

> Can Python read this file?

The interesting questions are:

```text
Have I seen it before?
Did its content change?
Do I have the raw bytes?
Has it reached Bronze?
What historical state should it replace?
What canonical financial state does it affect?
Which analytical contracts must be rebuilt?
```

---

## Step 1 · Discover

The orchestrator discovers configured sources.

Production code includes patterns such as:

```python
discovered_files = categorize_statement_files(
    self.cfg.STATEMENTS_FOLDER,
    strict=True,
)
```

and explicit configured sources:

```python
discovered_files["opening_balances"] = [
    self.cfg.OPENING_BALANCE_CSV_PATH
]
```

Discovery answers:

> **What exists right now?**

It does not decide what needs processing.

---

## Step 2 · Compare with operational memory

The Control Plane already knows previously ingested artifact identity.

`FileSyncService` compares the discovered environment with the registry.

Conceptually:

```mermaid
flowchart LR
    DISC["Discovered Artifact"] --> KNOWN{"Known Path?"}
    KNOWN -->|"No"| NEW["NEW"]
    KNOWN -->|"Yes"| HASH{"Hash Policy?"}
    HASH -->|"No"| KEEP["UNCHANGED"]
    HASH -->|"Yes"| DIFF{"Hash Changed?"}
    DIFF -->|"No"| KEEP
    DIFF -->|"Yes"| CHG["CHANGED"]
```

The production pipeline then builds the actionable subset:

```python
actionable_all = {
    key: new_files.get(key, []) + changed_files.get(key, [])
    for key in discovered_files.keys()
}
```

This is the distinction:

> **Discover everything. Process what changed.**

---

## Step 3 · Persist raw evidence

If the snapshot is actionable, its bytes are stored in SQLite.

The artifact registry carries state such as:

```text
identity
relative path
category
physical type
hash
size
first ingestion
last ingestion
sync status
```

The payload table carries the raw bytes.

So:

```text
filesystem file
      ↓
durable evidence
```

happens before the artifact is considered synchronized analytically.

---

## Step 4 · Enter `PENDING_BRONZE`

The artifact now exists in the Control Plane but has not yet successfully reached Bronze.

Its state is:

```text
PENDING_BRONZE
```

That distinction is subtle but important.

```text
I have the evidence
```

does not mean:

```text
the analytical warehouse successfully incorporated it
```

---

## Step 5 · Extract from the actionable subset

Only new/changed sources need fresh extraction.

```text
1,608 discovered artifacts
        ↓
new + changed subset
        ↓
extraction
```

The size of the actionable subset can be dramatically smaller than the discovered population.

That is the performance reason for the Control Plane + persistent Bronze architecture.

---

## Step 6 · Synchronize Bronze

Now source semantics matter.

### Historical/event source

A changed file replaces only the Bronze rows it owns.

```text
changed file
      ↓
remove old partition
      ↓
insert replacement
      ↓
preserve unrelated history
```

### Current/reference source

The correct behaviour can be full replacement.

```text
old current state
      ↓
replace
      ↓
new current state
```

"Incremental" is not one universal SQL strategy.

It depends on what the source represents.

---

## Step 7 · Mark the artifact `SYNCED`

Only after successful Bronze persistence does the Control Plane transition:

```text
PENDING_BRONZE
      ↓
SYNCED
```

Now the system knows both:

```text
the evidence exists
and
its analytical source state is synchronized
```

---

## Step 8 · Read complete Bronze

This is the architectural pivot.

The system does **not** pass only today's changed file into the financial engines.

It reads complete Bronze state.

Production flow includes:

```python
full_dataset = bronze.get_full_dataset(
    extracted_data.mappings,
)
```

So:

```text
incremental source synchronization
        ↓
complete analytical state
```

Downstream finance no longer needs to ask which files changed today.

---

## Step 9 · Build canonical finance

Complete Bronze enters the Polars transformation DAG.

```mermaid
flowchart LR
    BR["Source-Shaped Bronze"] --> MAP["Mapping / Normalization"]
    MAP --> CAN["Canonical Finance"]
```

Source vocabulary becomes concepts such as:

```text
purchase
sale
market observation
income
expense
transfer
opening balance
```

The broker's worksheet shape disappears from the downstream interface.

---

## Step 10 · Enter the financial engines

If our artifact affects mutual-fund state, canonical investment contracts flow into the shared investment engine.

```text
canonical purchases
canonical sales
canonical market state
investment master
benchmark state
        ↓
per-ISIN processing
```

The engine reconstructs:

```text
FIFO lots
broker reconciliation
tax state
benchmark state
returns
```

The household engine then consumes the relevant investment state alongside household activity.

---

## Step 11 · Rebuild analytical contracts

Silver and Gold are rebuilt from the complete run state.

```mermaid
flowchart LR
    BR["Complete Bronze"] --> CAN["Canonical State"]
    CAN --> ENG["Financial Engines"]
    ENG --> SIL["20 Silver Contracts"]
    ENG --> GOLD["17 Gold Marts"]
```

This is deliberately different from Raw/Bronze.

```text
Raw/Bronze
→ incremental synchronization

Silver/Gold
→ deterministic reconstruction
```

Different layers optimize different problems.

---

## Step 12 · Publish by contract

The analytical output is not saved because its variable name happens to look Gold-ish.

Publication is registry-driven.

```python
contracts = sorted(
    (c for c in DATA_CONTRACT_REGISTRY if c.layer == "gold"),
    key=lambda c: c.publication_order,
)
```

Each contract declares:

```text
physical table
domain
grain
producer
publication order
```

So persistence identity is explicit.

---

## Step 13 · Reach Power BI

Once Gold is committed, the artifact's financial consequences can appear in decision surfaces.

Our one broker snapshot may eventually affect:

```text
investment market value
allocation
tax state
after-tax wealth
portfolio performance
FIRE
```

That is the full lineage conceptually:

```mermaid
flowchart TB
    FILE["Broker Snapshot"] --> RAW["Raw Evidence"]
    RAW --> BR["Bronze"]
    BR --> CAN["Canonical Investment State"]
    CAN --> LOT["FIFO / Tax Lots"]
    LOT --> INV["Investment Analytics"]
    INV --> WEALTH["Household Wealth"]
    INV --> GOLD["Investment Gold"]
    WEALTH --> GOLD2["Wealth / Planning Gold"]
    GOLD --> BI["Power BI"]
    GOLD2 --> BI
```

One file can matter across multiple financial domains.

---

## Why this lifecycle scales better

The key is not that every stage is incremental.

It is that **the expensive growing history is not repeatedly reparsed**.

```text
growing source population
      ↓
change-aware ingestion
      ↓
persistent Bronze
      ↓
fast complete-state analytics
```

On my current environment, the hardened end-to-end run is approximately:

```text
~14–17 seconds
```

versus roughly:

```text
~23 seconds
```

before the hardening cycle.

Those are environment-specific observations, not universal package benchmarks.

---

## What lineage exists today?

The system has strong operational provenance through:

```text
artifact identity
payload
sync state
run history
configuration snapshots
execution logs
contract registry
```

But it is not yet a normalized graph of every:

```text
run
→ artifact
→ Bronze partition
→ Silver contract
→ Gold contract
```

edge.

That is an important boundary.

The architecture supports recovery and traceability without pretending to have row-level enterprise lineage.

---

## The lifecycle in one sentence

> **Persist what arrived, process what changed, reconstruct from complete state, and publish only explicit analytical contracts.**

---

## Go deeper

### Canonical docs

- [Data Lifecycle](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/data-lifecycle.md)
- [Warehouse Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/warehouse-architecture.md)
- [Adding a Data Source](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/adding-data-sources.md)

### Continue the tour

**← [[Architecture Tour|02-Architecture-Tour]] · Next → [[Inside the Control Plane|04-Inside-the-Control-Plane]]**
