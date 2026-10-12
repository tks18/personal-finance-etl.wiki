# 14 · Configuration & Customization

Configuration is part of the financial model, not merely application plumbing. Runtime Settings describe where the system operates. FinancialRules describe how financial evidence is interpreted. FIRE and Monte Carlo parameters describe how future uncertainty is modeled.

Changing a path and changing an LTCG threshold are both configuration edits, but they do not have remotely the same semantic consequences. This chapter teaches those boundaries and the safe customization model.

## The chapter in one picture

```mermaid
flowchart TB
    SET["Settings"] --> PHY["Physical execution"]
    RULES["FinancialRules"] --> SEM["Financial semantics"]
    FIRE["FIRE / simulation rules"] --> STO["Stochastic behavior"]
    PHY --> RUN["Run"]
    SEM --> RUN
    STO --> RUN
```

## Three configuration domains

**Three configuration domains** is easiest to understand as part of the wider configuration & customization story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Settings

**Settings** is easiest to understand as part of the wider configuration & customization story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## FinancialRules

**FinancialRules** is easiest to understand as part of the wider configuration & customization story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **financialrules** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

```mermaid
flowchart LR
    CHANGE["Configuration change"] --> SNAP["Snapshot / fingerprint"]
    SNAP --> OUT["Changed interpretation or output"]
    OUT --> AUDIT["Auditable provenance"]
```

## Tax and investment semantics

**Tax and investment semantics** is easiest to understand as part of the wider configuration & customization story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## FIRE parameters

**FIRE parameters** is easiest to understand as part of the wider configuration & customization story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Snapshots and fingerprints

**Snapshots and fingerprints** is easiest to understand as part of the wider configuration & customization story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **snapshots and fingerprints** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Safe customization

**Safe customization** is easiest to understand as part of the wider configuration & customization story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Adding sources and contracts

**Adding sources and contracts** is easiest to understand as part of the wider configuration & customization story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## What configuration cannot safely paper over

**What configuration cannot safely paper over** is easiest to understand as part of the wider configuration & customization story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **what configuration cannot safely paper over** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Runtime settings and financial rules are different contracts

A database path changes *where* the application operates. A tax holding threshold changes *what financial events mean*.

Putting both into one undifferentiated config model would make operational and financial changes look equally harmless.

## Configuration participates in provenance

Runs snapshot Settings and FinancialRules. Simulation provenance separately fingerprints relevant model/input context.

That makes a configuration change explainable later.

## Safe customization starts with ownership

Before changing behavior, ask:

1. Is this a new source representation?
2. Is it a new canonical financial concept?
3. Is it a new presentation?
4. Is it a financial-policy change?
5. Is it a stochastic-model assumption?

Each answer has a different extension path.

## Adding a source is not one file

A genuinely new source may touch discovery, extraction, Bronze registration, canonical transformation, identity, and downstream validation.

Treating customization as “add another dataframe function” is how contract drift sneaks in wearing a fake moustache.

## Validators and expectations

Not every sensible financial invariant is currently enforced by Pydantic. The technical docs distinguish implemented validators from recommended semantic constraints. The Wiki carries the same honesty: configuration flexibility is not evidence that every combination is financially sensible.

## A worked mental model

When reading this part of the system, follow the same sequence every time:

1. **Start with evidence.** Identify what was directly observed or configured.
2. **Identify the canonical fact.** Determine how source-specific vocabulary is normalized.
3. **Identify reconstructed state.** Ask whether the system inferred holdings, lots, valuations, classifications, or scenarios.
4. **Find the independent challenge.** Broker state, cash balances, contract validation, or runtime checks may disagree with reconstruction.
5. **Follow the provenance.** Determine which run, identity, event, rule snapshot, or simulation context explains the output.
6. **Only then read the presentation.** Gold and Power BI are the end of the reasoning chain, not the beginning.

That sequence is intentionally repetitive across the Wiki because it is the core habit that makes the architecture understandable.

## Common misconceptions

- **Derived does not mean observed.** Reconstructed state can be deterministic and still remain derived.
- **A successful calculation is not automatically a trustworthy financial answer.** Grain, inputs, and ownership still matter.
- **Current analytical state is not historical operational truth.** DuckDB Meta and the SQLite Control Plane answer different questions.
- **Configuration is not harmless metadata.** Some settings change financial interpretation or stochastic behavior.
- **Presentation is not authority.** A Power BI measure cannot repair upstream semantic ambiguity without creating a second model.

## Where the abstraction stops

This Wiki intentionally stops before physical column-by-column contracts, complete algorithms, and every validation branch. Those belong in `/docs`, where the implementation is specified precisely. The Wiki's job is to leave the reader with a correct mental model and enough vocabulary to read those specifications without getting ambushed by terminology.

## Go deeper in `/docs`

- [Readme](../docs/configuration/README.md)
- [Data Contract And Schema Evolution](../docs/developer/data-contract-and-schema-evolution.md)

## Continue the journey

← **Previous:** [13 · Engineering Decisions](13-Engineering-Decisions)
**Next:** [15 · Running & Exploring](15-Running-and-Exploring) →
