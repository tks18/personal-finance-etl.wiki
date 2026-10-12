# 06 · Investment Engine

The investment engine is where transaction evidence becomes stateful portfolio history. Its job is not merely to calculate returns. It reconstructs ownership, realizes disposals, reconciles external observations, and keeps local-currency and reporting-currency economics separate.

## The investment journey

```mermaid
flowchart LR
    P["Purchases"] --> F["FIFO lots"]
    S["Sales"] --> F
    F --> R["Realized events"]
    M["Market state"] --> V["Valuation"]
    F --> V
    O["Observed broker state"] --> REC["Reconciliation"]
    F --> REC
    REC --> V
    V --> PERF["Performance / risk"]
    R --> TAX["Tax evidence"]
```

## FIFO is state, not a group-by

Purchases create acquisition lots. Sales consume the oldest active inventory first. One sale can consume several lots, and each consumed lot can produce its own realized event.

That matters because acquisition date, basis, holding period, FX and tax classification can differ across lots even when the sale itself is one broker transaction.

## Shadow benchmark capital

The engine creates benchmark exposure alongside actual capital deployment. When real lots are sold, shadow benchmark state is reduced proportionally.

This lets benchmark comparison ask a better question than “did my price return beat an index?” It asks what the same capital, deployed at the same times, would have done in the configured benchmark.

## XIRR is rebuilt at each grain

Money-weighted return is not averaged upward. Instrument, group and portfolio XIRR are reconstructed from the dated cashflows relevant to that grain.

The implementation also keeps typed failure states such as invalid input, undefined and non-convergent rather than converting every failed solve into a reassuring `0%`.

## Multi-currency economics

Foreign investments carry local acquisition/market economics and reporting-currency translation. Asset P&L and FX P&L are separated so a profitable INR outcome is not automatically described as asset appreciation.

This distinction becomes particularly important for US holdings, where both historical price causality and FX causality must be preserved.

## Reconciliation changes future state, not source history

If reconstructed quantity or basis disagrees with an independent broker observation, reconciliation can create explicit events and synthetic/adjusted lot state.

The original purchase/sale evidence is not rewritten to make history look cleaner. The discrepancy becomes part of the model. That is slightly less pretty and much more useful.

## A sale that spans three lots

Suppose a sale disposes 120 units while active FIFO inventory contains 50, 40 and 80 units across three acquisition dates.

The engine consumes 50 + 40 + 30. That produces three realized components, each with its own acquisition basis, holding period, FX context and potentially tax classification.

```mermaid
flowchart LR
    SALE["Sell 120"] --> L1["Lot A 50"]
    SALE --> L2["Lot B 40"]
    SALE --> L3["Lot C 30 of 80"]
    L1 --> R1["Realized event A"]
    L2 --> R2["Realized event B"]
    L3 --> R3["Realized event C"]
    L3 --> REM["Residual Lot C 50"]
```

A single aggregated realized-gain row would lose important provenance.

## Holding period is contextual

Holding type is derived using macro/tax rules and acquisition/disposal dates. It is not a universal hard-coded “365 days means long term” rule.

That allows the engine to keep financial policy outside the lot-consumption mechanism.

## Reconciliation can create synthetic state

If observed quantity exceeds reconstructed quantity, the system may need synthetic reconciliation-origin lot state so future valuation/FIFO can proceed from the observed anchor.

Synthetic does not mean fake in the sense of hidden. It means explicitly derived from reconciliation rather than observed as a purchase.

## Performance follows economic cashflows

CAGR answers a time-scaled point-to-point question. XIRR answers a money-weighted dated-cashflow question. Benchmark shadow state answers a capital-deployment comparison. Drawdown answers path risk.

They are complementary measures. The engine does not keep every textbook ratio simply because finance libraries make them easy to compute.

## The engine's output is evidence for other engines

Realized events feed Tax. Valuation/performance feeds Wealth and Gold. Reconciliation events remain available as their own canonical evidence.

That downstream reuse is why Quant ownership must be clear. If Tax rebuilt gains independently, two engines could disagree about the same disposal.

## Go deeper

- [Investment Data Model](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/investment-data-model.md)
- [FIFO & Realized Events](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/fifo-and-realized-events.md)
- [Investment Reconciliation](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/investment-reconciliation.md)
- [Performance & Risk](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/investment-performance-and-risk.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [05 · Financial Model](06-Financial-Model) · **Next:** [07 · Cash Flow & Wealth](08-Cash-Flow-and-Wealth) →
