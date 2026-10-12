# 10 · FIRE & Planning

FIRE sits at the end of the financial truth chain. It consumes reconciled current state, trailing savings and spending, investment wealth, and explicit assumptions. Deterministic planning answers baseline questions; Monte Carlo explores uncertainty.

The simulation is intentionally richer than a single normal-return assumption: regimes can change, jumps can occur, inflation can move, employment can be disrupted, asset allocation can glide, and withdrawals can adapt. None of that turns simulation into prophecy.

## The chapter in one picture

```mermaid
flowchart TD
    STATE["Reconciled current state"] --> DET["Deterministic FI metrics"]
    DET --> MC["Monte Carlo"]
    MC --> DIST["Outcome distributions"]
    DIST --> PLAN["Planning decisions"]
```

## FIRE starts with current truth

**FIRE starts with current truth** is easiest to understand as part of the wider fire & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Simulation adds another category of truth: a stochastic path is neither observed evidence nor a deterministic forecast. It is a conditional scenario generated from a recorded state, model, rules, and seed. The useful output is a distribution of outcomes under those assumptions, not a date stamped with false certainty.

## Deterministic planning

**Deterministic planning** is easiest to understand as part of the wider fire & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Simulation adds another category of truth: a stochastic path is neither observed evidence nor a deterministic forecast. It is a conditional scenario generated from a recorded state, model, rules, and seed. The useful output is a distribution of outcomes under those assumptions, not a date stamped with false certainty.

## Why Monte Carlo exists

**Why Monte Carlo exists** is easiest to understand as part of the wider fire & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Simulation adds another category of truth: a stochastic path is neither observed evidence nor a deterministic forecast. It is a conditional scenario generated from a recorded state, model, rules, and seed. The useful output is a distribution of outcomes under those assumptions, not a date stamped with false certainty.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **why monte carlo exists** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

```mermaid
stateDiagram-v2
    Bull --> Bull
    Bull --> Bear
    Bull --> Stagnation
    Bear --> Bull
    Bear --> Bear
    Bear --> Stagnation
    Stagnation --> Bull
    Stagnation --> Bear
    Stagnation --> Stagnation
```

## Regime switching

**Regime switching** is easiest to understand as part of the wider fire & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Simulation adds another category of truth: a stochastic path is neither observed evidence nor a deterministic forecast. It is a conditional scenario generated from a recorded state, model, rules, and seed. The useful output is a distribution of outcomes under those assumptions, not a date stamped with false certainty.

## Jumps and fat tails

**Jumps and fat tails** is easiest to understand as part of the wider fire & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Simulation adds another category of truth: a stochastic path is neither observed evidence nor a deterministic forecast. It is a conditional scenario generated from a recorded state, model, rules, and seed. The useful output is a distribution of outcomes under those assumptions, not a date stamped with false certainty.

## Inflation

**Inflation** is easiest to understand as part of the wider fire & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Simulation adds another category of truth: a stochastic path is neither observed evidence nor a deterministic forecast. It is a conditional scenario generated from a recorded state, model, rules, and seed. The useful output is a distribution of outcomes under those assumptions, not a date stamped with false certainty.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **inflation** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Human-capital risk

**Human-capital risk** is easiest to understand as part of the wider fire & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Simulation adds another category of truth: a stochastic path is neither observed evidence nor a deterministic forecast. It is a conditional scenario generated from a recorded state, model, rules, and seed. The useful output is a distribution of outcomes under those assumptions, not a date stamped with false certainty.

```mermaid
flowchart LR
    RETURNS["Market regimes"] --> PATH["Monthly path"]
    JUMPS["Jump shocks"] --> PATH
    INF["Inflation"] --> PATH
    JOB["Human-capital shocks"] --> PATH
    GLIDE["Glide path"] --> PATH
    WD["Withdrawal rules"] --> PATH
```

## Glide paths and debt

