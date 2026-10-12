# 11 · Engineering Decisions

The project contains a lot of machinery, but most of it follows a small set of recurring decisions: separate authorities, preserve evidence, make grain explicit, prefer deterministic reconstruction, and use different compute models for different workloads.

## SQLite + DuckDB

SQLite is excellent for transactional operational history and small relational repositories. DuckDB is excellent for analytical scans and columnar publication. Asking either one to do both jobs would make the architecture simpler on a diagram and messier in practice.

## Incremental Bronze + rebuilt analytics

Source synchronization is where repeated work is expensive and avoidable. Derived financial analytics are where stale incremental state can become dangerous.

So the system incrementally synchronizes source-shaped Bronze while rebuilding Silver/Gold from complete state. It is a pragmatic trade: less clever incremental analytics, fewer classes of correctness bug.

## Polars for vectorized work, state machines for stateful work

Polars handles lazy/vectorized transformation well. FIFO is inherently stateful. Monte Carlo is numerical. The project does not force one abstraction to win every argument.

```text
vectorized tables → Polars
ordered lot state → Python state machine
stochastic arrays → NumPy / Numba
```

## Financial policy in configuration

Classification rules, tax parameters, portfolio assumptions and FIRE behavior belong in validated configuration when they are policy rather than code-path differences.

That keeps financial meaning inspectable and snapshot-able.

## Evidence before prediction

Tax and FIRE are deliberately downstream. The project does not start with forecasting and then backfill accounting later. Reconciled state comes first; planning consumes it.

## Scope discipline

The project is not trying to become a brokerage, universal tax engine, ERP, multi-tenant SaaS, or generic data platform. A personal system can be sophisticated without developing an identity crisis.

## Decision: preserve source evidence separately from analytics

Derived tables are disposable in principle because they can be rebuilt. Source evidence and operational provenance are not disposable in the same way. That difference justifies separate persistence and retention semantics.

## Decision: explicit identities over row-order convenience

Row order is not a financial identity. Deterministic IDs make facts stable across rebuilds and allow downstream events to reference upstream meaning.

## Decision: reconciliation is visible

When observed and reconstructed state disagree, the system records the correction path. It does not quietly rewrite history so every downstream table looks clean.

## Decision: compute only useful complexity

The project has removed metrics that did not support real decisions. Sophistication is not measured by the number of ratios in the warehouse.

## Decision: documentation is part of the product

The same Markdown knowledge base is packaged for repository, CLI and desktop use through a manifest-driven renderer. That choice reflects a broader principle: operational knowledge should travel with the software, not live only in the maintainer's memory.

## Decision: maturity can mean fewer features

The current roadmap prioritizes QA, documentation, correctness and maintainability. Feature velocity is not the only signal that a project is alive. Sometimes the adult phase of software is learning to stop adding furniture to a room that already has nowhere to walk.

## Go deeper

- [Design Decisions](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/design-decisions.md)
- [Project Story](https://github.com/tks18/personal-finance-etl/blob/master/docs/about/project.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [10 · Reliability & Recovery](12-Reliability-and-Recovery) · **Next:** [15 · Configuration & Customization](14-Configuration-and-Customization) →
