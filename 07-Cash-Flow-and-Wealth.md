# 07 · Cash Flow & Wealth

Investment analytics answers only part of the personal-finance question.

The household model also needs to explain:

```text
Where did cash come from?
Where did it go?
What remains?
What do I own?
What is that state worth?
```

---

## Wealth begins with a ledger

The household state starts from:

```text
opening balances
+
income
-
expenses
± transfers
```

That creates book state before market-sensitive valuation is layered on top.

---

## Book, market and after-tax wealth

These are deliberately different views.

```text
Book Wealth
→ reconstructed financial ledger

Market Wealth
→ book state + current market valuation

After-Tax Wealth
→ market state adjusted for modelled liquidation tax
```

One does not replace the others.

Each answers a different question.

---

## Wealth can grow for different reasons

An increase in net worth can come from:

```text
earned income
saving
investment contributions
market appreciation
asset revaluation
```

Those are economically different.

A useful wealth model should not flatten all growth into one anonymous delta.

---

## Cash flow begins with policy

Cash-flow analysis depends on deciding which accounts and activities belong to the operating cash model.

For example:

```text
cash pools
working-capital conduits
investing activity
financing activity
non-cash P&L
```

Those classifications are explicit policy.

That is why cash flow is more than:

```text
income - expenses
```

---

## Reconstruct closing cash

Once the activity semantics are defined, the model can reconstruct:

```text
opening cash
+
cash income
-
cash expenses
± relevant transfers/activity
=
modelled closing cash
```

Then something powerful happens.

The model can be challenged.

---

## Reconciliation turns finance into data quality

Compare:

```text
modelled closing cash
```

with:

```text
observed closing cash
```

If they disagree, the difference is useful information.

It can point toward:

```text
missing transaction
misclassification
transfer treatment
wrong opening state
source gap
```

This is the same philosophy used in investment reconciliation.

Financial identities become quality controls.

---

## Transfers are dangerous

A transfer can look like income on one account and an expense on another if the model ignores ownership.

That can inflate both sides of the household story while leaving total wealth unchanged.

So the application distinguishes:

```text
economic activity
from
movement inside the household
```

That distinction is essential for meaningful cash-flow analysis.

---

## Wealth becomes planning state

Once the household has coherent:

```text
income
expenses
cash
investments
wealth
```

the system can ask forward-looking questions.

That is the bridge into FIRE.

Planning is therefore downstream of reconstructed financial state rather than an isolated calculator with manually entered assumptions.

---

## The deeper idea

> **A household model becomes much more trustworthy when accounting identities double as reconciliation tests.**

The same financial logic that produces an answer can also help reveal when the answer does not reconcile.

---

## Go deeper

### Canonical docs

- [Cash Flow & Wealth](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/cashflow-and-wealth.md)
- [Financial Model](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/financial-model.md)
- [Gold Data Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/gold-data-contracts.md)

### Continue the tour

[[08 · FIRE & Planning →|08-FIRE-and-Planning]]

[[← 06 · Investment Engine|06-Investment-Engine]]
