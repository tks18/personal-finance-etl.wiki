# 05 · Financial Model

The financial model is the semantic center of the project. It separates transactions from balances, observed evidence from reconstructed state, book value from market value, and economic return from currency translation.

## Household state

Household finance begins with opening balances, income, expenses, and transfers. Transfers remain separate because moving money between two owned accounts is not income or expense simply because two ledger rows exist.

```mermaid
flowchart LR
    O["Opening balances"] --> L["Household ledger"]
    I["Income"] --> L
    E["Expenses"] --> L
    T["Transfers"] --> L
    L --> B["Book-state balances"]
```

## Investment state

Investment finance has its own canonical evidence: investment master, purchases, sales, market observations, benchmark observations, macro parameters, and FX observations.

From that evidence the system derives holdings, lots, realized events, reconciliation events, performance, and tax exposure. Those are not all the same kind of fact, and the model keeps their lineage distinct.

## Book, market and after-tax wealth

```mermaid
flowchart LR
    BOOK["Household book state"] --> MARKET["Market wealth"]
    INV["Investment valuation"] --> MARKET
    MARKET --> AFTER["After-tax wealth"]
    TAX["Tax exposure"] --> AFTER
    AFTER --> PLAN["Planning / FIRE"]
```

This layering prevents a market movement from masquerading as household cashflow and prevents tax exposure from disappearing merely because the broker reports gross market value.

## Observed, reconstructed, reconciled

These words have precise roles:

- **Observed**: supplied by an external/source system.
- **Reconstructed**: derived from evidence because direct state is unavailable or incomplete.
- **Reconciled**: reconstructed state adjusted or explained against an independent observation.
- **Estimated**: model-derived amount such as indicative tax or stochastic planning output.

A reconstructed holding does not become broker-certified because a dataframe contains it. Naming epistemic state is part of financial correctness.

## Grain is financial meaning

A row only makes sense with its grain. Month, Date × ISIN, Sale × Lot, Date × Currency, and Financial Year × Tax Head answer different questions.

Many bad financial metrics are mathematically correct formulas evaluated over the wrong grain. The contract registry and reference docs make grain explicit to reduce that risk.

## The model separates flows and stocks

Income, expense and transfer are flows. Balances and holdings are stocks. Market value is a valuation of a stock. Realized gain is an event created when stock is disposed. Tax exposure is an interpretation of financial events/state.

Mixing those categories is one of the fastest ways to build a dashboard that looks plausible and cannot reconcile.

## Transfers are deliberately boring

A transfer can create two cash-account movements without creating income or expense for the household. Treating transfers separately prevents internal movement from inflating both sides of the P&L story.

The same principle appears elsewhere: classification should reflect economic meaning, not merely row mechanics.

## Investment state has multiple clocks

An investment can have:

- transaction date,
- acquisition-lot date,
- market observation date,
- valuation date,
- FX observation date,
- disposal date,
- tax financial year.

Those dates are related but not interchangeable. Temporal causality rules, especially in US market reconstruction, exist because using the wrong clock can leak future information backward.

## Currency adds another dimension of meaning

For foreign assets, the model can ask two separate questions:

1. Did the asset appreciate in its local currency?
2. Did the reporting currency move in my favor?

The combined INR result is economically useful, but decomposing it prevents FX movement from being mislabeled as investment skill.

## Tax and planning are consumers, not alternate ledgers

Tax consumes canonical ledger and Quant evidence. FIRE consumes wealth/planning state. Neither subsystem gets to redefine the underlying transaction history merely because it needs a different presentation.

That keeps the financial model centered on one canonical state with multiple interpretations downstream.

## Go deeper

- [Financial Model](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/financial-model.md)
- [Data Model](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/data-model.md)
- [Metrics & Methodology](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/metrics-and-methodology.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [13 · Evidence, Identity & Reconciliation](05-Evidence-Identity-and-Reconciliation) · **Next:** [06 · Investment Engine](07-Investment-Engine) →
