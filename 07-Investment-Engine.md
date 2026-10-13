# 07 · Investment Engine

The Investment Engine is where canonical transaction evidence becomes stateful portfolio history. Purchases create acquisition lots, sales consume them FIFO, broker observations challenge reconstructed state, market and FX evidence value the result, and performance is recomputed at the grain where it is actually meaningful.

## The engine begins with canonical evidence

```mermaid
flowchart LR
    P["Canonical purchases"] --> Q["Investment Quant"]
    S["Canonical sales"] --> Q
    H["Observed holdings"] --> Q
    M["Instrument master"] --> Q
    PX["Market / benchmark / FX"] --> Q
```

Quant does not own source parsing. By the time evidence arrives here, source-specific formats should already have been normalized into stable financial facts.

## Purchases create acquisition state

A purchase creates a deterministic lot with quantity, acquisition basis, date, currency context, and benchmark shadow state.

```mermaid
stateDiagram-v2
    [*] --> Empty
    Empty --> Holding: purchase
    Holding --> Holding: additional purchase
    Holding --> Holding: partial sale
    Holding --> Empty: full disposal
    Holding --> Holding: reconciliation
```

The lot is not merely a copy of the purchase row. It is mutable reconstructed state derived from that evidence.

## FIFO makes chronology matter

A sale walks the active lot inventory from oldest to newest. If the first lot cannot satisfy the sale quantity, consumption continues into later lots.

Example:

| Lot | Acquired | Available | Sale consumes |
| --- | --- | ---: | ---: |
| A | oldest | 50 | 50 |
| B | next | 40 | 40 |
| C | newest | 80 | 30 |

One sale of 120 units therefore produces three realized components.

```mermaid
flowchart TD
    SALE["Sale · 120"] --> A["Lot A · 50"]
    SALE --> B["Lot B · 40"]
    SALE --> C["Lot C · 30"]
    A --> RA["Realized event A"]
    B --> RB["Realized event B"]
    C --> RC["Realized event C"]
```

That grain preserves acquisition date, holding period, disposed basis, local/INR economics, benchmark context, and indicative tax for each consumed lot.

## Partial disposal preserves acquisition continuity

If 30 units are sold from a 100-unit lot, the remaining 70 still belong to the same acquisition lot. The quantity changes; the acquisition identity does not.

This sounds obvious financially, but it is an important identity rule. Generating a new lot for the remainder would manufacture a new acquisition event that never happened.

## Reconciliation changes future state without inventing ordinary trades

Broker quantity can disagree with transaction reconstruction. Quantity additions may require synthetic zero-cost state; removals consume reconstructed inventory without pretending a market sale occurred.

Cost-basis reconciliation is separate. It adjusts basis while preserving lot identity where appropriate.

```mermaid
flowchart LR
    REC["Reconstructed holdings"] --> CMP{"Broker agrees?"}
    OBS["Observed broker holdings"] --> CMP
    CMP -->|yes| KEEP["Keep state"]
    CMP -->|quantity gap| QEV["Quantity reconciliation"]
    CMP -->|basis gap| BEV["Basis reconciliation"]
    QEV --> FUT["Future FIFO state"]
    BEV --> FUT
```

Reconciliation is therefore not a hidden cleanup step. It is part of the financial history of reconstructed state.

## Benchmark shadow state follows capital deployment

A useful benchmark comparison should reflect when capital entered the real investment.

The engine maintains shadow benchmark exposure corresponding to deployed capital and consumes it alongside real lots. That creates a comparison between actual investment economics and a configured alternative under comparable cash-flow timing.

```mermaid
flowchart LR
    CASH["Capital deployed"] --> REAL["Real investment lot"]
    CASH --> BM["Benchmark shadow lot"]
    REAL --> RET["Actual return"]
    BM --> BRET["Benchmark return"]
    RET --> ACTIVE["Active comparison"]
    BRET --> ACTIVE
```

This is more meaningful than comparing two unrelated start/end price percentages.

## XIRR respects cash-flow timing

Money-weighted return is solved from dated cash flows. Instrument XIRRs cannot simply be averaged to create portfolio XIRR.

```text
portfolio cash flows
+ portfolio terminal value
        ↓
solve XIRR at portfolio grain
```

The implementation also preserves typed failure states such as invalid input, undefined result, and non-convergence rather than turning every failure into 0%.

Zero is a return. “Could not calculate” is not.

## FX attribution separates asset economics from currency economics

For a foreign holding, INR performance reflects both the asset and the exchange rate.

```mermaid
flowchart TD
    LOCAL["Local asset return"] --> INR["INR result"]
    FX["Currency movement"] --> INR
    LOCAL --> ATTR["Asset contribution"]
    FX --> ATTR
    INR --> ATTR
```

The engine preserves local basis/value and INR basis/value so users can distinguish a good asset from a favorable currency move instead of giving both one mysterious P&L number.

## Tax consumes Quant output because FIFO already happened here

Realized investment gain belongs to Quant because FIFO determines which acquisition basis was consumed. Tax receives realized events and classifies/normalizes them for tax-facing analysis.

Rebuilding gains inside Tax would create two financial authorities for the same disposal. Two engines independently calculating the same realized gain would not be redundancy. It would be two competing truths wearing matching shirts.

## What the engine deliberately does not claim

- Reconstructed historical holdings are not independent broker-certified history.
- Reconciliation-origin lots are not ordinary observed purchases.
- Indicative tax attached to disposal is not final statutory liability.
- Benchmark performance is a modeled alternative, not proof that the investor could have achieved every modeled trade frictionlessly.

Those limits make the analytics more credible, not less.

## Go deeper

- [Investment Data Model](../docs/finance/investment-data-model.md)
- [FIFO and Realized Events](../docs/finance/fifo-and-realized-events.md)
- [Investment Reconciliation](../docs/finance/investment-reconciliation.md)
- [Performance and Risk](../docs/finance/investment-performance-and-risk.md)
- [Multi-Currency and FX](../docs/finance/multi-currency-and-fx.md)

## Continue

← **Previous:** [06 · Financial Model](06-Financial-Model)  
**Next:** [08 · Cash Flow & Wealth](08-Cash-Flow-and-Wealth) →
