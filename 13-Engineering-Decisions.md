# Engineering Decisions

At this point the architecture can look inevitable.

It was not.

Every major boundary represents a trade-off between simplicity, correctness, performance, explainability, and maintenance.

This chapter collects the mental models behind the most important choices.

## Why SQLite + DuckDB instead of one database?

Because the workloads are different.

```text
SQLite
    transactional operational history
    small durable records
    run/artifact/provider provenance

DuckDB
    analytical scans
    columnar transformations
    BI/query consumption
```

Using one database would reduce moving parts.

It would also force one storage engine to serve two quite different definitions of “good workload.”

The split is worth the coordination cost because authority remains clear.

## Why persistent Bronze?

Alternative:

> always reread every external source.

That is simpler conceptually but makes rebuildability depend on external files/providers remaining available and unchanged forever.

Persistent Bronze provides a local evidence memory.

Trade-off: more storage and synchronization logic in exchange for reproducible analytical rebuilds.

## Why deterministic identity instead of database-generated IDs?

Database sequences are easy.

They identify rows, not economic events.

Deterministic identity lets the same canonical evidence remain recognizable across rebuilds.

Trade-off: identity fields/normalization become a contract that must be evolved carefully.

## Why reconstruction + reconciliation instead of trusting one source?

Transactions provide lineage.

Snapshots provide independent state observations.

Neither is universally complete.

```mermaid
flowchart LR
    T["Transaction history"] --> R["Reconstruction"]
    S["Independent snapshot"] --> C["Reconciliation"]
    R --> C
    C --> STATE["Explainable corrected state"]
```

Trade-off: more complex state handling in exchange for preserving both evidence streams.

## Why Polars lazy execution?

Many transformations benefit from query optimization, projection pruning, and reduced intermediate materialization.

Trade-off: developers need to understand where materialization boundaries actually belong.

The project therefore treats `.collect()` as a decision, not a punctuation mark.

## Why OOP and functional code together?

Stateful problems such as FIFO lots naturally benefit from objects that own lifecycle/invariants.

Pure table transforms are often clearer as functions.

```text
state + lifecycle + dependencies → object
pure deterministic mapping       → function
```

Trade-off: the codebase does not get one fashionable paradigm to put on a sticker. Tragic. 😄

## Why typed contracts?

Stable cross-boundary structures deserve names.

Typed contracts improve:

- discoverability;
- static checking;
- failure semantics;
- refactor safety;
- documentation.

Trade-off: some upfront ceremony in exchange for fewer mystery tuples and dictionary archaeology.

## Why fail closed for important missing evidence?

A financial system can often compute *something* when evidence is incomplete.

That does not mean it should.

Examples include missing FX, incomplete required provider responses, malformed populated values, and uncertain Tax evidence.

Trade-off: fewer “successful” runs, more truthful results.

## Why keep reconstructed and observed state separate?

Because disagreement is information.

If reconstruction is simply overwritten with observed state, the system loses the ability to explain the discrepancy.

Trade-off: more reconciliation machinery in exchange for provenance.

## Why separate financial rules from runtime settings?

A path to a database and a Tax/FIRE assumption are both “configuration,” but they have different meaning.

Financial rules deserve validated policy models and fingerprints because changing them changes financial outcomes.

Trade-off: a more structured config model in exchange for explicit policy provenance.

## Why one engine behind CLI and Desktop?

Because presentation is not business logic.

One application facade keeps the product surfaces consistent and reduces duplicated behavior.

Trade-off: presentation code must respect boundaries rather than taking convenient shortcuts into infrastructure.

## Why architecture tests?

Because a dependency rule that lives only in documentation becomes optional during a hurried edit.

Tests make the dependency model executable.

Trade-off: some refactors must update explicit architecture expectations instead of silently drifting.

## Why so much documentation?

Because this project contains finance, data engineering, state machines, reconstruction, Tax, simulation, and recovery.

The code proves behavior, but source alone is a poor place to reconstruct every cross-system reason months later.

The documentation system deliberately separates:

```text
README = SHOW
Wiki   = TEACH
/docs  = SPECIFY
Code   = PROVE
```

The trade-off is maintenance cost.

The benefit is that knowledge does not disappear into commit history.

## The design principle underneath all of these

Most choices follow one rule:

> **Preserve distinctions that matter financially or operationally, even when flattening them would make the code look simpler.**

The next chapter shows where that philosophy appears in configuration and safe customization.

[[Next: Configuration & Customization →|14-Configuration-and-Customization]]

For the detailed decision catalog, see [Design Decisions](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/design-decisions.md).