**Glide paths and debt** is easiest to understand as part of the wider fire & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Simulation adds another category of truth: a stochastic path is neither observed evidence nor a deterministic forecast. It is a conditional scenario generated from a recorded state, model, rules, and seed. The useful output is a distribution of outcomes under those assumptions, not a date stamped with false certainty.

## Adaptive withdrawals

**Adaptive withdrawals** is easiest to understand as part of the wider fire & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Simulation adds another category of truth: a stochastic path is neither observed evidence nor a deterministic forecast. It is a conditional scenario generated from a recorded state, model, rules, and seed. The useful output is a distribution of outcomes under those assumptions, not a date stamped with false certainty.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **adaptive withdrawals** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Percentiles and success

**Percentiles and success** is easiest to understand as part of the wider fire & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Simulation adds another category of truth: a stochastic path is neither observed evidence nor a deterministic forecast. It is a conditional scenario generated from a recorded state, model, rules, and seed. The useful output is a distribution of outcomes under those assumptions, not a date stamped with false certainty.

## Provenance and replay

**Provenance and replay** is easiest to understand as part of the wider fire & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Simulation adds another category of truth: a stochastic path is neither observed evidence nor a deterministic forecast. It is a conditional scenario generated from a recorded state, model, rules, and seed. The useful output is a distribution of outcomes under those assumptions, not a date stamped with false certainty.

## What simulation cannot tell you

**What simulation cannot tell you** is easiest to understand as part of the wider fire & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Simulation adds another category of truth: a stochastic path is neither observed evidence nor a deterministic forecast. It is a conditional scenario generated from a recorded state, model, rules, and seed. The useful output is a distribution of outcomes under those assumptions, not a date stamped with false certainty.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **what simulation cannot tell you** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Deterministic planning comes first

Before Monte Carlo, the system can derive baseline planning state from current wealth, savings, spending, and FI assumptions. This creates interpretable anchors such as FI coverage and deterministic trajectory.

Stochastic simulation then asks how uncertainty changes those conclusions.

## Why regimes matter

A stationary return distribution assumes the same statistical environment every month. Real financial planning often cares about clusters of strong, weak, or stagnant conditions.

The Markov regime model allows state to persist or transition.

```mermaid
flowchart LR
    BULL["Bull"] --> BULL
    BULL --> BEAR["Bear"]
    BEAR --> BEAR
    BEAR --> STAG["Stagnation"]
    STAG --> BULL
```

The transition matrix is a model assumption, not discovered prophecy.

## Human-capital risk belongs in personal finance

For a working household, savings capacity can be as important as portfolio return. Employment shocks can reduce or interrupt contributions, so the simulation models human-capital disruption rather than assuming savings arrive forever with Swiss-train punctuality.

## Glide paths change the portfolio through time

Pre-FI de-risking and post-FI allocation behavior allow the simulated portfolio to evolve instead of holding one static equity weight for decades.

## Withdrawals can adapt

Guyton-Klinger-style rules introduce conditional raises/cuts rather than assuming one perfectly rigid withdrawal path regardless of portfolio experience.

## Percentiles need directional interpretation

For terminal wealth, a high percentile is “more wealth.” For months to FI, a high percentile can mean “takes longer.” Percentile labels should therefore be interpreted in the context of the metric, not as universally good/bad.

## Reproducibility is recorded context

A simulation run records seed and model/input fingerprints so the scenario can be replayed under a compatible implementation.

That is different from claiming every future library/runtime combination will reproduce bit-identical floating-point paths forever.

> Monte Carlo can model uncertainty. It cannot absolve bad upstream financial state of its sins.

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

- [Fire Methodology](../docs/finance/fire-methodology.md)
- [Fire And Simulation Reference](../docs/configuration/fire-and-simulation-reference.md)

## Continue the journey

← **Previous:** [09 · Tax Evidence & Planning](09-Tax-Evidence-and-Planning)
**Next:** [11 · Warehouse & Power BI](11-Warehouse-and-Power-BI) →
