# 14 · Configuration & Customization

Personal Finance ETL is configuration-driven, but not all configuration has the same weight. A source path changes where the application reads data. A tax threshold changes financial interpretation. A Markov transition matrix changes the probability model used for FIRE.

Treating all three as “just TOML” would hide the most important distinction.

## Three configuration domains

```mermaid
flowchart TB
    SET["Settings"] --> PHY["Physical execution"]
    RULES["FinancialRules"] --> SEM["Financial semantics"]
    FIRE["FIRE / Monte Carlo parameters"] --> STO["Stochastic behavior"]
    PHY --> RUN["Run context"]
    SEM --> RUN
    STO --> RUN
```

### Settings

Settings describe operational topology: source directories, database locations, discovery behavior, and related runtime concerns.

### FinancialRules

FinancialRules describe how evidence is interpreted: income/expense classifications, cash pools, investment mappings, tax categories, holding periods, macro fallbacks, allocation assumptions, and other domain policy.

### FIRE / simulation parameters

The stochastic subtree controls regimes, jumps, volatility, inflation, human-capital shocks, glide paths, debt behavior, withdrawals, horizons, and iterations.

These parameters change the modeled distribution of future wealth, not historical financial facts.

## Configuration participates in provenance

Runs snapshot configuration context, and simulation execution fingerprints relevant model/rule/input state.

```mermaid
flowchart LR
    CFG["Configuration"] --> SNAP["Snapshot / fingerprint"]
    SNAP --> RUN["Execution"]
    RUN --> OUT["Financial / simulation output"]
    SNAP --> AUDIT["Explain later"]
```

That makes “which rules produced this?” answerable after the current TOML has changed.

## Customization should begin with the type of change

Before editing code, classify the requested change:

```mermaid
flowchart TD
    C["What changed?"] --> S{"New source representation?"}
    S -->|yes| SRC["Source adapter / Bronze path"]
    S -->|no| F{"New canonical financial concept?"}
    F -->|yes| CAN["Transformation + contract + consumers"]
    F -->|no| P{"New presentation?"}
    P -->|yes| GOLD["Gold builder / contract"]
    P -->|no| R{"Policy / assumption?"}
    R -->|yes| CFG["FinancialRules / Settings"]
```

This prevents every customization from becoming “add another dataframe function and hope downstream discovers it.”

## Adding a source crosses several boundaries

A new source can require:

- discovery/category recognition;
- extraction;
- Bronze registration/synchronization;
- canonical transformation;
- identity semantics;
- downstream contract updates.

The developer docs specify the exact extension protocol. The Wiki's important lesson is that **source onboarding is a lifecycle, not a parser function**.

## Adding a Gold mart is a different change

Gold starts from already-canonical state. The key questions are grain, consumer, additivity, physical DDL, registry entry, publication order, and BI compatibility.

It should not need a new source adapter merely because a new dashboard visual exists.

## Validators should fail close to configuration

Where configuration relationships are structurally invalid, failure should happen when the model loads rather than deep inside simulation or finance execution.

Not every desirable cross-field invariant is currently enforced, which is why the technical reference distinguishes implemented validators from semantic expectations.

## Customization should preserve authority

A safe extension does not create a second authority for an existing concept. If Quant owns realized investment gains, a new report should consume them rather than recalculate FIFO. If the Control Plane owns artifact history, a plugin should not invent its own parallel lineage database.

That rule prevents customization from slowly dissolving the architecture.

## Go deeper

- [Configuration Reference](../docs/configuration/README.md)
- [Adding Data Sources](../docs/developer/adding-data-sources.md)
- [Adding Transformations](../docs/developer/adding-transformations.md)
- [Adding Gold Marts](../docs/developer/adding-gold-marts.md)

## Continue

← **Previous:** [13 · Engineering Decisions](13-Engineering-Decisions)  
**Next:** [15 · Running & Exploring](15-Running-and-Exploring) →
