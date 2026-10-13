# 13 · Engineering Decisions

The architecture is easier to evaluate when its trade-offs are visible. Personal Finance ETL makes several choices that are excellent for this workload and would be questionable if copied blindly into a different one.

## Decision map

```mermaid
mindmap
  root((Decisions))
    Local-first
      Privacy
      Simpler operations
    SQLite + DuckDB
      Operational history
      Analytical scans
    Persistent Bronze
      Incremental evidence
      Rebuilt analytics
    Deterministic IDs
      Stable lineage
    Explicit reconciliation
      Preserve disagreement
    Multiple compute models
      Polars
      Stateful FIFO
      Numerical simulation
```

## Local-first is a product boundary

Personal financial evidence is sensitive, the workload fits comfortably on one machine, and the main consumers are local applications and Power BI.

That makes local-first a privacy and operational choice. It does not mean the design ignores production concerns. Transactions, locks, provenance, backup, restore, and schema contracts still matter.

The project simply refuses to add cloud infrastructure because architecture diagrams look more adult when they contain three managed services and a bill.

## SQLite and DuckDB have different strengths

Using two databases creates coordination complexity. The split earns its keep because their workloads differ sharply:

| SQLite | DuckDB |
| --- | --- |
| transactional operational history | analytical scans |
| artifact/run/event relationships | columnar warehouse |
| savepoints | Silver/Gold publication |
| provenance retention | Power BI serving |

One engine could theoretically host both. Separate ownership keeps the mental model cleaner.

## Persistent Bronze, rebuilt analytics

The pipeline incrementally synchronizes source evidence into Bronze, then rebuilds derived analytical layers from complete Bronze state.

This trades some recomputation for simpler correctness.

```mermaid
flowchart LR
    SRC["Changed evidence only"] --> B["Incremental Bronze"]
    B --> FULL["Complete synchronized state"]
    FULL --> REBUILD["Rebuild Silver / engines / Gold"]
```

At the current scale, that is a good bargain. A fully incremental downstream dependency graph would be faster in theory and much harder to reason about.

## Deterministic identities are preferred over positional identity

Row number, file order, or current path are weak identities. Canonical serialization makes continuity depend on economic fields instead.

The cost is stricter normalization and versioned identity semantics. The benefit is stable lineage across deterministic rebuilds.

## Reconciliation is explicit instead of destructive

When observed and reconstructed state disagree, the system records the correction. It does not silently mutate history until the numbers agree.

That produces more concepts and more tables. It also preserves the reason the state changed.

## One compute abstraction does not rule them all

Polars is excellent for vectorized transformations. FIFO is easier to express as ordered mutable lot state. Monte Carlo wants numerical arrays and compiled loops. SQLite wants transactions. Power BI wants curated columnar outputs.

Forcing all of those into one fashionable abstraction would reduce the number of technologies and increase the number of awkward compromises.

## Gold is intentionally selective

The project has removed analytical metrics that no longer supported real decisions. A metric does not deserve permanent warehouse surface merely because it sounds quantitative.

This is a useful maturity rule:

> **Compute when useful. Publish when useful. Delete when the maintenance cost outlives the decision value.**

## Configuration is a semantic boundary

FinancialRules allow classification, tax, portfolio, and planning assumptions to change without hard-coding personal semantics throughout the codebase.

But configuration is not an excuse to generalize everything. If two sources require genuinely different processing, hiding that difference behind fifty flags can be worse than an explicit adapter.

## Generalize from observed variation

The project favors abstractions extracted from real workflows. That keeps extension points grounded in evidence rather than speculative frameworks.

A universal broker interface designed before the second genuinely different broker appears is mostly architecture fan fiction.

## Go deeper

- [Design Decisions](../docs/architecture/design-decisions.md)
- [Development Guide](../docs/developer/development-guide.md)

## Continue

← **Previous:** [12 · Reliability & Recovery](12-Reliability-and-Recovery)  
**Next:** [14 · Configuration & Customization](14-Configuration-and-Customization) →
