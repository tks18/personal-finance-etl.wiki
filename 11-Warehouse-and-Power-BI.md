# 11 · Warehouse & Power BI

By the time data reaches Power BI, the difficult financial semantics should already be resolved. The warehouse is designed to make that possible: Bronze preserves synchronized evidence, Silver publishes canonical facts, Gold publishes decision-facing marts, and Meta exposes current analytical context.

## The warehouse has four different jobs

```mermaid
flowchart LR
    B["Bronze\nsource-shaped"] --> S["Silver\ncanonical"] --> G["Gold\ndecision-facing"] --> BI["Power BI"]
    CP["Control Plane"] -. "current projection" .-> M["Meta"]
```

Treating these as mere medallion labels misses the point. Each layer has a different ownership contract.

## Bronze preserves source shape and synchronization provenance

Bronze is where persistent analytical evidence lives after ingestion. Its schema can follow extracted frames more dynamically than fixed Silver/Gold DDL because its job is to preserve synchronized source-shaped state, not present a universal canonical model.

That flexibility is bounded by registry/source contracts and provenance columns.

## Silver is where shared financial vocabulary becomes physical

Silver tables have fixed DDL and explicit grains. This is the layer where canonical purchases, sales, ledgers, masters, reconstructed state, and other shared facts become stable analytical contracts.

A Silver table should be usable by multiple downstream consumers without each consumer reinterpreting source quirks.

## Gold is curated for decisions

Gold does not mean “everything aggregated.” It means **consumer-facing analytical state with a clear grain and purpose**.

```mermaid
mindmap
  root((Gold))
    Investment
      Performance
      Allocation
      Tax exposure
    Household
      Cash flow
      Wealth
      Liquidity
    Tax
      Year summary
      Breakdown
      Reconciliation
    FIRE
      Planning
      Monte Carlo
```

A metric that is easy to calculate but has no decision use does not automatically deserve a permanent Gold contract.

## The registry makes publication explicit

The Data Contract Registry knows analytical contracts, producers, grains, and publication order. Publication checks both directions:

```mermaid
flowchart TD
    PROD["Produced tables"] --> EQ{"Equal contract universe?"}
    REG["Registered tables"] --> EQ
    EQ -->|yes| PUB["Publish"]
    EQ -->|no| FAIL["Fail"]
```

That prevents two common forms of drift: code starts producing an undocumented shadow table, or the registry promises a table that the engine silently stopped producing.

## Additivity follows grain, not convenience

Some measures can be summed. Others must be recomputed.

- monthly income can aggregate across compatible periods;
- snapshot market values aggregate across instruments at the same date;
- XIRR must be recomputed from combined cash flows;
- drawdown must be recomputed from the combined value path;
- percentile distributions cannot be averaged into a new distribution.

This is why BI receives curated financial semantics rather than a bag of numbers and a motivational speech.

## Power BI is deliberately thin

Power BI remains excellent at:

- visual composition;
- slicing/filtering;
- lightweight presentation measures;
- interactive exploration.

It is intentionally not authoritative for:

- FIFO accounting;
- deterministic identities;
- broker reconciliation;
- tax-event construction;
- canonical financial classification.

> Power BI gets curated financial state. It does not need to discover FIFO accounting through DAX at 2 AM.

## Meta helps inspection without replacing history

Meta can expose current settings, contract information, and latest analytical context. Historical run/artifact truth stays in SQLite.

That makes the warehouse useful to analysts without duplicating the Control Plane's job.

## Go deeper

- [Warehouse Architecture](../docs/architecture/warehouse-architecture.md)
- [Silver Data Contracts](../docs/reference/silver-data-contracts.md)
- [Gold Data Contracts](../docs/reference/gold-data-contracts.md)

## Continue

← **Previous:** [10 · FIRE & Planning](10-FIRE-and-Planning)  
**Next:** [12 · Reliability & Recovery](12-Reliability-and-Recovery) →
