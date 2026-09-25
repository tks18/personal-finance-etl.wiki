# 08 · Cash Flow & Wealth

Wealth and cash flow are related, but they answer different questions.

```text
Wealth
→ What financial state exists?

Cash Flow
→ What activity explains movement in liquid state?
```

A household can become wealthier while cash falls.

Cash can rise because of borrowing rather than operating surplus.

The platform therefore models both.

---

## Wealth begins with the household ledger

```mermaid
flowchart LR
    OPEN["Opening Balances"] --> LEDGER["Canonical Ledger"]
    INC["Income"] --> LEDGER
    EXP["Expenses"] --> LEDGER
    TR["Transfers"] --> LEDGER
    LEDGER --> BOOK["Book Wealth"]

    INV["Investment Engine"] --> MARKET["Market Overlay"]
    BOOK --> MARKET
    MARKET --> AFTER["After-Tax Wealth"]
```

The sequence is:

```text
book
→ market
→ after-tax
```

not one universal net-worth number.

---

## Book wealth

Book wealth comes from reconstructed household state.

Conceptually:

```text
Opening Balance
+ Income
- Expense
± Transfers
=
Closing Book Balance
```

at the relevant asset grain.

This answers:

> **What does the reconstructed ledger say exists?**

---

## Market wealth

Investment accounting/book state is not enough to describe current economic value.

The investment engine supplies market-valued state.

Conceptually:

```text
Non-Investment Book Assets
+ Investment Market Value
- Liabilities
=
Market Net Worth
```

This answers:

> **What is the current economic value of the household state?**

---

## After-tax wealth

Investment lots can also carry estimated embedded tax.

So:

```text
Market Wealth
- Estimated Embedded Investment Tax
=
After-Tax Wealth
```

This is useful for planning because:

```text
₹1 of market value
≠ necessarily ₹1 of spendable after-tax value
```

But the tax remains estimated until realization.

---

## Wealth can grow for different reasons

Suppose net worth rises by ₹200,000.

That could come from:

```text
new savings
market appreciation
interest / income retained
liability reduction
reclassification
```

Those are economically different.

A wealth chart alone cannot explain them.

That is why household activity and investment market state remain separate upstream.

---

## Cash flow starts with a policy question

What counts as cash?

Not every asset should enter direct cash reconciliation.

`FinancialRules` defines the cash pool.

```mermaid
flowchart LR
    ALL["Asset Universe"] --> RULE["Cash-Pool Policy"]
    RULE --> CASH["Cash Assets"]
    CASH --> OPEN["Opening Cash"]
    CASH --> CLOSE["Closing Cash"]
```

This makes cash a financial definition, not simply "every account with a balance."

---

## Activity classification

Canonical activity can be interpreted as:

```text
Operating
Investing
Financing
Internal Transfer
```

```mermaid
flowchart TB
    TX["Canonical Activity"] --> O["Operating"]
    TX --> I["Investing"]
    TX --> F["Financing"]
    TX --> T["Internal Transfer"]

    O --> MOVE["Calculated Cash Movement"]
    I --> MOVE
    F --> MOVE
    T --> MOVE
```

The classification comes from financial semantics.

A raw source debit does not tell us whether it is an expense, investment purchase, debt repayment, or transfer.

---

## Reconstruct closing cash

At monthly grain:

```text
Calculated Closing Cash
= Opening Cash
+ Operating Cash Flow
+ Investing Cash Flow
+ Financing Cash Flow
+ Transfer Treatment
```

That is the model's explanation of cash movement.

---

## Then challenge the model

The system independently knows/reconstructs actual closing cash-pool state.

So:

```text
Unreconciled Difference
= Actual Closing Cash
- Calculated Closing Cash
```

A non-zero result remains visible.

That is intentional.

---

## Why this is a powerful control

Imagine:

```text
Income   ₹100
Expense   ₹60
```

A simple dashboard might conclude:

```text
Savings = ₹40
```

and implicitly expect cash to rise by ₹40.

But actual cash may rise by only ₹10 because of:

```text
investment funding
debt repayment
missing activity
timing
transfer treatment
```

Direct reconciliation forces the model to explain the other ₹30.

---

## Reconciliation is where finance meets data quality

```mermaid
flowchart LR
    MODEL["Financial Expectation"] --> COMP["Compare"]
    ACTUAL["Independent Observed State"] --> COMP
    COMP --> ZERO{"Difference?"}
    ZERO -->|"0 / explained"| OK["Reconciled"]
    ZERO -->|"non-zero"| INVEST["Investigate Data / Semantics"]
```

A discrepancy can reveal:

```text
missing source activity
incorrect classification
timing mismatch
bad opening state
cash-pool configuration issue
```

This is more useful than simply checking whether code executed successfully.

---

## Transfers are especially dangerous

Suppose:

```text
Savings Account -₹50,000
Broker Account  +₹50,000
```

At household level:

```text
wealth effect from transfer = 0
```

At cash-flow level, the movement may still matter depending on the configured cash pool and activity treatment.

This is why transfers remain their own canonical concept.

---

## Cash flow is not an income statement

A non-cash expense can affect economic expense without moving the cash pool.

An investment purchase can move cash without being household consumption.

A transfer can move cash between accounts without changing wealth.

So:

```text
economic activity
≠ cash movement
≠ wealth movement
```

The platform models those separately.

---

## Savings is contextual too

The simplest relationship is:

```text
Savings = Income - Expense
```

But the project can distinguish questions such as:

```text
economic savings
cash savings
core-spending savings
```

The relevant definition depends on the decision.

That is why metric semantics live upstream of Power BI.

---

## Gold serving contracts

The wealth/cash-flow domain publishes marts such as:

```text
Core_Monthly_Fact
Wealth_Asset_Breakdown
Cashflow_Expense_Breakdown
Cashflow_Income_Breakdown
Cashflow_Efficiency_Analytics
Cashflow_Activity_Summary
```

Different marts use different grains.

For example:

```text
Core_Monthly_Fact
→ Month

Wealth_Asset_Breakdown
→ Month × Asset

Cashflow_Expense_Breakdown
→ Month × Expense Category
```

That keeps one table from trying to be every household-finance view simultaneously.

---

## Wealth becomes planning state

Once household wealth is coherent:

```text
market wealth
after-tax wealth
spending
savings
cash/liquidity
```

can feed:

```text
budget analysis
tax planning
portfolio management
FIRE
```

This is why FIRE appears late in the lineage.

It consumes financial truth.

It does not manufacture it.

---

## The deeper idea

A good financial model should be capable of being wrong **visibly**.

Cash reconciliation is valuable because it creates a test:

```text
Does my explanation of financial activity
actually explain the movement in cash?
```

If not, the model has something to investigate.

That is a much stronger foundation than a dashboard that only summarizes its own inputs.

---

## Go deeper

### Canonical docs

- [Cash Flow & Wealth](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/cashflow-and-wealth.md)
- [Financial Model](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/financial-model.md)
- [Gold Data Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/gold-data-contracts.md)

### Continue the tour

**← [[Tax-Lot Accounting|07-Tax-Lot-Accounting]] · Next → [[FIRE & Monte Carlo|09-FIRE-and-Monte-Carlo]]**
