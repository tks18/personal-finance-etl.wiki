# Investment Engine

The investment engine answers a deceptively simple question:

> **Given incomplete real-world evidence, what portfolio state can I reconstruct honestly?**

The answer involves market history, FIFO lots, reconciliation, performance, benchmarks, and FX.

## Step 1: canonical trade evidence

The engine begins with normalized purchases and sales.

Source-specific broker formats have already been removed from the problem.

What remains is financial evidence with stable meaning:

```text
instrument
transaction date
quantity
price / value
currency
fees / related fields where available
identity
```

## Step 2: daily historical holdings may need reconstruction

For some sources, reliable daily holdings snapshots do not exist.

The system reconstructs a daily holding spine from transaction history.

That is not the same as canonical Tax-lot FIFO.

The daily spine exists to answer:

> How much of this instrument should have been held on this valuation date?

```mermaid
flowchart LR
    TX["Purchases / sales"] --> SPINE["Daily holding reconstruction"]
    SPINE --> DATE["Holding per valuation date"]
    DATE --> VAL["Join market observations"]
```

## Step 3: valuation must not see the future

Historical valuation uses observations available **on or before** the valuation date.

A future price cannot leak backward just because it is the nearest known observation.

The selected observation also carries its source date long enough to enforce a staleness policy.

```mermaid
flowchart LR
    D["Valuation date"] --> ASOF["Backward as-of join"]
    P["Price observations"] --> ASOF
    ASOF --> AGE["Observation age"]
    AGE -->|fresh enough| USE["Use price"]
    AGE -->|too stale| INVALID["Invalid / unavailable valuation"]
```

This is temporal causality disguised as data engineering.

## Step 4: canonical FIFO reconstructs economic lineage

The portfolio lot engine has a different job.

Purchases create acquisition lots.

Sales consume the oldest eligible lots first.

```mermaid
flowchart TD
    P1["Purchase lot 1"] --> Q["Open lot queue"]
    P2["Purchase lot 2"] --> Q
    S["Sale"] --> Q
    Q --> C1["Consume oldest quantity"]
    C1 --> R["Realized event"]
    Q --> REM["Remaining open lots"]
```

The realized-event grain preserves **sale × consumed lot** lineage.

That makes holding period, acquisition basis, and Tax interpretation explainable later.

## Step 5: realized state is deterministic, but evidence can still be incomplete

Given the same canonical transactions and rules, FIFO reconstruction should produce the same lots and realized events.

But deterministic does not mean complete.

Corporate actions, missing historical data, or unsupported source events can still create disagreement with later broker holdings.

That is why reconciliation follows FIFO rather than pretending FIFO is omniscient.

## Step 6: reconciliation adjusts state explicitly

A quantity shortfall or excess becomes a reconciliation event.

The engine can add/remove or proportionally adjust basis according to the supported reconciliation semantics.

```mermaid
flowchart LR
    R["Reconstructed holding"] --> CMP["Compare"]
    B["Broker observed holding"] --> CMP
    CMP --> EVT["Reconciliation event"]
    EVT --> LOT["Adjust canonical lot state"]
```

The correction is explicit so future sales can consume the corrected state consistently.

## Step 7: performance needs cash-flow-aware math

Simple price return is not enough once capital moves in and out.

The project uses metrics such as:

- XIRR;
- CAGR where valid;
- drawdown;
- benchmark comparisons;
- portfolio/group recomputation.

Portfolio XIRR is **recomputed from portfolio cash flows**.

It is not a weighted average of instrument XIRRs, because mathematics has already suffered enough. 😄

## Step 8: benchmark shadow economics

A benchmark comparison should answer:

> What would the same capital timing have done in the benchmark?

That requires shadow benchmark cash-flow/state logic, not simply comparing two price charts with unrelated contribution timing.

## Step 9: local return and FX return are different effects

For foreign investments:

```text
local asset performance
+
FX movement
≈
base/reporting-currency outcome
```

The engine therefore keeps local and INR/base semantics separate.

A missing foreign FX rate cannot safely become `1.0`.

```mermaid
flowchart LR
    USD["Local USD asset state"] --> FX["FX conversion"]
    FX --> INR["INR/base state"]
    USD --> LR["Local return"]
    INR --> BR["Base-currency return"]
    LR --> ATTR["FX attribution context"]
    BR --> ATTR
```

## Step 10: uncertainty survives downstream

Reconciliation-derived basis, stale/invalid prices, unavailable XIRR, or incomplete FX are not cleaned up into fake certainty.

The downstream analytics should know when a value is:

- valid;
- unavailable;
- uncertain;
- reconstructed;
- reconciled.

That is one of the project’s most important habits.

## What the investment engine finally produces

Conceptually:

```text
canonical trades
    ↓
historical holdings + valuations
    ↓
open acquisition lots
    ↓
realized disposal events
    ↓
reconciled state
    ↓
performance / benchmark / FX analytics
    ↓
Gold investment views + Tax evidence
```

That solves the investment side of the household.

But a financially useful system also needs to understand the much less glamorous engine that pays for the portfolio in the first place: **cash flow**.

[[Next: Cash Flow & Wealth →|08-Cash-Flow-and-Wealth]]

For the full investment specifications, see the [Finance docs](https://github.com/tks18/personal-finance-etl/tree/master/docs/finance).
