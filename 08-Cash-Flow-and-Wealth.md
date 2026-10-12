# 07 · Cash Flow & Wealth

Household wealth is not just the sum of account balances. The system separates cash movement, book-state accounting, market valuation, tax exposure, and organic versus savings-driven growth so the wealth story remains explainable.

## Cash movement

Income, expense and transfer classifications drive the household ledger. Configured cash pools anchor actual cash state, allowing the system to reconcile calculated movement against closing cash.

```mermaid
flowchart TD
    OPEN["Opening cash"] --> CALC["Calculated closing cash"]
    OP["Operating activity"] --> CALC
    INV["Investing activity"] --> CALC
    FIN["Financing activity"] --> CALC
    TR["Transfer treatment"] --> CALC
    ACT["Actual closing cash"] --> GAP["Unreconciled difference"]
    CALC --> GAP
```

A non-zero gap is kept visible. A prettier dashboard is not a valid reconciliation method.

## Book state versus market state

Household ledger activity reconstructs book-state balances. Investment analytics inject current market state later. This separation prevents unrealized market movements from being mistaken for cash income or household savings.

## Savings and organic growth

The model distinguishes wealth added by saving from wealth created by market/economic movement. That distinction is important for evaluating behavior versus asset performance.

A month with strong portfolio appreciation and poor savings should not be narrated the same way as a month with disciplined savings and flat markets.

## Liquidity and runway

Liquidity metrics use configured cash pools and trailing spending behavior. They are decision metrics, not merely account balances: how long can the current liquid state support the household under different assumptions?

## Wealth is downstream of multiple authorities

```mermaid
flowchart LR
    HH["Household ledger"] --> W["Wealth state"]
    Q["Investment Quant"] --> W
    T["Tax evidence"] --> W
    R["FinancialRules"] --> W
    W --> G["Gold wealth / cashflow / planning marts"]
```

This is why the project is one connected system rather than separate “budget” and “portfolio” applications.

## A month can look good for the wrong reason

Imagine net worth rises sharply because markets rally while household spending exceeds income. A single “wealth change” number hides two very different stories.

The model therefore separates savings-driven growth from organic/market growth where possible. Behavioral cashflow and investment performance can then be evaluated independently before being recombined into total wealth.

## Cash and non-cash economics

Not every expense or income classification necessarily changes cash in the same way. FinancialRules can identify cash pools and non-cash semantics so cashflow reconciliation reflects the actual movement of liquid accounts.

## Closing cash is an independent challenge

Calculated cash is useful. Actual closing cash is more useful when it can challenge the calculation.

If the two disagree, the system exposes the difference rather than silently forcing balance. That turns cashflow reporting into a control mechanism instead of a categorization report.

## Wealth feeds planning only after valuation

Book-state household balances are not enough for planning when investments have market values and tax exposure. Wealth therefore integrates Quant market state before FIRE consumes the result.

This ordering keeps planning connected to economic state rather than ledger cost alone.

## Decision outputs

The Gold layer can present monthly core facts, asset breakdowns, income/expense breakdowns, efficiency/activity measures, budget variance and FIRE analytics. Those are different views over the same reconciled household/investment model.

## Go deeper

- [Cashflow & Wealth](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/cashflow-and-wealth.md)
- [Metrics & Methodology](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/metrics-and-methodology.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [06 · Investment Engine](07-Investment-Engine) · **Next:** [14 · Tax Evidence & Planning](09-Tax-Evidence-and-Planning) →
