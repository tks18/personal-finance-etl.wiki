# 11 · Engineering Decisions

Personal Finance ETL has accumulated a lot of machinery.

The interesting question is not:

> **How many components are there?**

It is:

> **Which decisions make the components cohere?**

These are the choices that define the project.

---

## 1 · SQLite owns operational truth

The Control Plane needs:

```text
durable local state
transactions
foreign keys
simple inspection
small operational writes
```

SQLite fits that workload extremely well.

The point is not that SQLite is universally superior.

It is that the operational workload does not need an analytical database or a distributed service.

---

## 2 · DuckDB owns analytical state

The warehouse needs:

```text
columnar analytics
SQL
local execution
Power BI-friendly persistence
fast rebuilds
```

DuckDB fits that workload.

Separating SQLite and DuckDB lets each database do the job it is good at.

---

## 3 · Evidence survives computation

Derived analytical tables can be rebuilt.

Original evidence is harder to replace.

So the system gives evidence a stronger durability boundary than derived state.

That single decision enables much of the later recovery model.

---

## 4 · Bronze persists; Silver and Gold rebuild

The source history is incremental.

The downstream analytical model is deterministic enough to rebuild.

So:

```text
incremental source synchronization
→ persistent Bronze

complete Bronze
→ rebuilt Silver / Gold
```

This avoids turning every downstream financial transformation into complicated incremental state management.

---

## 5 · Canonical finance comes before analytics

Source-specific assumptions should terminate early.

```text
provider-specific source
→ normalization
→ canonical finance
→ reusable engine
```

If a new broker requires edits throughout FIFO, wealth and FIRE, the source boundary is leaking.

---

## 6 · Stateful finance is allowed to be stateful

FIFO is naturally a queue of economic inventory.

Trying to express every lot transition as increasingly clever dataframe algebra would make the methodology harder to inspect.

So the project uses stateful Python where state is the honest model.

Polars remains excellent for the tabular work around it.

---

## 7 · Reconcile against independent truth

The model does not get to declare itself correct merely because it ran.

Investment state can be challenged by broker state.

Cash state can be challenged by observed cash.

This is both a finance principle and a data-quality principle.

---

## 8 · Financial policy stays explicit

Values that legitimately vary belong in validated policy:

```text
classification
cash pools
target allocation
tax assumptions
FIRE assumptions
```

But fundamentally different behavior should become code structure.

The rule is:

```text
same behavior, different value
→ configuration

different behavior
→ adapter / strategy / pipeline
```

---

## 9 · Gold stays curated

The analytical engine can compute more than the decision layer needs.

Gold therefore asks:

> **What decision does this dataset support?**

If a metric has no clear consumer or interpretation, computing and publishing it merely because it sounds quantitative is not a virtue.

Some of the project's best performance improvements came from deleting work.

---

## 10 · Recovery reuses production behavior

When analytical state drifts, the preferred response is:

```text
PENDING_BRONZE
→ normal ingestion
```

not:

```text
special repair implementation
```

That keeps recovery aligned with the code path exercised during ordinary runs.

---

## 11 · SQLite + DuckDB form one recovery unit

They have different responsibilities, but together they represent one application state.

Snapshot/Restore therefore coordinates them.

This is application-level recovery rather than distributed transaction machinery.

For a local single-writer application, that is the right trade-off.

---

## 12 · Local-first by default

Financial privacy, embedded databases, Power BI and desktop/CLI workflows all fit a local architecture naturally.

Cloud infrastructure is not forbidden.

It simply needs a requirement strong enough to justify itself.

---

## Where extensions fit

The architecture now has identifiable seams:

```text
new source
→ source adapter + Bronze contract

new asset behavior
→ asset pipeline / domain logic

new policy value
→ FinancialRules

new decision surface
→ Silver/Gold contract

new technical guide
→ /docs + manifest
```

The extension rule is:

> **Add variation where the variation actually exists.**

Do not teach every downstream component about a new source if one normalization boundary can absorb the difference.

---

## Generalize from working behaviour

This is probably the most important long-term decision.

I do not want to build a universal finance framework and then hope my real portfolio fits inside it.

I want:

```text
working behavior
→ characterize variation
→ extract boundary
→ route current behavior through it
→ reconcile
```

That keeps abstraction accountable to reality.

---

## Go deeper

### Canonical docs

- [Design Decisions](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/design-decisions.md)
- [Development Guide](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/development-guide.md)
- [Adding a Data Source](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/adding-data-sources.md)
- [Adding an Asset Pipeline](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/adding-asset-pipelines.md)
- [Adding a Gold Mart](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/adding-gold-marts.md)

### Continue the tour

[[12-Project-Journey-and-Whats-Next|12 · Project Journey & What's Next →]]

[[10-Reliability-and-Recovery|← 10 · Reliability & Recovery]]
