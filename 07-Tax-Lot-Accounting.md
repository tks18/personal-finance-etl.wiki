# 07 · Tax-Lot Accounting

Tax is where transaction history becomes especially sensitive to grain.

Two holdings in the same ISIN can have:

```text
the same market price
the same valuation date
the same instrument
```

and still have different tax treatment because they were acquired at different times.

That is why Personal Finance ETL preserves **lot state**.

---

## Start with one instrument

Suppose I purchase:

```text
Lot A
100 units
01 Jan 2022
₹100/unit

Lot B
100 units
01 Jan 2025
₹150/unit
```

Then sell:

```text
150 units
01 Jul 2026
₹200/unit
```

Under FIFO:

```text
100 units from Lot A
50 units from Lot B
```

are realized.

The remaining inventory is:

```text
50 units from Lot B
```

That history cannot be recovered from an average purchase price alone.

---

## FIFO state transition

```mermaid
flowchart LR
    A["Lot A<br/>100 units · 2022"] --> SALE["Sell 150"]
    B["Lot B<br/>100 units · 2025"] --> SALE
    SALE --> RA["Realized<br/>100 from A"]
    SALE --> RB["Realized<br/>50 from B"]
    SALE --> REM["Remaining<br/>50 from B"]
```

The acquisition dates of the consumed quantities determine their holding history.

---

## The production algorithm

The sale path consumes the oldest active lot first:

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

Notice what the tax-classification call receives:

```text
holding age
tax type
tax subtype
purchase date
sale date
```

The model does not reduce tax to:

```text
days > 365
→ long term
```

because asset and regime context can matter.

---

## Realized gain/loss is lot-specific

For the quantity consumed from one lot:

```text
Realized P&L
= (Sale Price - Purchase Price) × Quantity Sold
```

The production path follows that relationship:

```python
pnl = (
    (price - lot.price) * consumed
    if lot.price > 0
    else 0.0
)
```

The realized state can then carry:

```text
purchase context
sale context
holding classification
gain/loss
tax context
benchmark result
```

---

## Partial disposal preserves state

If only part of a lot is consumed, the remainder stays active.

```mermaid
flowchart LR
    BEFORE["Lot<br/>100 units"] --> SALE["Sell 40"]
    SALE --> REAL["40 realized"]
    SALE --> ACTIVE["60 remain active"]
```

That remaining quantity keeps its original acquisition history.

Its benchmark exposure also needs to remain economically aligned.

---

## Realized vs unrealized tax

These are different states.

### Realized

A disposal actually occurred.

```text
sale
→ realized gain/loss
→ sale-date holding classification
→ realized tax state
```

### Unrealized

No disposal occurred.

The engine asks:

> **If this active lot were realized at the current valuation state, what tax would be estimated under the implemented rules?**

That gives:

```text
tax-if-sold
```

not:

```text
tax already payable
```

---

## After-tax value

For active investment state:

```text
Market Value
- Estimated Tax If Sold
=
After-Tax Value
```

That value can aggregate upward into:

```text
after-tax portfolio value
after-tax household wealth
After-Tax XIRR
FIRE state
```

So lot-level tax affects planning far beyond the tax report itself.

---

## Tax lineage through the platform

```mermaid
flowchart TB
    MASTER["Investment Master<br/>tax type / subtype"] --> LOT["Tax Lot"]
    BUY["Acquisition Date"] --> LOT
    DATE["Sale / Valuation Date"] --> HOLD["Holding Classification"]
    LOT --> HOLD
    RULE["Tax Reference / Rules"] --> HOLD
    HOLD --> TAX["Tax State"]

    TAX --> PERF["After-Tax Performance"]
    TAX --> WEALTH["After-Tax Wealth"]
    WEALTH --> FIRE["FIRE / Planning"]
```

This is why tax methodology belongs upstream of final dashboards.

---

## Financial-year awareness

Tax policy can change over time.

Therefore:

```text
same asset
same holding duration
different regime dates
```

can potentially produce different treatment.

Passing both acquisition and realization/valuation dates into the methodology keeps that possibility explicit.

---

## Losses matter too

Tax-aware analysis should not model only gains.

Loss state can matter for:

```text
short-term capital loss
long-term capital loss
harvesting capacity
net taxable position
```

under the implemented jurisdictional rules.

The current system is built around the Indian tax environment represented by the project's financial/reference configuration.

It is not yet a universal jurisdiction engine.

---

## Reconciliation creates an evidence caveat

Broker reconciliation can create adjustment inventory when historical transactions do not explain current broker quantity.

That adjustment is useful for:

```text
current-state reconciliation
```

but weaker for:

```text
historical acquisition evidence
```

So:

```text
reconciliation lot
≠ observed historical lot
```

This is one of the most important tax caveats in the model.

---

## Tax-aware performance

Pre-tax return can use market terminal value.

After-tax return can use estimated after-tax terminal value.

```mermaid
flowchart LR
    CF["Historical Cash Flows"] --> PRE["Pre-Tax XIRR"]
    MV["Market Terminal Value"] --> PRE

    CF --> POST["After-Tax XIRR"]
    ATV["After-Tax Terminal Value"] --> POST
```

The difference represents estimated embedded tax drag under the implemented liquidation assumptions.

---

## Why lot grain survives into Silver

The deepest persistent investment analytical fact is conceptually:

```text
Date × ISIN × Tax Lot
```

Why not aggregate earlier?

Because at one date, active lots of the same ISIN can still differ in:

```text
acquisition date
holding period
holding classification
cost basis
unrealized gain/loss
estimated tax
benchmark exposure
```

Once those are collapsed, the information is gone.

---

## Tax harvesting

Lot-level state can expose:

```text
realizable gains
realizable losses
short-term state
long-term state
harvesting capacity
```

That is decision support.

The application does not execute trades and does not turn the model into personalized tax advice.

---

## What the tax model knows

It can know:

```text
observed transaction dates
observed quantities/prices
configured tax classifications
implemented holding rules
current valuation state
```

---

## What the tax model cannot know

It cannot know with certainty:

```text
future tax law
future disposal date
future disposal price
missing historical acquisition evidence
future personal tax circumstances outside the model
```

So estimated tax remains an estimate.

---

## The deeper design lesson

Tax accounting is a good example of why the project is built from **state and lineage** rather than only aggregates.

The question is not merely:

> What is my current gain?

It is:

> **Which capital created that gain, when was it acquired, what remains active, what has been realized, and what policy applies to each piece?**

That is a state-machine problem wearing a finance hat.

---

## Go deeper

### Canonical docs

- [Tax Methodology](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/tax-methodology.md)
- [Investment Analytics](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/investment-analytics.md)
- [Financial Rules](https://github.com/tks18/personal-finance-etl/blob/master/docs/configuration/financial-rules.md)

### Continue the tour

**← [[Investment Engine|06-Investment-Engine]] · Next → [[Cash Flow & Wealth|08-Cash-Flow-and-Wealth]]**
