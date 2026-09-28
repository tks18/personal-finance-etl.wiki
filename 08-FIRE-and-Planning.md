# 08 · FIRE & Planning

FIRE is not a separate calculator bolted onto the side of the application.

It sits at the end of a lineage:

```text
financial evidence
→ household state
→ investment state
→ cash flow
→ wealth
→ spending needs
→ planning
```

That lineage matters because a sophisticated simulation cannot repair weak financial inputs.

---

## Deterministic planning comes first

Before simulation, the system can answer simpler questions.

For example:

```text
What is my current investable wealth?
What is my core annual spending?
What FI target follows from the configured withdrawal assumption?
How far am I from that target?
```

That creates a deterministic baseline.

Simulation should add uncertainty around a coherent baseline, not replace one.

---

## Why deterministic planning is not enough

A single expected return produces a clean path.

Real life does not.

Planning is exposed to:

```text
market regimes
volatility
inflation
large negative events
employment shocks
contribution changes
withdrawal behavior
sequence-of-returns risk
```

That is why the project also models a distribution of possible futures.

---

## The simulation engine

At a high level:

```mermaid
flowchart LR
    NOW["Current Financial State"] --> ASS["Explicit Assumptions"]
    ASS --> PATHS["Many Future Paths"]
    PATHS --> DIST["Outcome Distribution"]
    DIST --> DEC["Planning Decisions"]
```

The exact numerical machinery lives in `/docs`.

The Wiki-level idea is simpler:

> **Planning should show a range of plausible outcomes, not pretend one forecast is destiny.**

---

## Market regimes

Markets are not assumed to behave identically every month.

The model can move between broad states such as:

```text
bull
bear
stagflation
```

with transition probabilities.

That creates persistence in market conditions instead of treating every period as an independent draw from one distribution.

---

## Fat tails and jump events

Normal distributions are convenient.

Markets occasionally are not.

The simulation therefore includes mechanisms for:

```text
fatter-than-normal tails
+
discrete negative jump events
```

not because it can predict the next crash, but because planning should not assume extreme outcomes are impossible.

---

## Inflation is uncertain too

FIRE is fundamentally about future spending power.

So inflation belongs inside the uncertainty model rather than existing only as one fixed number outside it.

The important output is not merely nominal terminal wealth.

It is what that wealth means relative to future spending.

---

## Human capital belongs in accumulation

Before FI, employment and income are part of the financial system.

A market downturn can coincide with:

```text
job loss
reduced bonus
lower contribution capacity
```

Treating labor income as perfectly stable would make the accumulation phase unrealistically independent from the market environment.

---

## Glide paths and withdrawals

The model can also represent changes in portfolio behavior around FI:

```text
accumulation
→ de-risking near target
→ decumulation
→ withdrawal policy
```

This matters because sequence risk is especially dangerous around the point where withdrawals begin.

---

## Simulation output is a distribution

The engine produces planning outputs such as:

```text
P10
P50
P90
modelled probability of success
FI timing
terminal wealth
runway
```

These are **simulated planning states**.

They are not observed facts.

---

## How to read percentiles

A percentile is not a promise.

It answers:

> **Where did this outcome sit inside the configured simulation distribution?**

Change the assumptions and the distribution can change.

That is why assumption provenance matters.

---

## Sensitivity matters more than decimal places

A model can generate very precise numbers from uncertain assumptions.

I care more about:

```text
Does the conclusion survive reasonable assumption changes?
```

than:

```text
What is the eighth decimal place?
```

That is a healthier way to use quantitative planning.

---

## The deeper idea

> **FIRE planning is downstream financial state plus explicit uncertainty.**

The simulation is valuable because the financial model beneath it is connected, not because Monte Carlo itself is magical.

---

## Go deeper

### Canonical docs

- [FIRE Methodology](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/fire-methodology.md)
- [FIRE Configuration](https://github.com/tks18/personal-finance-etl/blob/master/docs/configuration/fire-configuration.md)
- [Metrics & Methodology](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/metrics-and-methodology.md)

### Continue the tour

[[09 · Warehouse & Power BI →|09-Warehouse-and-Power-BI]]

[[← 07 · Cash Flow & Wealth|07-Cash-Flow-and-Wealth]]
