# 01 · Why This Exists

Personal Finance ETL did not begin because I wanted to build an ETL framework.

It began because I wanted to answer:

> **Can I reconstruct my financial state well enough to trust it at month-end and use it for real decisions?**

---

## The first problem was not ETL

My financial evidence lives in different shapes:

```text
bank / household transactions
broker orders
broker holdings
market prices
reference mappings
opening balances
```

Each source knows something.

None of them knows the whole financial state.

A transaction tells me that money moved.

A broker snapshot tells me what the broker sees now.

A market price tells me what an asset is worth at one point in time.

The application exists to connect those pieces without pretending they are the same kind of evidence.

---

## The problem ladder

The project grew because every useful answer exposed another question.

```mermaid
flowchart LR
    A["What happened?"] --> B["What do I own?"]
    B --> C["Does reconstructed state match reality?"]
    C --> D["How did investments perform?"]
    D --> E["What is the tax-aware state?"]
    E --> F["What is household wealth?"]
    F --> G["What does this imply for FIRE?"]
```

That is why the project became larger than a file-import script.

The finance demanded state.

The state demanded provenance.

The provenance demanded operational memory.

And once those existed, reliability started to matter too.

---

## Why reconciliation became a design principle

A financial model should be challengeable.

For investments:

```text
transaction history
→ reconstructed lots
→ reconstructed quantity
```

can be compared with:

```text
broker-reported current state
```

For cash:

```text
opening cash
+ income
- expenses
± transfers
```

can be compared with observed closing cash.

A mismatch is not merely an inconvenience.

It is information.

That idea became one of the project's strongest design principles:

> **Independent truth should be able to challenge reconstructed truth.**

---

## Why raw evidence became important

As the pipeline became incremental, I stopped wanting analytical state to be the only surviving representation of the source.

The system therefore separates:

```text
evidence
from
derived analytical state
```

That allows the analytical layers to be rebuilt while the original source evidence survives behind a stronger durability boundary.

---

## Production scale changed the engineering problem

By September 2026, the production environment contained more than **1,600 source artifacts** and continued growing through daily broker snapshots.

At that scale, questions such as these stop being theoretical:

```text
Have I already processed this?
Did this file change?
Was it renamed?
Did Bronze lose part of the state?
What happened during the failed run?
Can I recover both databases together?
```

The architecture grew in response to those questions.

Not because a personal-finance application needed to cosplay as a hyperscaler. 😄

---

## Why finance and data engineering merged

The project sits at an unusual intersection:

```text
data engineering
+
software architecture
+
BI
+
finance
+
investment analytics
```

The data-engineering side makes the state reproducible.

The finance side tells the pipeline what the state means.

Neither is especially useful here without the other.

---

## Why local-first fits

The workload is private, single-user and naturally compatible with embedded databases.

So the default architecture stays local:

```text
SQLite
DuckDB
Polars
Power BI
CLI / Desktop
```

That keeps financial evidence close to the machine using it and avoids introducing infrastructure that the problem does not need.

---

## The project today

The current system is best understood as:

> **a local financial data platform that preserves evidence, reconstructs financial state, reconciles it, and turns it into decision support.**

The rest of this Wiki explains how.

---

## Go deeper

### Canonical docs

- [Project Overview](https://github.com/tks18/personal-finance-etl/blob/master/docs/about/project.md)
- [Financial Model](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/financial-model.md)

### Continue the tour

[[02 · Architecture Tour →|02-Architecture-Tour]]

[[← Wiki Home|Home]]
