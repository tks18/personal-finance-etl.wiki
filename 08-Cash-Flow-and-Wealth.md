# 08 · Cash Flow & Wealth

Investment analytics explain one part of financial life. Household finance needs a different model: money enters, leaves, moves between accounts, accumulates into assets, funds liabilities, and eventually meets market-valued investment state in net worth.

## The household ledger reconstructs movement

Opening balances, income, expenses, and transfers are transformed into a ledger that can explain how balances evolve through time.

```mermaid
flowchart LR
    O["Opening balances"] --> L["Ledger"]
    I["Income"] --> L
    E["Expenses"] --> L
    T["Transfers"] --> L
    L --> C["Calculated closing state"]
```

The ledger is not merely a transaction list. It is a state transition model.

## Transfers move liquidity without creating household P&L

Internal transfers can be large and frequent. Counting them as income/expense would inflate both sides of household activity and distort savings rates.

The model therefore preserves the movement while preventing it from manufacturing economic gain or loss.

## Cash reconciliation challenges the ledger

Calculated cash can be compared with observed cash state.

```text
Opening Cash
+ Income
- Expenses
± Investing / Financing movement
± Transfer treatment
= Calculated Closing Cash
```

Any residual becomes a diagnostic signal. A reconciliation difference can indicate missing evidence, classification issues, opening-balance problems, or timing mismatches.

The goal is not to force the residual to zero through creative arithmetic. The goal is to make the disagreement visible.

## Book wealth and market wealth meet late

Household assets/liabilities can be represented through book-oriented state. Investments contribute market-valued state from Quant.

```mermaid
flowchart TD
    BOOK["Household assets / liabilities"] --> NW["Net worth"]
    CASH["Cash state"] --> NW
    INV["Investment market value"] --> NW
    NW --> AT["After-tax wealth"]
    TAX["Tax exposure"] --> AT
```

This late join keeps responsibilities clean. Household code does not need to become a market-pricing engine.

## Wealth growth has more than one driver

Closing wealth can increase because new money was saved or because existing assets changed in value.

```mermaid
flowchart LR
    OPEN["Opening wealth"] --> CLOSE["Closing wealth"]
    SAVE["Net savings"] --> CLOSE
    ORG["Organic / market growth"] --> CLOSE
```

Separating those drivers prevents a strong market month from being mistaken for improved savings behavior, or vice versa.

## Liquidity is not the same as wealth

A household can have high net worth and weak near-term liquidity. Cash pools and liquid assets therefore support different planning metrics from total wealth.

That distinction feeds emergency-fund coverage, runway, and FIRE stress analysis.

## After-tax wealth is another lens, not a replacement

Market value answers what assets are worth before modeled disposal taxes. After-tax wealth asks what may remain after tax exposure under the application's methodology.

Both are useful. Replacing one with the other would hide information.

## The household model becomes the launchpad for FIRE

By the time FIRE runs, the system has already done the unglamorous work:

- classify household flows;
- reconstruct balances;
- value investments;
- reconcile state;
- estimate relevant tax exposure;
- calculate trailing savings/spending.

Only then does long-horizon planning begin.

> Monte Carlo is downstream of bookkeeping for a reason. Garbage in, Monte Carlo out is still garbage; it just has percentiles now.

## Go deeper

- [Cash Flow and Wealth](../docs/finance/cashflow-and-wealth.md)
- [Metrics and Methodology](../docs/finance/metrics-and-methodology.md)

## Continue

← **Previous:** [07 · Investment Engine](07-Investment-Engine)  
**Next:** [09 · Tax Evidence & Planning](09-Tax-Evidence-and-Planning) →
