# 15 · Configuration & Customization

The project has two major configuration worlds: operational Settings and FinancialRules. One tells the application where/how to run; the other changes the financial meaning of what it computes.

## Settings versus FinancialRules

```mermaid
flowchart LR
    S["Settings"] --> O["Operational behavior"]
    R["FinancialRules"] --> F["Financial semantics"]
    O --> RUN["Pipeline run"]
    F --> RUN
    RUN --> SNAP["Control Plane snapshots"]
```

Settings covers paths, database names, source locations and hashing/discovery behavior. FinancialRules covers classification, tax, portfolio, macro and FIRE assumptions.

## Configuration is provenance

Runs snapshot Settings and FinancialRules. Stochastic runs additionally fingerprint relevant input/rule/model context.

So editing TOML is not merely changing preferences. Some fields change the semantic context under which financial outputs are produced.

## Customization layers

There are several different ways to extend the system:

- add/adapt a source adapter,
- add a canonical transformation,
- add a Silver/Gold contract,
- change financial policy through FinancialRules,
- extend a stateful financial engine,
- add a presentation mart.

Those are different change protocols. Treating all customization as “add another dataframe function” is how contract drift sneaks in wearing a fake moustache.

## The contract checklist

A safe analytical extension asks:

1. Who owns the meaning?
2. What is the grain?
3. What identifies a row/event?
4. Who produces it?
5. Where is the physical schema?
6. Is it registered?
7. Who consumes it?
8. How is it validated?
9. What financial invariant could it break?

The Developer docs turn those questions into concrete workflows.

## Validation reality

Pydantic validates many configuration fields, but not every semantically desirable cross-field invariant is enforced automatically. The configuration reference explicitly distinguishes enforced validators from recommended invariants.

That honesty is important when changing stochastic assumptions or allocation structures.

## Runtime configuration changes where the system looks

Settings can change source locations, target database paths, reference-file locations and hash/discovery behavior. These changes affect execution topology but should not redefine what “income” or “long-term capital gain” means.

## FinancialRules changes interpretation

FinancialRules can change classifications, tax parameters, portfolio assumptions, macro fallbacks and FIRE behavior. Those changes can alter financial outputs even when the source evidence is identical.

That is why rules are snapshotted as provenance.

## FIRE configuration is its own subsystem

The stochastic tree contains regimes, transition probabilities, volatility, jump behavior, inflation, human-capital shocks, glide paths, debt assumptions and withdrawal rules. The dedicated configuration reference exists because hiding all of that inside one giant “rules” table would be unreadable.

## Extension should follow ownership

A new broker source belongs near extraction and Bronze. A new financial classification belongs in rules/canonical transforms. A new Gold view belongs in presentation + DDL + registry. A new identity contract belongs in the identity protocol.

Putting change in the correct ownership boundary is more important than minimizing the number of files touched.

## The Developer docs are the safety rails

Before changing schemas or outputs, the Developer section explains the required producer, DDL, registry, grain, identity, consumer and validation updates. The goal is to make extension boringly complete.

## Go deeper

- [Configuration](https://github.com/tks18/personal-finance-etl/blob/master/docs/configuration/README.md)
- [Developer Guide](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/development-guide.md)
- [Schema Evolution](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/data-contract-and-schema-evolution.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [11 · Engineering Decisions](13-Engineering-Decisions) · **Next:** [16 · Running & Exploring the System](15-Running-and-Exploring) →
