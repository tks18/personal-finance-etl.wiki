# 05 · Financial Model

The financial model is where source data stops being a collection of transactions and becomes **household state**.

The core idea is simple:

> **Activity, balance state, market value, tax value, and simulated future value are different financial objects.**

Keeping those objects separate is what lets the rest of the platform reconcile correctly.

---

## Start with financial evidence

The system receives evidence such as:

```text
Opening Balances
Income
Expenses
Transfers
Investment Purchases
Investment Sales
Market Prices
Broker State
```

Those inputs answer different questions.

They should not be flattened into one giant transaction table and expected to explain themselves.

---

## The household state machine

```mermaid
flowchart TB
    OPEN["Opening Balances"] --> LEDGER["Canonical Household Ledger"]
    INC["Income"] --> LEDGER
    EXP["Expenses"] --> LEDGER
    TR["Transfers"] --> LEDGER

    LEDGER --> BOOK["Book State"]

    BUY["Investment Purchases"] --> INV["Investment Engine"]
    SELL["Investment Sales"] --> INV
    MKT["Market Data"] --> INV
    BROKER["Broker State"] --> INV

    INV --> MARKET["Market Investment State"]
    INV --> TAX["Tax-Aware Investment State"]

    BOOK --> WEALTH["Household Wealth"]
    MARKET --> WEALTH
    TAX --> WEALTH

    WEALTH --> CASH["Cash-Flow Reconciliation"]
    WEALTH --> FIRE["Planning / FIRE"]
```

This is why the investment engine is not a separate side application.

Its output changes household financial state.

---

## Opening balances are state, not performance

Suppose the system begins observing an account after it already contains ₹500,000.

Treating that ₹500,000 as income would manufacture performance.

Instead:

```text
Opening Balance
→ initializes state
```

Then:

```text
Opening State
+ Canonical Activity
= Reconstructed Book State
```

The distinction matters whenever the available transaction history does not begin at the economic beginning of the asset.

---

## Income is not one homogeneous concept

A source may call something a credit.

The financial model needs more meaning.

Financial policy can distinguish concepts such as:

```text
cash income
non-cash income
active income
dividend income
interest income
```

That matters because:

```text
economic income
≠ necessarily cash received
```

Different downstream questions use different income semantics.

---

## Expenses have the same problem

Expense policy can distinguish:

```text
cash
non-cash
core
non-core
```

Why?

Because these questions are not identical:

```text
How much did I economically spend?
How much cash left?
What is sustainable household spending?
What expense base should FIRE use?
```

A single undifferentiated expense number cannot safely answer all four.

---

## Transfers are internal movement

A transfer can look like:

```text
Asset A  -₹100,000
Asset B  +₹100,000
```

but household wealth has not changed merely because money moved between accounts.

```mermaid
flowchart LR
    A["Asset A<br/>-₹100,000"] --> T["Internal Transfer"]
    T --> B["Asset B<br/>+₹100,000"]
    T -. "Household wealth effect = 0" .-> W["Total Wealth"]
```

So:

```text
transfer
≠ income

transfer
≠ expense
```

That semantic distinction is essential for both wealth and cash-flow modelling.

---

## Book state comes first

The household ledger reconstructs accounting/book state from canonical activity.

Conceptually:

```text
Opening Balance
+ Income
- Expense
± Transfers
=
Closing Book Balance
```

The real implementation retains asset identity and activity semantics rather than relying on one universal equation.

The point is the lineage:

```text
activity
→ reconstructed balance
```

---

## Market state is a different layer

For a bank account:

```text
book value
≈ economic value
```

For an investment:

```text
book / transaction state
≠ current market value
```

So investment market state overlays the household ledger.

```mermaid
flowchart LR
    BOOK["Book Wealth<br/>ledger state"] --> MARKET["Market Wealth<br/>market overlay"]
    MARKET --> AFTER["After-Tax Wealth<br/>estimated embedded tax"]
```

These are three related but different financial states.

---

## Book wealth

Answers:

> **What does the reconstructed financial ledger say I own?**

Useful for:

```text
cash
deposits
liabilities
book-valued assets
```

---

## Market wealth

Answers:

> **What is the current economic value of that state?**

Investment positions are marked using market observations.

This is where portfolio market state enters household wealth.

---

## After-tax wealth

Answers a different question:

> **What economic value remains after estimated embedded investment tax under the implemented liquidation assumptions?**

That value is modelled.

The tax has not necessarily been realized or paid.

So:

```text
market wealth
≠ after-tax wealth
```

---

## The model preserves epistemic status

One of the most useful ways to understand the platform is by asking **how a value became known**.

| State | Example |
| --- | --- |
| Observed | Broker quantity, market price |
| Canonicalized | Standardized income transaction |
| Reconstructed | Book balance, FIFO lot inventory |
| Derived | XIRR, savings rate |
| Reconciled | Position adjusted to authoritative broker state |
| Estimated | Tax if sold |
| Modelled | FI target |
| Simulated | P50 months to FI |

A simulated value should not acquire the same status as an observed broker quantity simply because both eventually appear in a dashboard.

---

## FinancialRules supplies policy

The financial model combines evidence with policy.

```mermaid
flowchart LR
    DATA["Canonical Evidence"] --> MODEL["Financial Model"]
    RULES["FinancialRules"] --> MODEL
    MODEL --> STATE["Financial State"]
```

Policy can define:

```text
income semantics
expense semantics
cash pools
core spending
asset classifications
target allocations
tax assumptions
FIRE assumptions
```

The engine executes that policy.

It should not hide it.

---

## The model is intentionally connected

The domains are not isolated.

```text
investment market state
      ↓
market wealth

investment tax state
      ↓
after-tax wealth

household spending
      ↓
FIRE requirement

household savings
      ↓
future contribution path
```

That is the main reason one canonical financial model matters.

Otherwise each analytical surface can quietly invent a different version of "current financial state."

---

## Grain matters here too

The household model operates across several grains:

```text
transaction
asset
month × asset
month
```

The investment model adds:

```text
date × ISIN × lot
date × ISIN
date × portfolio
```

A number is not fully defined until its grain is understood.

That becomes especially important for returns, balances, and rates.

---

## The financial model in one picture

```mermaid
flowchart TB
    EVID["Evidence"] --> CAN["Canonical Activity"]
    CAN --> BOOK["Book State"]

    EVID --> INV["Investment State"]
    INV --> MKT["Market State"]
    INV --> TAX["Tax State"]

    BOOK --> W["Household Wealth"]
    MKT --> W
    TAX --> W

    W --> REC["Reconciliation"]
    W --> PLAN["Planning"]

    REC --> DEC["Decision Support"]
    PLAN --> DEC
```

Everything downstream depends on the quality of those upstream semantics.

---

## What this model deliberately avoids

It does not assume:

```text
every credit is income
every debit is expense
every asset is cash
every investment value is book value
every market value is spendable after tax
every forecast is observed truth
```

Those shortcuts make simple dashboards easy.

They make a connected financial system unreliable.

---

## The deeper idea

The project does not start from metrics.

It starts from **financial state**.

Once the state is coherent:

```text
cash flow
wealth
portfolio analytics
tax
FIRE
```

become different views over the same financial reality.

That is the foundation for the next chapters.

---

## Go deeper

### Canonical docs

- [Financial Model](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/financial-model.md)
- [Data Model](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/data-model.md)
- [Financial Rules](https://github.com/tks18/personal-finance-etl/blob/master/docs/configuration/financial-rules.md)

### Continue the tour

**← [[Inside the Control Plane|04-Inside-the-Control-Plane]] · Next → [[Investment Engine|06-Investment-Engine]]**
