# 09 · Warehouse & Power BI

DuckDB is the analytical serving plane. The warehouse is layered because source-shaped persistence, canonical financial truth, and decision-facing presentation have different responsibilities.

## The 66-contract surface

```mermaid
flowchart LR
    B["20 Bronze"] --> S["24 Silver"] --> G["22 Gold"] --> P["Power BI"]
    M["Meta"] --> P
```

The registry gives every analytical contract a layer, physical table, domain, grain, producer, and publication order.

## Bronze

Bronze persists source-shaped state and synchronization provenance. Its physical columns are driven by extracted frames rather than one universal fixed DDL, because different source adapters genuinely produce different shapes.

The registry still governs source category, destination and replacement semantics.

## Silver

Silver is the canonical analytical layer: household dimensions/facts, currency and FX, investment master and transaction facts, market/benchmark state, FIFO lot analytics, realized events, reconciliation events, and canonical tax events.

Silver is where downstream consumers should find stable financial semantics rather than source-specific vocabulary.

## Gold

Gold is multi-grain and decision-oriented. It contains tax summaries, core monthly facts, wealth/cashflow breakdowns, FIRE analytics, budget variance, cashflow efficiency/activity, portfolio summary, and investment aggregations across ISIN/subtype/class/instrument/sector/industry/portfolio/geography/country/currency.

Gold is curated, not a dumping ground for every intermediate calculation.

## Publication is contract-governed

Before analytical publication completes, the pipeline checks that produced outputs and registered contracts agree in both directions. An unregistered dataframe is rejected; a registered output that was not produced is also rejected.

That simple invariant makes the registry a real publication contract rather than decorative metadata.

## Why Power BI sits at the end

Power BI consumes a warehouse where grain, semantics and financial ownership have already been decided. BI should not have to reconstruct FIFO, infer tax evidence, or decide whether a transfer counts as income.

That separation keeps dashboard logic focused on decisions and presentation rather than becoming a second financial engine hidden in DAX.

## Why three analytical layers are useful

Bronze protects source-shaped history from downstream interpretation. Silver gives financial engines and technical users canonical semantics. Gold gives BI consumers decision-oriented grains.

If every consumer read Bronze directly, source quirks would leak everywhere. If every consumer read Gold only, deep analytical state and provenance would disappear behind presentation.

## Grain prevents BI ambiguity

A portfolio summary, Date × ISIN fact and Month × Asset breakdown should not be casually joined as if every row represented the same object.

The registry/reference docs make grain explicit so Power BI modeling can respect the analytical contract instead of inferring it from column names.

## Meta makes the warehouse self-describing

DuckDB Meta exposes current settings/rules projections, row counts, file registry projection, contract registry and latest simulation context. That makes the analytical database easier to inspect without turning Meta into historical authority.

## Why full publication is acceptable here

Silver/Gold rebuilds trade compute for conceptual simplicity. At the current personal-finance scale, recomputing derived truth is cheap enough that correctness and reproducibility win over a highly incremental serving model.

## BI should consume semantics, not invent them

Power BI is excellent at slicing, visualizing and composing measures. It should not be responsible for reconstructing acquisition lots, resolving artifact identity, or deciding which ledger categories are tax evidence.

That work belongs upstream where it can be tested and reused consistently.

## Go deeper

- [Warehouse Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/warehouse-architecture.md)
- [Reference Catalog](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/README.md)
- [Gold Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/gold-data-contracts.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [08 · FIRE & Planning](10-FIRE-and-Planning) · **Next:** [10 · Reliability & Recovery](12-Reliability-and-Recovery) →
