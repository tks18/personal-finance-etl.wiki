# Financial Model

The architecture exists to protect one thing: **financial meaning**.

The project models a household balance sheet, cash flow, investments, Tax-relevant events, and forward planning. Those domains interact, but they should not collapse into one giant table called `finance_final_final2`.

## The model starts with activities and states

Household finance contains both **flows** and **stocks**.

```text
Flow  = what happened during a period
Stock = what exists at a point in time
```

Examples:

| Flow | State |
| --- | --- |
| salary received | cash balance |
| expense paid | liability balance |
| share purchased | holding quantity |
| loan repayment | remaining liability |
| realized gain | remaining acquisition lots |

Confusing those categories creates bad analytics very quickly.

## Transfers are not income or expense

Moving cash from one owned account to another changes location, not household wealth.

```mermaid
flowchart LR
    A["Bank A"] -->|transfer| B["Broker / Bank B"]
    W["Household wealth"] -. unchanged .-> W2["Household wealth"]
```

That sounds obvious, yet transfer misclassification is one of the easiest ways to inflate both income and expenses while leaving the user wondering why saving rate has developed a personality disorder.

## Book state and market state are different

For investments and assets, the system distinguishes what was **paid / carried** from what the asset is **worth now**.

```text
book basis
    historical acquisition economics

market value
    current valuation economics
```

Performance, Tax, wealth, and reconciliation consume those concepts differently.

## Investments have several grains at once

An investment can be viewed as:

- instrument master;
- purchase/sale event;
- acquisition lot;
- realized disposal event;
- daily holding state;
- valuation state;
- portfolio/group aggregate.

There is no single universal “investment row.”

That is why grain is treated as part of the financial contract.

## Observed vs reconstructed investment state

Broker trades are evidence.

FIFO lots are reconstructed state.

Daily historical holdings can also be reconstructed where direct daily broker holdings are unavailable.

Broker snapshots are independent observations used for reconciliation.

```mermaid
flowchart TD
    T["Trades"] --> R["Reconstructed lots / holdings"]
    M["Market observations"] --> V["Valuation"]
    R --> V
    S["Broker holdings snapshot"] --> C["Reconciliation"]
    R --> C
```

This allows the system to be deterministic without becoming overconfident.

## Currency is a dimension of meaning

A USD equity can have:

- USD transaction value;
- USD current market value;
- INR acquisition basis;
- INR current market value;
- local asset return;
- FX contribution.

Those are not redundant copies of one number.

They answer different financial questions.

## Realized and unrealized are not presentation labels

A disposal changes the economic state of the portfolio.

Realized events preserve which acquisition lots were consumed and what gain/loss was crystallized.

Unrealized state belongs to what remains open.

That distinction later feeds Tax evidence and performance analytics.

## Tax is an evidence interpretation layer

The Tax engine consumes canonical evidence and reconstructed investment realization state.

It produces:

- Tax-relevant events;
- classifications;
- indicative estimates;
- review states.

It does **not** claim to replace statutory filing or professional review.

The distinction between “indicative” and “statutory” is part of the model, not legal fine print added at the end.

## Wealth is broader than investable assets

Household wealth includes more than a securities portfolio.

Conceptually:

```text
assets
+ investment market value
+ cash / other owned value
- liabilities
= net worth
```

Liquidity, investability, and net worth are related but distinct.

A house may be wealth without being an immediately spendable FIRE asset.

## FIRE is a modeled future, not a discovered fact

The current household state is evidence-backed.

A FIRE projection is assumption-backed.

```mermaid
flowchart LR
    CUR["Current wealth / spending / income"] --> RULES["Planning assumptions"]
    RULES --> DET["Deterministic FI metrics"]
    RULES --> MC["Monte Carlo paths"]
    DET --> P["Planning interpretation"]
    MC --> P
```

The model intentionally keeps current-state truth separate from future-state uncertainty.

## The finance model is a chain of authority

A useful hierarchy is:

```text
observed evidence
    ↓
canonical financial facts
    ↓
reconstructed state
    ↓
reconciled state
    ↓
analytical summaries
    ↓
forward scenarios
```

Every lower layer may depend on the layer above it, but it should not rewrite what the upper layer originally observed.

## Why this matters for the rest of the Wiki

The next chapters zoom into three financial engines:

1. investment reconstruction;
2. household cash flow and wealth;
3. Tax + FIRE.

We start with investments because that is where identity, state, time, market observations, reconciliation, and currency all collide at once.

[[Next: Investment Engine →|07-Investment-Engine]]

For the canonical specification, see the [Financial Model docs](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/financial-model.md).
