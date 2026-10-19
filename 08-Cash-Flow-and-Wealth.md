# Cash Flow & Wealth

Investment analytics are exciting.

Household cash flow is where the money actually comes from.

This part of the model answers:

> What did I earn, spend, transfer, own, owe, and accumulate over time?

## Start with transaction meaning

Household transaction evidence is normalized into financial categories such as:

- income;
- expense;
- transfer;
- asset/liability-related activity;
- other classified household flows.

The key is that classification is **economic**, not merely based on sign.

A negative bank transaction can be an expense, an investment contribution, a transfer, or liability repayment depending on context.

## Transfers preserve wealth

A transfer changes location, not total household wealth.

```mermaid
flowchart LR
    CASH["Cash account"] -->|transfer| INV["Investment account"]
    NW1["Net worth before"] -. same economic wealth .-> NW2["Net worth after"]
```

Misclassifying transfers is how dashboards end up proudly reporting impossible savings rates.

## Cash flow is period activity

Monthly/period cash flow is built from flows:

```text
income
- expense
± other classified operating flows
= period cash result
```

The exact analytics may be richer, but the mental model is activity over a period.

## Wealth is point-in-time state

Net worth is a stock measure.

Conceptually:

```text
assets
+ investment market value
+ cash / owned value
- liabilities
= net worth
```

That means net worth should not be summed across months as though it were monthly income.

Grain and additivity matter just as much here as in investments.

## Budgeting compares actual behavior with policy

Budget rules live in financial configuration rather than being hard-coded into presentation logic.

```mermaid
flowchart LR
    ACT["Canonical expense activity"] --> CMP["Budget comparison"]
    RULE["Budget policy"] --> CMP
    CMP --> OUT["Budget analytics"]
```

This keeps “what happened” separate from “what I intended to happen.”

## Liquidity is not the same as wealth

A household can have high net worth and poor liquidity.

The system therefore benefits from distinguishing:

- owned value;
- investable value;
- liquid/near-liquid value;
- liabilities;
- long-horizon assets.

This distinction becomes essential in FIRE planning.

A home may contribute to net worth while not being available to fund next month’s groceries unless the plan explicitly models monetization.

## Wealth connects backward and forward

Wealth is the bridge between historical finance and planning.

```mermaid
flowchart LR
    HIST["Past income / expense / investing"] --> NOW["Current wealth state"]
    NOW --> FI["Deterministic FI metrics"]
    NOW --> SIM["Stochastic FIRE simulation"]
```

The current state is evidence-backed.

The forward projection is assumption-backed.

## Portfolio wealth and household wealth remain distinct

Investment market value is part of household wealth, but the portfolio engine has deeper concepts such as acquisition basis, realized events, FX, and benchmarks that do not all belong in a household net-worth row.

The model links domains without flattening them.

## Why this chapter comes before Tax and FIRE

Tax looks backward at financially relevant evidence.

FIRE looks forward from current wealth and spending.

Both depend on the household model, but they interpret it differently.

The next chapter takes the backward-looking route first.

[[Next: Tax Evidence & Planning →|09-Tax-Evidence-and-Planning]]

For implementation-level household and wealth semantics, see [Cash Flow & Wealth](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/cashflow-and-wealth.md).
