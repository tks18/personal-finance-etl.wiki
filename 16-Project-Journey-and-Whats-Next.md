# 16 · Project Journey & What's Next

The architecture makes more sense when its evolution is understood. Personal Finance ETL did not begin with a Control Plane, deterministic identity namespaces, reconciliation events, TaxEvent normalization, and Markov FIRE simulation. Those pieces appeared because simpler versions eventually stopped answering the next real question safely.

## The project grew by pressure, not by master plan

```mermaid
timeline
    title Personal Finance ETL · engineering evolution
    Personal automation : Consolidate household and investment evidence
    Repeatable ETL : Normalize recurring source workflows
    Warehouse : Separate source-shaped and analytical state
    Control Plane : Remember runs, artifacts, changes and failures
    Quant : Reconstruct FIFO lots, realized events and performance
    Reconciliation : Preserve disagreement with broker observations
    Tax : Normalize tax evidence downstream of Quant
    Wealth & FIRE : Connect current truth to long-horizon planning
    Maturity : Documentation, hardening, QA and simplification
```

The sequence matters because each layer answered a failure of the previous mental model.

## The early system optimized for getting the data together

At first, consolidation itself was valuable. Household data and investments could finally be analyzed together.

But once the pipeline became recurring, questions shifted from “can I load this?” to “has this changed?”, “did I already process it?”, and “can I reproduce the state?” That pressure created persistent Bronze and eventually the Control Plane.

## Financial reconstruction raised the bar again

Portfolio snapshots can show current value without explaining realized economics. Once performance, tax, and disposal history mattered, the project needed canonical purchases/sales, deterministic lots, FIFO, benchmark shadow state, and XIRR.

Then broker observations exposed another uncomfortable truth: deterministic reconstruction can still disagree with independent evidence. Reconciliation became explicit instead of being hidden in cleanup logic.

## Tax became smaller as the architecture became clearer

A broad tax engine is tempting. The mature design moved the other way: Quant owns investment realization; Tax consumes canonical evidence and focuses on normalization, evidence quality, indicative estimates, and decision views.

That is a recurring pattern in the project. Maturity often means **narrower ownership**, not more code.

## FIRE arrived only after current state became trustworthy enough

Stochastic planning is useful only when the starting state has survived household classification, investment reconstruction, reconciliation, valuation, and tax-aware wealth modeling.

This is why FIRE sits near the end of the dependency chain rather than being a flashy independent calculator bolted onto raw balances.

## Documentation became infrastructure

As the system grew, undocumented architecture became a maintenance risk. The documentation program therefore evolved into three deliberate surfaces:

```mermaid
flowchart LR
    R["Repository README\nshow"] --> W["Wiki\nteach"] --> D["/docs\nspecify"] --> C["Code\nprove"]
```

The important part is not the slogan. It is that each surface now has a different job and can link to the next depth instead of duplicating it badly.

## The roadmap is intentionally calmer now

The project no longer needs a feature treadmill to prove sophistication. The strongest next work is around:

- financial/domain hardening;
- production hardening;
- executable regression protection;
- maintainability;
- measured performance;
- selective simplification.

New features should have to justify their complexity against a system that already does a lot.

```mermaid
flowchart TD
    BASE["Stable financial platform"] --> HARD["Domain hardening"]
    BASE --> REL["Production hardening"]
    BASE --> QA["Executable assurance"]
    HARD --> MATURE["Higher trust"]
    REL --> MATURE
    QA --> MATURE
    MATURE --> FUT["Selective future evolution"]
```

## What is deliberately not the destination

Personal Finance ETL is not trying to become:

- a multi-tenant fintech SaaS;
- a brokerage execution platform;
- a universal statutory tax engine;
- an institutional risk system;
- a cloud data platform for its own sake.

Those are different products with different trust and operational boundaries.

Scope discipline is part of architecture. A project can become more mature by learning what not to absorb.

## The final mental model

If the entire Wiki collapses into one picture, use this:

```mermaid
flowchart LR
    E["Evidence"] --> C["Canonical facts"] --> R["Reconstructed state"] --> X["Reconciliation"] --> D["Decisions"]
    P["Operational provenance"] -. explains .-> E
    P -. explains .-> R
    P -. explains .-> D
```

Personal Finance ETL is a system for turning evidence into decisions **without losing the ability to explain the path between them**.

The project started because personal finance data was fragmented. The mature architecture is still solving that same problem. It has simply become much less tolerant of ambiguity along the way.

> Somehow “I want a better month-end view” eventually acquired deterministic identity serialization and coordinated database recovery. Completely normal hobby-project behavior. 😂

## Go deeper

- [Project](../docs/about/project.md)
- [Roadmap](../docs/roadmap.md)
- [About Me](../docs/about/about-me.md)

## End of the guided journey

← **Previous:** [15 · Running & Exploring](15-Running-and-Exploring)
