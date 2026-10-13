# 10 · FIRE & Planning

FIRE is the point where the system stops reconstructing what happened and starts exploring what **could** happen. That change in epistemic status matters. Historical holdings can be deterministically reconstructed from evidence; future wealth cannot.

## Planning begins with current state, not assumptions

Before simulation, the engine derives deterministic planning metrics from current wealth, savings, spending, age, and configured FI assumptions.

```mermaid
flowchart LR
    W["Current wealth"] --> DET["Deterministic FI layer"]
    S["Savings / spending"] --> DET
    A["Age / assumptions"] --> DET
    DET --> COV["FI coverage / targets / runway"]
```

These metrics provide interpretable anchors before uncertainty enters the model.

## Monte Carlo asks a different question

A deterministic projection asks “what happens under this assumed path?” Monte Carlo asks “what distribution of outcomes appears under this stochastic model?”

The output is therefore a probability distribution conditioned on assumptions, not a prediction of the user's future.

## Market regimes create persistent environments

The model allows returns/inflation characteristics to vary across market regimes with Markov transitions.

```mermaid
stateDiagram-v2
    Bull --> Bull
    Bull --> Bear
    Bull --> Stagflation
    Bear --> Bear
    Bear --> Bull
    Bear --> Stagflation
    Stagflation --> Stagflation
    Stagflation --> Bull
    Stagflation --> Bear
```

A transition matrix controls persistence and movement between states. Those probabilities are configuration assumptions, not secret forecasts extracted from tomorrow's newspaper.

## Jumps and fat tails make smooth paths less comfortable

Return processes can include volatility adjustments and jump events so simulated paths are not restricted to politely Gaussian behavior.

That matters because long-horizon financial plans are often damaged by rare sequences, not average months.

## Human-capital risk belongs in personal FIRE

For a working household, the ability to save is an asset-like input. Employment shocks can reduce contributions or require benefit coverage.

```mermaid
flowchart TD
    JOB["Employment state"] --> SAVE["Savings capacity"]
    SAVE --> PATH["Wealth path"]
    SHOCK["Human-capital shock"] --> JOB
    BENEFIT["Coverage / duration"] --> JOB
```

A portfolio-only simulation that assumes contributions arrive forever can be mathematically neat and personally unrealistic.

## Asset allocation can evolve through time

Glide paths allow equity/debt allocation to change as FI approaches or after FI. A debt sleeve can also affect drawdown behavior.

This means the simulation is not merely “sample one return and multiply wealth.” State evolves with time, regime, allocation, inflation, contributions, and withdrawals.

## Withdrawals can adapt

Guyton-Klinger-style behavior introduces guardrails around withdrawals rather than assuming spending remains mechanically fixed regardless of portfolio experience.

Adaptive rules do not guarantee success. They model one way a real household might respond to changing portfolio conditions.

## Inflation has its own path

Nominal wealth is not enough for long-horizon planning. Inflation evolves stochastically within configured constraints and affects the real burden of spending and FI targets.

```mermaid
flowchart LR
    RET["Returns"] --> PATH["Monthly wealth path"]
    INF["Inflation"] --> PATH
    JOB["Human capital"] --> PATH
    GLIDE["Allocation glide"] --> PATH
    WD["Withdrawal rules"] --> PATH
    JUMP["Jump events"] --> PATH
```

## Percentiles need metric-aware interpretation

A high terminal-wealth percentile is favorable. A high percentile for months-to-FI may mean it took longer.

The direction of “good” therefore depends on the metric. Percentile labels are statistical positions, not universal grades.

## Simulation provenance matters because randomness is part of the input

Runs record stochastic context such as seed and fingerprints so a simulation can be understood and replayed under compatible implementation/model context.

This is different from deterministic financial identity. Two normal simulation runs are not supposed to produce identical paths merely because the starting wealth was the same.

## What FIRE does not promise

- Historical calibration does not make future distributions objectively true.
- A high modeled success probability is not a guarantee.
- Monte Carlo cannot repair stale prices, incorrect holdings, or broken cash-flow state.
- Internal diagnostics can be richer than the subset currently published to Gold.

> Monte Carlo can model uncertainty. It cannot absolve bad upstream financial state of its sins.

## Go deeper

- [FIRE Methodology](../docs/finance/fire-methodology.md)
- [FIRE and Simulation Reference](../docs/configuration/fire-and-simulation-reference.md)
- [Metrics and Methodology](../docs/finance/metrics-and-methodology.md)

## Continue

← **Previous:** [09 · Tax Evidence & Planning](09-Tax-Evidence-and-Planning)  
**Next:** [11 · Warehouse & Power BI](11-Warehouse-and-Power-BI) →
