# 06 · Investment Engine

The investment engine reconstructs **economic history**, not just portfolio totals.

It combines:

```text
transactions
market data
broker state
benchmark state
tax policy
time
```

to rebuild what happened to capital.

---

## The investment pipeline

```mermaid
flowchart TB
    MASTER["Investment Master"] --> CAN["Canonical Investment State"]
    BUY["Purchases"] --> CAN
    SELL["Sales"] --> CAN
    MKT["Market Data"] --> CAN
    BM["Benchmark Data"] --> CAN

    CAN --> ISIN["Per-ISIN Processing"]
    ISIN --> FIFO["FIFO Lot State"]
    FIFO --> RECON["Broker Reconciliation"]
    RECON --> SHADOW["Shadow Benchmark"]
    SHADOW --> TAX["Tax-Aware State"]
    TAX --> PERF["Return / Drawdown State"]
    PERF --> HIER["ISIN → Class → Portfolio"]
```

The asset-specific pipelines end before the shared investment methodology begins.

---

## Stocks and mutual funds converge

Stocks and mutual funds can arrive through different source shapes.

But downstream analytics should not care.

```mermaid
flowchart LR
    STOCK["Stock-Specific Pipeline"] --> CAN["Canonical Investment Contracts"]
    MF["Mutual-Fund Pipeline"] --> CAN
    CAN --> ENG["Shared Investment Engine"]
```

The canonical contracts normalize concepts such as:

```text
ISIN
purchase date
purchase quantity
purchase price
sale date
sale quantity
sale price
market price
benchmark identity
tax classification
```

This is one of the key extension seams in the project.

---

## Why processing happens per ISIN

Tax-lot state for one instrument does not require mutable inventory from another.

That makes ISIN a natural isolation boundary.

```mermaid
flowchart TB
    PORT["Canonical Portfolio"] --> A["ISIN A Worker"]
    PORT --> B["ISIN B Worker"]
    PORT --> C["ISIN C Worker"]

    A --> COMB["Combine Analytical State"]
    B --> COMB
    C --> COMB
```

This gives the system:

```text
state isolation
+
parallelism
```

without sharing mutable lot queues across instruments.

---

## Purchases create economic inventory

A purchase is not only:

```text
quantity × price
```

It creates a lot with history.

Conceptually:

```text
TaxLot
├── acquisition date
├── remaining quantity
├── purchase price / cost
├── benchmark quantity
└── benchmark purchase price
```

That lot can remain active for years.

Its acquisition history matters later for both performance and tax.

---

## Sales consume that history

A sale changes the inventory available to every future observation.

The production algorithm therefore uses explicit state:

```python
while rem > 0 and self._active_lots:
    lot = self._active_lots[0]
    consumed = min(rem, lot.qty)

    age_sale = max(
        (sell_date - lot.date).days,
        1,
    )

    holding_type = self.fy_table.get_holding_type(
        age_sale,
        self.tax_type,
        self.tax_subtype,
        lot.date,
        sell_date,
    )
```

This is why FIFO is not forced into a purely vectorized dataframe abstraction.

The state transition is the financial methodology.

---

## Partial disposal matters

Suppose:

```text
Lot A
100 units
```

and I sell:

```text
40 units
```

The lot does not disappear.

It becomes:

```text
60 units remaining
```

The associated shadow benchmark exposure must also be reduced proportionally.

Production logic preserves that relationship:

```python
new_shadow_qty = (
    lot.shadow_qty
    - (lot.shadow_qty * (rem / lot.qty))
    if lot.shadow_qty
    else 0
)
```

One sale therefore changes both real and benchmark inventory.

---

## Broker reconciliation anchors current truth

Historical transaction evidence can be incomplete.

The broker can still report authoritative current quantity.

The engine compares:

```text
reconstructed quantity
vs
broker quantity
```

If the broker reports more than reconstructed history:

```python
if broker_qty > current_units + 1e-8:
    diff = broker_qty - current_units

    self.buy(
        market_date,
        diff,
        0.0,
        0.0,
        benchmark_price,
    )
```

The exact reconciliation mechanism is less important than the principle:

> **Transactions explain history; broker state anchors current truth.**

---

## Reconciliation does not rewrite history

A reconciliation adjustment has a different evidentiary status from an observed purchase.

So:

```text
reconciled current inventory
≠ observed historical acquisition
```

This distinction becomes especially important for tax interpretation.

The system prefers an honest current state with explicit provenance over pretending incomplete history was complete.

---

## Shadow benchmark portfolio

Benchmark comparison follows actual capital deployment.

When real capital is invested:

```text
real lot
+
benchmark-equivalent shadow lot
```

are created from the same economic deployment.

