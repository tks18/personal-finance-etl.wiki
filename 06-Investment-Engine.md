# 06 · Investment Engine

The Investment Engine is where transaction history becomes portfolio state.

Its core journey is:

```text
buy
→ lot
→ hold
→ partial/full sell
→ realized state
→ remaining inventory
→ current valuation
→ performance
→ tax-aware planning state
```

Stocks and mutual funds arrive through different source adapters, but once they reach canonical financial contracts the shared methodology can take over.

---

## Why lots exist

A current holding tells me **what I own now**.

It does not necessarily tell me **how I got there**.

If I bought the same instrument several times:

```text
Lot A
Lot B
Lot C
```

those lots can have different:

```text
purchase dates
cost bases
holding periods
returns
tax treatment
```

Collapsing them too early destroys useful financial history.

---

## FIFO turns history into state

The current methodology uses FIFO.

A sale consumes the oldest available lot first.

```text
Lot A  ─┐
Lot B   ├─ FIFO queue
Lot C  ─┘
   ↓
Sell
   ↓
consume A first
then B if needed
```

Partial disposal matters because a lot can survive a sale with reduced quantity.

The remaining inventory therefore carries history forward.

---

## Realized and unrealized state are different

A consumed lot contributes to realized state.

An active lot contributes to current/unrealized state.

```text
sold history
→ realized gain/loss

open inventory
→ unrealized gain/loss
→ tax-if-sold
```

Those states should not be mixed simply because they belong to the same ISIN.

---

## Broker reconciliation anchors current state

Transaction history can be incomplete or imperfect.

The broker's current position therefore acts as an independent reconciliation anchor.

```text
reconstructed quantity/cost
        ↕
broker current state
```

If they disagree, the engine can reconcile the active inventory.

But reconciliation does not magically create missing historical evidence.

A synthetic quantity/basis adjustment is useful for current-state coherence while carrying weaker acquisition evidence than an observed purchase.

That distinction matters for tax review.

---

## Tax lots are part of the investment story

Tax-oriented state follows the lot history.

Conceptually:

```text
acquisition date
+
sale/reference date
+
instrument tax classification
+
configured financial-year context
        ↓
holding treatment
        ↓
realized / tax-if-sold state
```

The application uses this for portfolio planning and filing guidance.

It does not claim to replace final tax-return due diligence.

Exact holding/rate semantics belong in the canonical Tax Methodology docs.

---

## Shadow benchmark portfolios

Comparing only final returns can hide timing.

So the engine asks a stronger question:

> **What if the same investment cash flows had been directed to the mapped benchmark?**

That creates a shadow benchmark portfolio with the same contribution timing.

```text
actual cash flow timing
        ├── actual instrument
        └── mapped benchmark
```

Now the comparison is about investment choice rather than simply comparing unrelated start/end returns.

---

## XIRR is cash-flow aware

Investment performance is reconstructed from dated cash flows.

At a conceptual level:

```text
buys
→ negative cash flows

sells
→ positive cash flows

remaining terminal value
→ final positive cash flow
```

Then XIRR solves for the annualized rate consistent with those dated flows.

Portfolio XIRR must be reconstructed at portfolio grain.

It is not:

```text
average(ISIN XIRR)
```

Degenerate cash-flow patterns can make XIRR undefined, which is a different economic state from a meaningful 0% return.

---

## After-tax performance

The engine can also replace the terminal market value with a modelled after-tax liquidation value.

That creates a useful planning comparison:

```text
pre-tax XIRR
vs
after-tax XIRR
```

The difference represents tax drag under the modelled assumptions.

---

## Historical path risk

A final return does not describe the journey.

The engine therefore also considers path-sensitive measures such as drawdown.

Two portfolios can reach similar endpoints through very different experiences.

That matters for decision-making and planning.

---

## Aggregation is hierarchical

Lot-level state can be recomputed upward through meaningful grains:

```text
Lot
→ ISIN
→ subtype
→ class
→ instrument type
→ sector / industry
→ portfolio
```

Non-additive measures such as XIRR are recomputed at the target grain rather than averaged upward.

---

## Failure semantics protect completeness

Per-ISIN work can run independently.

But:

```text
19 successful instruments
+
1 failed instrument
≠
successful portfolio
```

A worker failure propagates rather than silently producing an incomplete portfolio.

That is a financial correctness decision as much as an engineering decision.

---

## The Investment Engine in one sentence

> **Preserve lot history long enough to reconstruct current state, realized history, performance and tax-aware decision support without confusing one grain for another.**

---

## Go deeper

### Canonical docs

- [Investment Analytics](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/investment-analytics.md)
- [Tax Methodology](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/tax-methodology.md)
- [Metrics & Methodology](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/metrics-and-methodology.md)
- [Silver Data Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/silver-data-contracts.md)

### Continue the tour

[[07 · Cash Flow & Wealth →|07-Cash-Flow-and-Wealth]]

[[← 05 · Financial Model|05-Financial-Model]]
