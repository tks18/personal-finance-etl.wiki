# Tax Evidence & Planning

Tax is where financial evidence meets policy and where overconfidence becomes expensive.

The project therefore treats Tax output as **evidence-driven assistance**, not a statutory oracle.

## Tax starts from canonical evidence

The Tax engine consumes Tax-relevant activity from multiple financial domains.

Examples include:

- household ledger activity;
- Tax credits / relevant records;
- realized investment disposal events.

The important design choice is that investment Tax evidence comes from the **canonical realized-event reconstruction**, not from re-deriving gains independently inside the Tax layer.

```mermaid
flowchart LR
    LED["Household canonical facts"] --> TE["TaxEvent normalization"]
    CR["Tax credit evidence"] --> TE
    REAL["FIFO realized events"] --> TE
    TE --> CLASS["Classification / estimation"]
    CLASS --> GOLD["Tax Gold summaries"]
```

## One realized investment event should not become two Tax events

When multiple source surfaces describe related investment activity, the Tax model protects against double counting.

That is why ownership matters:

```text
Quant / investment domain
    owns realized investment economics

Tax domain
    interprets realized events for Tax purposes
```

Tax should not quietly rebuild FIFO because it prefers a slightly different answer.

## Classification can be confident or review-required

Not all evidence deserves an automatic final classification.

The model can distinguish states such as:

```text
READY
CHECK_REQUIRED
```

This is a healthy fail-closed pattern.

When evidence is uncertain, the system should surface that uncertainty instead of inventing certainty because dashboards dislike amber cells.

## Reconciliation uncertainty can flow into Tax

Suppose a historical holding gap required a reconciliation lot with incomplete acquisition basis.

A future sale consuming that lot may not have fully reliable realized-gain basis.

The Tax layer should preserve that lineage/uncertainty.

```mermaid
flowchart LR
    GAP["Missing historical basis"] --> REC["Reconciliation lot"]
    REC --> SALE["Future FIFO sale"]
    SALE --> TE["TaxEvent"]
    TE --> REVIEW["Review / uncertainty semantics"]
```

That is much better than pretending zero basis was a factual acquisition price.

## Indicative estimate ≠ statutory liability

The system can apply configured Tax methodology to produce useful planning estimates.

Those outputs are useful for:

- understanding exposure;
- preparing evidence;
- spotting categories requiring review;
- year-level planning.

They are not positioned as a substitute for statutory filing, jurisdiction-specific interpretation, or professional review.

The wording matters because the model boundary matters.

## Tax Gold is presentation, not Tax authority

Gold tables summarize Tax state for analysis.

The financial meaning should already exist upstream.

```mermaid
flowchart LR
    E["TaxEvents"] --> M["Tax methodology"]
    M --> G["Gold summaries"]
    G --> BI["Analytics / review"]
```

That keeps BI-friendly shapes from becoming a secret second Tax engine.

## Tax closes the backward-looking story

At this point the system has moved from evidence to historical financial interpretation:

```text
transactions / trades
    ↓
canonical facts
    ↓
reconstructed realized state
    ↓
Tax evidence
    ↓
indicative Tax interpretation
```

Now the direction changes.

Instead of asking “what happened?”, the next chapter asks:

> **Given current wealth and configured assumptions, what kinds of futures are plausible?**

[[Next: FIRE & Planning →|10-FIRE-and-Planning]]

For exact methodology and caveats, see the [Tax methodology specification](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/tax-methodology.md).
