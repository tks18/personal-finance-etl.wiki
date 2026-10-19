# FIRE & Planning

FIRE is where the project deliberately leaves historical reconstruction and enters **modeled uncertainty**.

That change in epistemic status is the most important thing to understand about this chapter.

A reconstructed FIFO lot can be deterministic.

A 30-year market path cannot.

## Start with deterministic FI state

Before simulation, the system can calculate planning metrics from current wealth, spending, and configured assumptions.

Conceptually:

```text
FI target = annual spending / withdrawal rate
```

From there the system can reason about:

- FI coverage;
- runway;
- Coast FI-style relationships;
- Lean FI-style thresholds;
- current investable wealth vs target.

These are deterministic given their inputs and policy.

## But long-horizon planning needs scenarios

A single assumed return path hides sequence risk.

Two portfolios can have the same average return and dramatically different outcomes depending on **when** bad years occur.

```mermaid
flowchart LR
    SAME["Same average return"] --> P1["Good early years\nBad later years"]
    SAME --> P2["Bad early years\nGood later years"]
    P1 --> O1["Higher survival probability"]
    P2 --> O2["Potential early depletion"]
```

That is why stochastic simulation exists.

## The simulation is a policy engine, not a crystal ball

The FIRE model can include assumptions around:

- expected returns and volatility;
- inflation;
- regime transitions;
- jump events;
- human-capital/income shocks;
- glide paths;
- withdrawal adjustments;
- simulation horizon and path count.

Those features make the model richer.

They do not make the future factual.

## Reproducibility still matters

A stochastic model can be reproducible even though it models uncertainty.

The system fingerprints:

- settings/rules;
- simulation model inputs;
- relevant run context;
- seed derivation / simulation identity.

```mermaid
flowchart LR
    RULES["Planning rules"] --> FP["Input/model fingerprints"]
    STATE["Current wealth state"] --> FP
    FP --> SEED["Deterministic seed context"]
    SEED --> MC["Monte Carlo simulation"]
    MC --> RESULT["Probability / percentile outputs"]
```

That allows the same scenario definition to be investigated later without confusing reproducibility with historical truth.

## Success probability needs interpretation

A success probability is not:

> “There is a 92% chance reality will behave exactly like this model.”

It is closer to:

> “Under the configured model and sampled paths, this proportion of simulated scenarios satisfied the success condition.”

That distinction matters enormously.

## Percentiles have direction

A low percentile of terminal wealth means something different from a high percentile of required withdrawals or drawdowns.

Metrics should document whether **higher is better, lower is better, or context-dependent**.

Otherwise percentile tables become numerically correct and semantically feral.

## Withdrawal policy can react to markets

Dynamic withdrawal rules such as Guyton-Klinger-style adjustments can make spending respond to portfolio conditions.

That creates feedback:

```mermaid
flowchart TD
    PORT["Portfolio state"] --> RULE["Withdrawal policy"]
    RULE --> SPEND["Next withdrawal"]
    SPEND --> PORT2["Next portfolio state"]
    PORT2 --> RULE
```

The model therefore simulates a **policy interacting with markets**, not just a static subtraction from a random return series.

## Human capital can be modeled separately from invested capital

Future employment/income risk is not the same as market risk.

Treating them as separate modeled drivers allows planning scenarios where:

- portfolio markets fall;
- income changes;
- expenses inflate;
- withdrawal policy adapts.

Again, this increases scenario realism, not certainty.

## FIRE results are planning evidence

The final outputs are useful for questions such as:

- How sensitive is the plan to spending?
- How does a lower withdrawal rate change coverage?
- How exposed is the plan to early sequence risk?
- How wide is the distribution of terminal outcomes?
- Which assumptions dominate results?

They are inputs to judgment.

They are not commands from the future.

## Finance has now moved from past to future

```text
observed past
    ↓
canonical/reconstructed state
    ↓
current wealth
    ↓
deterministic FI metrics
    ↓
stochastic future scenarios
```

The next question is where all of those results live and how they become useful for exploration.

That brings us to the analytical warehouse.

[[Next: Warehouse & Power BI →|11-Warehouse-and-Power-BI]]

For formulas and model semantics, see the [FIRE methodology specification](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/fire-methodology.md).
