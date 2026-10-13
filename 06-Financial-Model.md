# 06 · Financial Model

The financial model is where source vocabulary becomes economic meaning. It decides what counts as income, expense, transfer, asset, liability, investment evidence, realized gain, tax evidence, and planning state. Those distinctions are more important than any individual formula because every downstream metric inherits them.

## A hierarchy of financial state

```mermaid
flowchart TD
    E["Observed evidence"] --> C["Canonical facts"]
    C --> R["Reconstructed state"]
    R --> X["Reconciled state"]
    X --> A["Analytics / estimates"]
    A --> P["Presentation"]
```

Moving downward adds interpretation. It does not retroactively turn derived state into observed evidence.

## Household transactions need semantic classification

A bank or ledger row is not automatically income or expense. FinancialRules map categories and subcategories into semantic flags used by the household model.

A transfer is the classic example. Moving ₹10,000 between two owned accounts changes account balances but does not create household profit or loss.

```mermaid
flowchart LR
    A["Account A -10k"] --> T["Internal transfer"] --> B["Account B +10k"]
    T -. "household income/expense = 0" .-> Z["No P&L creation"]
```

If transfers are misclassified, savings rate, spending, cash flow, and wealth movement all become misleading together.

## Book state and market state answer different questions

Household accounting can reconstruct book balances and cumulative movement. Investments additionally require market valuation.

```mermaid
flowchart TD
    BOOK["Book / ledger state"] --> NW["Net worth"]
    MKT["Investment market state"] --> NW
    TAX["Tax exposure"] --> AFTER["After-tax wealth"]
    NW --> AFTER
```

The system therefore lets household and investment models meet late. The household ledger does not need to understand FIFO lots, and Quant does not need to own ordinary salary or rent classification.

## Realized and unrealized are different economic states

An unsold holding can appreciate. That creates unrealized gain. A disposal consumes acquisition basis and creates realized gain/loss.

Tax and performance need this distinction because realized events have transaction chronology and lot lineage that a snapshot market gain does not.

## Local currency and reporting currency are both legitimate views

Foreign investments introduce another duality. The asset can gain in local currency while the INR result is reduced by currency movement, or vice versa.

The model preserves local and reporting-currency values so FX does not become an unexplained residue inside total return.

## Grain is part of the meaning

Consider “12% return.” That number is incomplete without knowing whether it describes:

- a lot;
- an instrument;
- a portfolio group;
- the whole portfolio;
- a calendar period;
- a money-weighted cash-flow history.

The same is true for income, tax, market value, and wealth. Grain is therefore a financial contract, not merely a database-design detail.

## Zero, null, undefined, and invalid are not synonyms

A mature financial model needs to preserve the difference between:

```text
0        → a valid measured zero
null     → no value is available / applicable
undefined→ the metric has no mathematical meaning for these inputs
invalid  → inputs violate the calculation contract
```

Typed XIRR states already make this explicit. The broader methodology follows the same principle even where representation differs.

## The model is intentionally not universal

FinancialRules are designed around the actual household and investment environment the application supports. The goal is not to encode every possible accounting taxonomy or tax jurisdiction.

That constraint is useful. It keeps semantics concrete enough to validate and reason about.

## From model to engines

The next chapters apply this vocabulary to the two major financial branches:

```mermaid
flowchart LR
    MODEL["Canonical financial model"] --> INV["Investment Engine"]
    MODEL --> HH["Cash Flow & Wealth"]
    INV --> TAX["Tax"]
    INV --> HH
    TAX --> HH
    HH --> FIRE["FIRE"]
```

The branches meet again only after each has done the work it uniquely owns.

## Go deeper

- [Financial Model](../docs/finance/financial-model.md)
- [Data Model](../docs/architecture/data-model.md)
- [Metrics and Methodology](../docs/finance/metrics-and-methodology.md)

## Continue

← **Previous:** [05 · Evidence, Identity & Reconciliation](05-Evidence-Identity-and-Reconciliation)  
**Next:** [07 · Investment Engine](07-Investment-Engine) →
