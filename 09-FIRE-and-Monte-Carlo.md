# 09 · FIRE & Monte Carlo

FIRE is deliberately late in the Personal Finance ETL lineage.

Before the simulation runs, the platform has already reconstructed:

```text
household activity
wealth
investment market state
embedded tax
spending
savings
```

The simulation therefore begins from a connected financial state rather than a manually entered portfolio number.

---

## The planning lineage

```mermaid
flowchart LR
    WEALTH["After-Tax Wealth"] --> STATE["Current Financial State"]
    SPEND["Core Spending"] --> STATE
    SAVE["Savings / Contributions"] --> STATE
    RULES["FinancialRules"] --> STATE

    STATE --> DET["Deterministic FI"]
    DET --> MC["Monte Carlo"]
    MC --> GOLD["Curated Planning Outputs"]
```

The methodology has three layers:

```text
current state
→ deterministic planning
→ stochastic scenario modelling
```

---

## Deterministic FI first

A basic FI target can be represented as:

```text
FI Target
= Annual Core Expense / Withdrawal Rate
```

This is useful as an anchor.

But every term hides a policy question:

```text
Which expenses are core?
Which wealth is eligible?
Pre-tax or after-tax wealth?
Which withdrawal rate?
How is inflation handled?
```

That is why the FI target belongs inside the broader financial-policy model.

---

## Current position

Once target and eligible wealth are defined:

```text
FI Coverage
= Eligible Wealth / FI Target
```

and:

```text
FI Gap
= FI Target - Eligible Wealth
```

Those are current-state planning metrics.

They are not forecasts.

---

## Why deterministic planning is not enough

Two households can have identical:

```text
wealth
spending
savings
expected return
```

and still reach very different outcomes because the **order** of returns differs.

Sequence matters when money enters or leaves the portfolio.

That is especially important around retirement.

---

## The simulation engine

The FIRE engine uses NumPy/Numba because repeated numerical state transitions are a different workload from dataframe transformation.

```text
Polars
→ tabular financial transformation

stateful Python
→ FIFO

NumPy / Numba
→ stochastic simulation
```

Again, the project chooses compute models by problem shape.

---

## Market regimes

The simulation can represent environments such as:

```text
Bull
Bear
Stagflation
```

A regime can influence assumptions around:

```text
expected return
volatility
inflation
```

The world is not modelled as one stationary return distribution forever.

---

## Regime transitions

The next regime depends on the current regime through configured transition probabilities.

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

Conceptually:

```text
P(next regime = j | current regime = i)
```

Each current-state row forms a valid probability distribution.

This allows regime persistence without scripting one deterministic future.

---

## Fat tails

Ordinary Gaussian shocks can underrepresent extreme outcomes.

The simulation can use heavier-tailed shocks.

Conceptually:

```text
regime expected return
+
fat-tailed stochastic shock
=
period return
```

This does not claim one chosen distribution is the true law of markets.

It is a scenario assumption.

---

## Jump events

Extreme market behaviour can also include discrete jump/crash events.

```text
ordinary stochastic process
+
low-frequency jump process
```

This lets the model separate:

```text
ordinary volatility
```

from:

```text
discontinuous stress
```

rather than forcing one parameter to represent both.

---

## Inflation is stochastic too

FIRE is fundamentally about future purchasing power.

So inflation affects:

```text
future spending
FI requirement
real wealth
withdrawal needs
```

```mermaid
flowchart LR
    INF["Inflation State"] --> EXP["Future Expense"]
    INF --> REAL["Real Purchasing Power"]
    EXP --> NEED["FI Requirement"]
    REAL --> PLAN["Planning Outcome"]
    NEED --> PLAN
```

A large nominal portfolio is not automatically a strong real outcome.

---

## Human capital belongs in accumulation modelling

Before FI, financial capital is only part of the picture.

The household also has:

```text
earning capacity
contribution capacity
employment risk
```

The model can represent human-capital shocks:

```mermaid
flowchart LR
    EMP["Normal Employment"] --> SHOCK{"Shock?"}
    SHOCK -->|"No"| EMP
    SHOCK -->|"Yes"| LOSS["Income / Contribution Disruption"]
    LOSS --> REC["Recovery"]
    REC --> EMP
```

This matters because a FIRE path depends on both:

```text
what the portfolio earns
and
what the household can keep contributing
```

---

## Contributions are state transitions

During accumulation:

```text
Wealth_t
+ Contribution_t
+ Investment Return_t
=
Wealth_(t+1)
```

