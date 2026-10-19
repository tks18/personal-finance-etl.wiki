# Warehouse & Power BI

By the time data reaches the analytical warehouse, the system has already done the hard semantic work.

The warehouse exists to make that state **queryable, inspectable, and useful for analysis**.

It should not become a second financial brain with different rules.

## DuckDB is the analytical state store

DuckDB is a strong fit because the workload is local, columnar, analytical, and often consumed by Power BI or exploratory queries.

The warehouse is divided into four conceptual layers:

```mermaid
flowchart LR
    B["Bronze\nsource-shaped evidence"] --> S["Silver\ncanonical facts"]
    S --> G["Gold\nanalytical presentation"]
    G --> BI["Power BI / queries"]
    M["Meta\ncurrent analytical context"] -. describes .-> B
    M -. describes .-> S
    M -. describes .-> G
```

## Bronze: evidence memory

Bronze is persistent and source-shaped.

Its job is not to be beautiful.

It exists so canonical analytics can be rebuilt without returning to every external source for every run.

That gives the project a useful separation:

```text
external source availability
!=
ability to rebuild current analytics
```

## Silver: canonical financial contracts

Silver contains normalized financial facts and dimensions.

This is where vendor-specific structure has been removed and stable grains become available to domain/analytical logic.

Examples include canonical transactions, investment events, market data, and dimensions.

Silver is where a field should mean the same thing regardless of which original file produced it.

## Gold: decision-ready presentation

Gold is shaped for consumption.

It can summarize:

- investment performance;
- household wealth;
- Tax evidence;
- FIRE results;
- portfolio views;
- Power BI-friendly analytics.

The key rule is:

> **Gold presents financial meaning. It does not invent it.**

A ratio, XIRR, or point-in-time state that is non-additive upstream does not become additive because a BI tool has a `SUM()` button.

## Data contracts make the warehouse inspectable

The project maintains declarative schemas and a registry that connects named datasets with expected producers, grains, and publication behavior.

That means the warehouse can be understood as a contract surface rather than a pile of tables that happen to exist.

```mermaid
flowchart LR
    SCHEMA["Declarative schema"] --> REG["Contract registry"]
    PROD["Producer"] --> REG
    REG --> PUB["Publication"]
    PUB --> VALID["Validation / completeness"]
```

## Current contract surface

The canonical catalog currently contains:

- 20 Bronze contracts;
- 24 Silver tables/contracts;
- 22 Gold tables/contracts;
- 6 Meta tables.

The exact physical schemas belong in the Reference docs, not this teaching page.

What matters here is the shape of responsibility.

## Meta is current context, not historical operations

DuckDB Meta is intentionally compact.

It supports current analytical context.

Historical operational provenance belongs in the SQLite Control Plane.

That split keeps analytical querying simple without sacrificing audit history.

## Why Power BI belongs downstream

Power BI is excellent at:

- slicing;
- visualizing;
- comparing;
- exploring;
- presenting.

It should not be responsible for reconstructing FIFO lots, deciding Tax evidence, or resolving missing FX.

```mermaid
flowchart LR
    ENG["Finance engine"] --> GOLD["Gold contracts"]
    GOLD --> BI["Power BI semantic/report layer"]
```

That lets BI remain a consumer of financial truth instead of the place where truth is invented through increasingly heroic DAX.

## Additivity matters

Measures can be:

### Additive

Safe to sum across the intended dimensions.

### Semi-additive

Safe across some dimensions but not time.

### Non-additive

Ratios, XIRR, CAGR, many point-in-time metrics.

The warehouse/documentation should preserve these semantics so downstream analysis does not accidentally create mathematically elegant nonsense.

## Rebuildability is part of the design

Because Bronze persists evidence and identities are deterministic, Silver and Gold can be rebuilt from known inputs and rules.

This does not mean every future schema change is magically backward-compatible.

It means the architecture has a **reconstruction path** rather than making current analytical tables the only surviving truth.

## The warehouse is useful because the rest of the system is strict

The reason Power BI can feel simple is that complexity has already been handled upstream:

```text
identity
reconciliation
financial grain
currency
validity
Tax evidence
simulation provenance
```

Good analytical UX is often the reward for doing the ugly semantic work earlier.

## But what happens when that work fails halfway through?

The warehouse and Control Plane are separate stores with separate transactions.

Files can disappear. Providers can fail. A commit can split. A restore can encounter a damaged archive.

So the next chapter is about the machinery that keeps failure **truthful and recoverable**.

[[Next: Reliability & Recovery →|12-Reliability-and-Recovery]]

For exact table schemas, see the [Reference catalog](https://github.com/tks18/personal-finance-etl/tree/master/docs/reference).
