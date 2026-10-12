# 08 · FIRE & Planning

FIRE sits downstream of reconciled financial state. That ordering matters: a sophisticated simulation cannot rescue weak inputs. Garbage in, Monte Carlo out is still garbage; it just has percentiles now.

## From current state to planning state

```mermaid
flowchart TD
    W["After-tax market wealth"] --> D["Deterministic planning"]
    S["Trailing savings / spending"] --> D
    R["FinancialRules"] --> D
    D --> MC["Monte Carlo"]
    MC --> P["Percentile outcomes"]
    P --> G["Gold FIRE analytics"]
```

## The stochastic model

The simulation can represent:

- Bull, Bear and Stagflation regimes,
- Markov regime transitions,
- fat-tail volatility adjustments,
- jump events,
- stochastic inflation,
- human-capital/unemployment shocks,
- glide-path de-risking and re-risking,
- equity/debt sleeves,
- dynamic debt-first drawdown,
- Guyton-Klinger withdrawal behavior,
- sequence-of-returns risk.

This is intentionally more expressive than applying one fixed return and one fixed inflation rate for forty years.

## Regimes are stateful

```mermaid
stateDiagram-v2
    Bull --> Bull
    Bull --> Bear
    Bull --> Stagflation
    Bear --> Bull
    Bear --> Bear
    Bear --> Stagflation
    Stagflation --> Bull
    Stagflation --> Bear
    Stagflation --> Stagflation
```

The transition matrix is configuration, not hard-coded destiny. The model is a scenario engine under assumptions, not a forecast oracle.

## Percentiles need direction

P10 and P90 are not automatically “bad” and “good.” For months-to-FI, fewer months are better. For terminal wealth, more wealth is better. The metrics documentation makes percentile direction explicit so labels do not quietly reverse interpretation.

## Reproducibility

Simulation runs are tied to a root seed and fingerprints of model/input/rule context. That supports replay under a compatible implementation/runtime.

The goal is not to make every future run generate the same random paths. The goal is to know what context produced a recorded simulation and to be able to reproduce that context when needed.

## Gold publishes a curated subset

The simulation core computes a wider diagnostic vector than the current Gold FIRE mart exposes. Gold intentionally publishes selected planning measures such as months-to-FI percentiles, success probability, runway and terminal wealth.

Compute richly, publish selectively. The warehouse does not need every interesting intermediate statistic to become permanent BI furniture.

## Why deterministic and stochastic planning coexist

Deterministic metrics are useful for orientation: FI target, current coverage, runway, Coast/Lean FI and related measures can be explained directly from current state and assumptions.

Monte Carlo answers a different question: how does the plan behave across many plausible paths with changing regimes, inflation, shocks and withdrawals?

Neither replaces the other.

## Human capital belongs in a financial model

Before FI, the ability to keep saving is an asset-like property of employment/income. A simulation that assumes contributions continue perfectly through every market state ignores an important household risk.

Human-capital shocks model temporary savings disruption and benefit coverage, connecting career risk to portfolio outcomes.

## Glide paths change risk through time

The model can de-risk approaching FI and re-risk after FI according to configured rules. This avoids assuming one static asset allocation is appropriate across accumulation and retirement.

## Withdrawal behavior is adaptive

Guyton-Klinger-style thresholds allow lifestyle spending to respond to portfolio conditions. That is more realistic than assuming a fixed nominal withdrawal regardless of market path, although it also adds model assumptions that need interpretation.

## Probability of success is model-relative

A 90% success result means 90% of simulated paths under the configured model met the success criterion. It does not mean there is an objective 90% probability that real life will behave exactly that way.

The distinction sounds obvious, but probabilistic dashboards have a talent for acquiring more certainty than their assumptions deserve.

## Go deeper

- [FIRE Methodology](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/fire-methodology.md)
- [FIRE & Simulation Configuration](https://github.com/tks18/personal-finance-etl/blob/master/docs/configuration/fire-and-simulation-reference.md)
- [Identity & Replay](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/deterministic-identity-and-replay.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [14 · Tax Evidence & Planning](09-Tax-Evidence-and-Planning) · **Next:** [09 · Warehouse & Power BI](11-Warehouse-and-Power-BI) →