Contribution state can itself depend on:

```text
income
spending
inflation
employment state
```

So the accumulation path is not just a market simulation.

---

## Glide paths

Target allocation can evolve through time or FI proximity.

```text
Accumulation Allocation
        ↓
Transition
        ↓
Near-FI Allocation
        ↓
Post-FI Allocation
```

The glide path is configured policy.

It is not a prediction about what markets will do.

---

## Portfolio drag

The simulation can distinguish:

```text
gross market return
```

from:

```text
net investor return
```

through configured drag/friction assumptions.

This makes costs explicit instead of silently lowering expected return somewhere inside the kernel.

---

## Dynamic withdrawals

Post-FI spending does not need to follow one rigid path.

A withdrawal strategy can respond to portfolio/market state.

```mermaid
flowchart LR
    BASE["Baseline Spending"] --> RULE["Withdrawal Policy"]
    PORT["Portfolio State"] --> RULE
    MARKET["Market State"] --> RULE
    RULE --> DRAW["Actual Withdrawal"]
```

Thresholds belong in configuration.

Fundamentally different withdrawal algorithms belong behind strategies.

---

## Sequence-of-returns risk

Sequence risk is why path simulation matters.

During accumulation:

```text
bad returns early
+
future contributions
```

may still allow recovery.

During withdrawal:

```text
bad returns early
+
forced withdrawals
```

can permanently reduce the capital available for recovery.

The same average return can therefore produce very different outcomes.

---

## Simulation output is a distribution

The engine does not produce one "retirement date."

It produces a distribution of scenarios.

Selected serving outputs include:

```text
P10 months to FI
P50 months to FI
P90 months to FI
modelled probability of success
P50 FI date
base runway
stressed runway
P50 nominal terminal wealth
```

The Gold layer publishes selected decision outputs rather than every internal simulation statistic.

---

## How to read percentiles

If the metric is:

```text
months to FI
```

then:

```text
lower
→ earlier FI
```

If the metric is:

```text
terminal wealth
```

then:

```text
higher
→ more wealth
```

So P10/P50/P90 are not inherently "bad/normal/good."

The metric direction matters.

---

## Modelled probability of success

Conceptually:

```text
Modelled Probability of Success
= Successful Simulation Paths / Total Simulation Paths
```

The key word is:

> **modelled**

This is probability **inside the configured scenario model**.

It is not an externally calibrated prediction of the real world.

---

## Assumptions are provenance

FIRE assumptions live inside `FinancialRules`.

That payload is content-addressed and linked to the run.

```text
FIRE assumptions
      ↓
FinancialRules
      ↓
SHA-256 snapshot
      ↓
run provenance
```

This matters because small assumption changes can materially alter the output distribution.

---

## Sensitivity matters more than decimal places

A simulation can produce very precise-looking numbers.

That does not make the assumptions equally precise.

The more useful planning question is often:

> **How does the conclusion move when the assumptions change?**

rather than:

> What is the eighth decimal place of one simulated result?

The configuration architecture makes that sensitivity inspectable.

---

## What the simulation does not know

It does not know:

```text
future market regimes
future inflation
future employment shocks
future tax law
future spending behaviour
future life events
```

It explores configured scenarios.

That distinction keeps quantitative sophistication from turning into false certainty.

---

## The deeper idea

FIRE is not a separate calculator bolted onto the repository.

It is the final consumer of the entire financial lineage:

```mermaid
flowchart TB
    EVID["Evidence"] --> STATE["Reconstructed Financial State"]
    STATE --> TAX["After-Tax Wealth"]
    STATE --> SPEND["Spending / Savings"]
    TAX --> FIRE["FIRE Model"]
    SPEND --> FIRE
    FIRE --> DIST["Scenario Distribution"]
    DIST --> DEC["Planning Decision Support"]
```

If upstream financial truth is weak, a sophisticated simulation only produces more elaborate uncertainty around a weak starting point.

That is why FIRE comes last.

---

## Go deeper

### Canonical docs

- [FIRE Methodology](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/fire-methodology.md)
- [FIRE Configuration](https://github.com/tks18/personal-finance-etl/blob/master/docs/configuration/fire-configuration.md)
- [Metrics & Methodology](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/metrics-and-methodology.md)

### Continue the tour

**← [[Cash Flow & Wealth|08-Cash-Flow-and-Wealth]] · Next → [[Warehouse & Power BI|10-Warehouse-and-Power-BI]]**