```mermaid
flowchart LR
    CASH["Capital Deployment"] --> REAL["Real Investment Lot"]
    CASH --> SHADOW["Shadow Benchmark Lot"]
    REAL --> RR["Actual Return State"]
    SHADOW --> BR["Benchmark Return State"]
    RR --> ACTIVE["Relative Performance"]
    BR --> ACTIVE
```

This is materially different from placing an unrelated index CAGR beside the investment return.

---

## Why timing matters

Suppose:

```text
₹100,000 invested in 2022
₹100,000 invested in 2026
```

Those capital amounts did not experience the same market history.

The shadow benchmark respects that.

Conceptually:

```text
Shadow Quantity
= Capital Deployed / Benchmark Price at Deployment
```

At a later valuation date:

```text
Benchmark Value
= Shadow Quantity × Current Benchmark Price
```

So benchmark state follows the same capital timing as the real investment.

---

## Performance is cash-flow aware

The numerical XIRR wrapper is tiny:

```python
def calculate_xirr(
    dates: list[date],
    amounts: list[float],
) -> float:
    try:
        result = xirr(dates, amounts)
        return (
            float(result)
            if result is not None
            else float("nan")
        )
    except Exception:
        return float("nan")
```

The hard part is constructing the correct cash-flow series.

---

## Return grain matters

At ISIN grain:

```text
ISIN purchases
ISIN sales
ISIN terminal value
        ↓
ISIN XIRR
```

At portfolio grain:

```text
portfolio external investment flows
portfolio terminal value
        ↓
Portfolio XIRR
```

Therefore:

```text
Portfolio XIRR
≠ average(ISIN XIRR)
```

This is one of the most important analytical rules in the project.

---

## After-tax performance

Active lots contain embedded estimated tax state.

So the engine can replace:

```text
pre-tax terminal market value
```

with:

```text
estimated after-tax terminal value
```

and solve:

```text
After-Tax XIRR
```

That lets tax affect performance and household planning consistently.

---

## Historical path risk

The current serving model also retains Max Drawdown.

Conceptually:

```text
Peak_t       = highest value observed through t
Drawdown_t   = Value_t / Peak_t - 1
Max Drawdown = worst Drawdown_t
```

It describes historical path experience.

It does not predict future loss.

---

## Outperforming Lot Ratio

The current metric name is intentionally descriptive:

```text
Outperforming Lot Ratio
= Active Lots Outperforming Benchmark / Active Lots
```

It replaced the older `Outperformance_Probability` label because the calculation is not a probabilistic forecast.

That rename is a small example of something important:

> **Metric names are part of the analytical contract.**

---

## The engine aggregates hierarchically

```mermaid
flowchart TB
    LOT["Date × ISIN × Lot"] --> ISIN["Date × ISIN"]
    ISIN --> SUB["Date × Subtype"]
    ISIN --> CLASS["Date × Class"]
    ISIN --> TYPE["Date × Instrument Type"]
    ISIN --> SEC["Date × Sector"]
    ISIN --> IND["Date × Industry"]
    ISIN --> PORT["Date × Portfolio"]
```

At each level:

```text
additive values
→ aggregate

weights
→ recompute

XIRR / CAGR / drawdown
→ target-grain methodology
```

This is not merely `group_by()`.

---

## Portfolio management is another view

The monthly portfolio-management mart uses:

```text
Month × ISIN
```

and can combine:

```text
actual allocation
target allocation
allocation drift
rebalance state
```

Target allocation and tolerance come from financial policy.

Market state determines actual allocation.

The engine compares them.

---

## Failure semantics protect completeness

Per-ISIN parallelism does not mean partial success is acceptable.

```text
one ISIN fails
      ↓
investment stage fails
      ↓
run rolls back
      ↓
Control Plane records failure
```

For this financial model:

> **An incomplete portfolio must not look like a successful portfolio.**

---

## What the engine does not claim

It does not claim that:

```text
broker reconciliation recreates missing historical evidence
estimated tax is an observed tax payment
benchmark outperformance predicts future alpha
Max Drawdown predicts future drawdown
XIRR is always defined for every degenerate cash-flow pattern
```

Those boundaries matter as much as the formulas.

---

## The investment engine in one sentence

> **Reconstruct capital history at lot grain, reconcile current state against independent evidence, preserve benchmark timing, and only then aggregate performance upward.**

---

## Go deeper

### Canonical docs

- [Investment Analytics](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/investment-analytics.md)
- [Metrics & Methodology](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/metrics-and-methodology.md)
- [Silver Data Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/silver-data-contracts.md)

### Continue the tour

**← [[Financial Model|05-Financial-Model]] · Next → [[Tax-Lot Accounting|07-Tax-Lot-Accounting]]**
