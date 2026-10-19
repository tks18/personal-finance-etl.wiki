# Configuration & Customization

Configuration is where a stable engine becomes **my** financial system.

But not every configurable value has the same authority.

The project separates runtime topology from financial policy so a database path does not sit beside a Tax assumption pretending they are conceptually identical.

## Two broad kinds of configuration

```mermaid
flowchart LR
    CFG["Configuration"] --> RUN["Runtime settings"]
    CFG --> FIN["Financial rules"]

    RUN --> PATH["paths · databases · operational options"]
    FIN --> TAX["Tax policy"]
    FIN --> INV["investment policy"]
    FIN --> HH["household / budget policy"]
    FIN --> FIRE["FIRE / simulation assumptions"]
```

## Runtime settings answer “where and how?”

Examples include:

- source locations;
- database paths;
- application/runtime behavior;
- preferences or operational context.

These settings determine topology, not financial meaning.

## Financial rules answer “under which policy?”

Examples include:

- financial classification rules;
- portfolio/budget policy;
- Tax assumptions;
- FIRE assumptions;
- simulation parameters.

Changing these values can change outputs even when source evidence stays identical.

That is why rules deserve explicit validation and provenance.

## Pydantic makes invalid states harder to configure

Validated models catch obvious structural problems early:

- missing required settings;
- invalid ranges;
- inconsistent values;
- malformed paths/parameters where validated.

Validation is not perfect proof of financial reasonableness.

A technically valid 99% withdrawal rate can still be a deeply creative retirement plan.

The system distinguishes structural validation from semantic judgment.

## Rules are fingerprinted

Configuration snapshots can be canonicalized and hashed so runs can record which settings/rules were active.

```mermaid
flowchart LR
    RULES["Validated rules"] --> CAN["Canonical snapshot"]
    CAN --> HASH["SHA-256 fingerprint"]
    HASH --> CP["Control Plane provenance"]
```

This turns configuration from “whatever the file contained today” into reproducible run context.

## FIRE needs deeper provenance

Simulation adds model/input/result fingerprints because forward modeling is especially sensitive to assumptions.

That makes it possible to compare scenarios with a clear answer to:

> Which assumptions changed?

## Safe customization follows ownership

Want to change a source path?

Change runtime settings.

Want to change a budget rule?

Change financial policy.

Want to add a broker source?

That is developer work across provider/application/contracts, not a configuration tweak.

Want to change FIFO semantics?

That is a domain-model change and should be treated with the seriousness of changing financial history.

## Configuration should not become a hidden programming language

It is tempting to make every behavior configurable.

That can create a system where the code is simple and the configuration file is an undocumented second codebase.

The project keeps configuration focused on values/policies that genuinely benefit from user control.

## What customization should preserve

A safe customization should maintain:

- financial grain;
- deterministic identity where relevant;
- evidence provenance;
- validity/null semantics;
- dependency ownership;
- reproducibility.

If customization changes those, it has crossed into schema/domain evolution.

## Configuration hands us to developer engineering

At some point “customization” stops being changing a value and becomes changing the system.

The next chapter teaches what happens then: how an edit moves through typing, tests, quality gates, Git hooks, PR certification, build, and release.

[[Next: Developer & Release Engineering →|15-Developer-and-Release-Engineering]]

For the complete policy surface, see the [Configuration docs](https://github.com/tks18/personal-finance-etl/tree/master/docs/configuration).
