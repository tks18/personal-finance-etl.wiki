# 05 · Financial Model

The pipeline becomes financially useful only after source activity acquires **financial meaning**.

A raw row is evidence.

It is not automatically income, expense, wealth, performance or tax state.

---

## Start with evidence

The model receives different kinds of evidence:

```text
transactions
opening balances
asset masters
broker positions
market prices
reference mappings
```

Then it asks what those observations mean inside one connected household model.

---

## The household state machine

At a high level:

```mermaid
flowchart LR
    O["Opening State"] --> A["Financial Activity"]
    A --> B["Book State"]
    B --> M["Market State"]
    M --> T["After-Tax State"]
    T --> P["Planning State"]
```

Each transition introduces additional interpretation.

That is why the project preserves the distinction between what was observed and what was derived.

---

## Opening balances are state, not performance

An opening balance tells the system where the household starts.

It should not masquerade as income merely because wealth exists at the beginning of the period.

This sounds obvious until a data model forgets it.

---

## Income and expenses are not homogeneous

The household model distinguishes financial roles.

Income may include concepts such as:

```text
active income
dividends
interest
non-cash income
```

Expenses can similarly have different planning significance.

For example, core expenses matter differently from discretionary spending when estimating emergency funds or FIRE needs.

Those classifications come from explicit financial policy rather than dashboard labels.

---

## Transfers are internal movement

Moving money between my own accounts is not income and not consumption.

That means:

```text
transfer
≠
economic gain
≠
economic expense
```

Getting this wrong can distort both cash flow and wealth.

---

## Book wealth and market wealth answer different questions

### Book wealth

What does the reconstructed financial ledger imply?

### Market wealth

What are market-sensitive assets worth using current valuation state?

Those can differ without either being wrong.

They are different views of the household.

---

## After-tax wealth is another layer

Liquidating an appreciated portfolio may create tax consequences.

So the model can also ask:

> **What would this wealth look like after the modelled tax impact of liquidation?**

That is planning state.

It is not the same thing as current market value and it is not a final tax-return liability.

---

## The model preserves epistemic status

One of the most important ideas in the project is:

```text
Observed
≠
Reconstructed
≠
Modelled
≠
Simulated
```

Examples:

```text
broker position
→ observed/current reconciliation anchor

FIFO lot
→ reconstructed

tax-if-sold
→ modelled

Monte Carlo percentile
→ simulated
```

Putting all four in one database does not make them equally certain.

---

## FinancialRules supplies policy

The model needs explicit answers to questions such as:

```text
Which categories are active income?
Which expenses are core?
Which accounts form the cash pool?
What allocation am I targeting?
What assumptions does FIRE use?
```

Those are policy choices.

They should be inspectable and versioned rather than hidden inside calculations.

---

## Grain matters here too

A monthly household measure, an individual transaction, an ISIN position and a tax lot are different grains.

The project keeps those distinctions explicit because:

> **A financially correct formula can still become wrong when aggregated at the wrong grain.**

That principle becomes especially important in the Investment Engine.

---

## What this model deliberately avoids

It does not attempt to become:

```text
a general accounting ERP
a statutory tax-return engine
a universal financial ontology
```

The model exists to support the household and investment decisions the application actually serves.

---

## Go deeper

### Canonical docs

- [Financial Model](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/financial-model.md)
- [Cash Flow & Wealth](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/cashflow-and-wealth.md)
- [Financial Rules](https://github.com/tks18/personal-finance-etl/blob/master/docs/configuration/financial-rules.md)

### Continue the tour

[[06-Investment-Engine|06 · Investment Engine →]]

[[04-Operational-Truth|← 04 · Operational Truth]]
