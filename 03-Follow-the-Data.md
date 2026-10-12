# 03 · Follow the Data

The best way to understand the system is to follow one piece of evidence from discovery to a decision-facing output. The interesting part is that the evidence changes *meaning* several times while preserving lineage.

## Stage 1: discover evidence

The pipeline scans configured sources and classifies discovered artifacts. The Control Plane resolves identity, observes paths and hashes, and determines whether an artifact is new, changed, renamed, removed, already synchronized, or needs healing.

```mermaid
flowchart LR
    DISK["Source filesystem"] --> DISC["Discovery"] --> CP["Control Plane identity"] --> ACT{"Actionable?"}
    ACT -->|no| KEEP["Reuse synchronized Bronze"]
    ACT -->|yes| EXT["Extract retained evidence"]
```

Discovery is therefore not the same as reprocessing. That distinction matters when the source population grows every day.

## Stage 2: synchronize Bronze

Bronze persists source-shaped state. Some source categories are full-replace; historical/event categories can be synchronized incrementally.

After synchronization, downstream transformation reads the **complete Bronze state**, not only the files changed in this run.

That gives the system a useful hybrid:

```text
incremental source work
        +
complete analytical reconstruction
```

## Stage 3: canonicalize

Source vocabulary disappears at the canonical boundary. Broker sheets, household SQLite tables, mappings, and market files become stable concepts such as Income, Expense, Transfer, Purchase, Sale, Market Observation, Benchmark Observation, Currency, and Investment Master.

This is where grain becomes critical. A Date × Currency FX observation and a Date × ISIN market observation may both contain a “value,” but they are not interchangeable facts.

## Stage 4: reconstruct what sources do not directly provide

Some financial state must be reconstructed.

US historical holdings are reconstructed from transactions plus historical prices and FX because equivalent daily broker holdings evidence is not available. FIFO lots are reconstructed from canonical purchases and sales because realized gain requires acquisition history. Reconciliation then compares reconstructed state with observed broker state where an independent anchor exists.

The system labels those responsibilities rather than pretending reconstruction is observation.

## Stage 5: publish decisions

```mermaid
flowchart LR
    C["Canonical facts"] --> Q["Quant"] --> T["Tax"]
    C --> W["Wealth"]
    Q --> W
    T --> W
    C --> S["Silver"]
    Q --> S
    T --> S
    Q --> G["Gold"]
    T --> G
    W --> G
    G --> BI["Power BI"]
```

Silver preserves canonical and deep analytical state. Gold reshapes selected outputs for decisions. Gold is not “more true” than Silver; it is more presentation-oriented.

## What lineage means here

A decision-facing number should be traceable backward through its transformations to canonical facts and ultimately to evidence/provenance. Not every layer stores every upstream byte, but the architecture keeps enough identity and ownership boundaries to explain where a value came from and which engine interpreted it.

That is the difference between a pipeline that produces numbers and a system that can defend them.

## A concrete investment example

Consider a new US equity purchase file arriving alongside a market-price update.

The file is first an **artifact**, not yet a financial purchase. The Control Plane identifies it, records lifecycle state and decides whether it needs Bronze synchronization.

Extraction turns the retained source into a source-shaped frame. Bronze persists it. Canonical transformation then creates purchase evidence with stable financial fields and deterministic identity.

Later, US market reconstruction may use that purchase to reconstruct historical holdings. Quant uses the canonical purchase to create a FIFO lot. A future sale may consume that lot and produce a realized event. Tax can consume the realized event. Wealth can consume the investment state. Gold can expose portfolio and planning views.

One source artifact can therefore participate in many downstream questions without those questions becoming source-adapter logic.

## Data changes meaning at boundaries

```mermaid
flowchart TD
    A["Artifact<br/>file identity"] --> B["Bronze row<br/>source meaning"]
    B --> C["Canonical fact<br/>financial meaning"]
    C --> D["Reconstructed event/state<br/>economic meaning"]
    D --> E["Gold row<br/>decision meaning"]
```

Each boundary should add interpretation while preserving enough lineage to explain the transition.

## Why full analytical rebuild is useful

Suppose one historical purchase changes. That purchase can affect:

- later FIFO inventory,
- realized gains on future sales,
- tax classification,
- historical holdings,
- portfolio XIRR,
- wealth,
- FIRE inputs.

Trying to patch only the directly changed downstream rows requires a sophisticated dependency-aware incremental engine. For the current workload, rebuilding derived analytics from complete Bronze state is easier to reason about and safer financially.

## When data is allowed to be missing

Not every missing value means zero. Missing price, invalid FX, undefined XIRR and unavailable tax classification have different meanings.

The system frequently prefers null/status/failure over invented numeric certainty. That philosophy appears repeatedly across Quant, Tax and planning.

## The point of the lineage

The goal is not to preserve a gigantic graph for its own sake. The goal is to answer practical questions:

- Why did this portfolio value change?
- Which source evidence contributed?
- Was this holding observed or reconstructed?
- Which lot produced this realized gain?
- Which rules classified the tax event?
- Which assumptions produced this FIRE result?

A useful lineage model answers those questions without making the user reverse-engineer the entire repository every month.

## Go deeper

- [Data Lifecycle](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/data-lifecycle.md)
- [Bronze Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/bronze-data-contracts.md)
- [Silver Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/silver-data-contracts.md)
- [Gold Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/gold-data-contracts.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [02 · Architecture Tour](02-Architecture-Tour) · **Next:** [04 · Operational Truth](04-Operational-Truth) →
