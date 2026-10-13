# 03 · Follow the Data

Architecture diagrams become much easier to trust once one piece of evidence is followed from disk to decision. This chapter traces that journey and focuses on the moments where the **meaning** of the data changes.

## Stage 1: discovery asks what exists, not what it means financially

The run begins by establishing operational context before financial transformations start. Source discovery enumerates configured evidence and compares it with the Control Plane's historical artifact registry.

```mermaid
flowchart LR
    FS["Configured source locations"] --> D["Discovery"]
    D --> CMP["Compare with artifact history"]
    CMP --> NEW["new"]
    CMP --> CHG["changed"]
    CMP --> SAME["unchanged"]
    CMP --> MOVE["renamed / moved"]
    CMP --> MISS["missing / removed"]
```

A path is therefore an observation about location. It is not automatically the identity of the evidence.

## Stage 2: actionable artifacts are extracted

Only evidence requiring work should be extracted. Unchanged artifacts can remain represented by already-synchronized Bronze state.

Extraction still preserves source semantics. A broker quantity column remains broker evidence at this point; it has not yet become a canonical holding or FIFO lot.

Dynamic sources such as FX, benchmark, and US-market history add another wrinkle: extraction may synthesize virtual artifacts from provider responses so external evidence can enter the same operational lineage model as files.

## Stage 3: Bronze is the persistent synchronization boundary

```mermaid
sequenceDiagram
    participant C as Control Plane
    participant E as Extractor
    participant B as Bronze
    C->>E: actionable artifacts
    E->>B: source-shaped frames + provenance
    B->>B: replace / upsert according to contract
    B-->>C: synchronized artifact state
```

Bronze exists to answer a practical question: **what complete source-shaped state is currently synchronized?**

This is why Bronze is persistent while later layers are rebuilt. Re-reading thousands of unchanged artifacts every run would waste time; incrementally mutating every derived financial table would create far more correctness machinery.

## Stage 4: canonical transformation changes vocabulary

Bronze columns reflect vendors and source systems. Canonical transformations turn those shapes into financial concepts shared by the rest of the application.

For example:

```text
broker-specific purchase row
        ↓
canonical purchase fact
        ↓
deterministic Purchase_ID
        ↓
Quant acquisition lot
```

The important transformation is semantic, not cosmetic. A canonical purchase must have a defined grain, normalized dates/numerics, instrument identity, currency context, and enough provenance for downstream reconstruction.

## Stage 5: specialized pipelines enrich evidence

Some domains require evidence that does not arrive as a ready-made canonical table.

US investments are the clearest example. Where reliable historical daily broker holdings are unavailable, the system reconstructs historical market state from transaction chronology plus market observations.

```mermaid
flowchart TD
    TX["US buys / sells"] --> SPINE["Daily holdings spine"]
    PX["Historical prices"] --> ASOF["Backward-only as-of join"]
    FX["Historical FX"] --> ASOF
    SPINE --> ASOF
    ASOF --> HIST["Reconstructed historical market state"]
```

Backward-only joins are a causality rule: yesterday's valuation cannot use tomorrow's price simply because it is nearby in the table.

## Stage 6: Quant turns canonical transactions into state

Canonical purchase/sale facts are evidence. Active FIFO lots and realized events are reconstructed state.

That distinction is essential:

```mermaid
flowchart LR
    P["Purchase facts"] --> LOT["Active lots"]
    S["Sale facts"] --> FIFO["FIFO consumption"]
    LOT --> FIFO
    FIFO --> R["Realized events"]
    OBS["Broker holdings"] --> REC["Reconciliation"]
    LOT --> REC
    REC --> LOT2["Adjusted future lot state"]
```

The investment engine does not overwrite history when broker observations disagree. It records reconciliation and changes future state explicitly.

## Stage 7: Tax consumes financial evidence, not raw broker semantics

Tax receives household ledger evidence and Quant realized investment events. Investment-related ledger categories are excluded where Quant already owns realization, preventing the same economic gain from entering twice.

The result is a canonical TaxEvent universe with evidence-quality semantics and indicative estimates.

## Stage 8: Wealth combines domains late

Household book state and investment market state are allowed to remain separate until wealth needs both.

That keeps the household ledger from becoming an investment valuation engine and keeps Quant from owning ordinary household accounting.

```mermaid
flowchart LR
    HH["Household ledger / assets / liabilities"] --> NW["Net worth"]
    INV["Investment market + after-tax state"] --> NW
    NW --> FIRE["Planning / FIRE"]
```

## Stage 9: Gold serves decisions

Gold tables are curated outputs with explicit grains. They are not a dumping ground for every intermediate dataframe.

Power BI consumes these marts because the expensive semantic decisions have already happened upstream. The dashboard can focus on presentation rather than rediscovering financial accounting through DAX.

## Stage 10: provenance survives the journey

The final number should still be traceable toward:

```text
Gold output
→ canonical / engine state
→ source-shaped Bronze
→ artifact / virtual artifact
→ run and operational history
```

Not every link is one physical foreign key, but the architecture deliberately preserves the identities and run context needed to explain the chain.

## What changes and what does not

| Stage | What changes | What remains important |
| --- | --- | --- |
| Discovery | operational status | artifact continuity |
| Extraction | representation | source provenance |
| Bronze | synchronized source state | source meaning |
| Silver | vocabulary + grain | evidence lineage |
| Quant | reconstructed state | transaction identity |
| Tax / Wealth | domain interpretation | upstream authority |
| Gold | presentation grain | canonical semantics |

That is the data lifecycle in one sentence: **representation changes repeatedly; authority must not become ambiguous while it changes.**

## Go deeper

- [Data Lifecycle](../docs/architecture/data-lifecycle.md)
- [Bronze Contracts](../docs/reference/bronze-data-contracts.md)
- [Investment Market Reconstruction](../docs/finance/investment-market-reconstruction.md)

## Continue

← **Previous:** [02 · Architecture Tour](02-Architecture-Tour)  
**Next:** [04 · Operational Truth](04-Operational-Truth) →
