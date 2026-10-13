# 05 · Evidence, Identity & Reconciliation

This chapter connects three ideas that are easy to document separately but much easier to understand together: **evidence says what was observed, identity preserves continuity, and reconciliation records disagreement between observed and reconstructed state.**

## Identity exists because labels are unstable

File paths change. Display names change. Row ordering changes. Floating-point formatting changes. None of those should automatically create a brand-new economic event.

Deterministic financial identities therefore begin with canonical fields, canonical serialization, and a namespace.

```mermaid
flowchart LR
    F["Identity-defining fields"] --> N["Normalize values"]
    N --> S["Canonical serialization"]
    S --> H["SHA-256"]
    H --> ID["Namespace-prefixed ID"]
```

The namespace matters because a purchase, sale, lot, realized event, reconciliation event, and tax event are different entities even when some fields overlap.

## Identity is not the same thing as provenance

A stable `Purchase_ID` answers “is this the same canonical purchase?” It does not by itself answer which source artifact and run produced the row.

That distinction is healthy:

```text
identity → continuity of the financial object
provenance → history of how the object entered / changed in the system
```

Trying to make one identifier answer both questions usually creates brittle IDs or incomplete audit trails.

## Purchases become lots, but those are not the same grain

A purchase is transaction evidence. A FIFO lot is state created from that evidence.

```mermaid
flowchart LR
    P["Purchase_ID"] --> L["LOT identity"]
    L --> STATE["Active quantity + basis"]
```

A lot can later be partially consumed while retaining its identity. That continuity is useful because the economic acquisition remains the same even when its remaining quantity changes.

## One sale can create several realized events

Suppose a sale disposes 120 units:

```text
Lot A: 50 units
Lot B: 40 units
Lot C: 30 of 80 units
```

The sale is one transaction, but realization occurs at the intersection of sale and consumed acquisition lot.

```mermaid
flowchart TD
    S["Sale S1 · 120 units"] --> A["REALIZED(S1, Lot A) · 50"]
    S --> B["REALIZED(S1, Lot B) · 40"]
    S --> C["REALIZED(S1, Lot C) · 30"]
```

Those components can have different acquisition dates, holding periods, basis, FX context, benchmark state, and indicative tax consequences.

This is why realized-event identity is not just `Sale_ID` with a nicer name.

## Reconstructed truth can disagree with observed truth

Now consider a different problem. Transaction history reconstructs 90 shares. The broker reports 100.

There are several tempting responses:

- trust history and ignore the broker;
- overwrite history until it yields 100;
- invent a normal purchase for the missing 10.

All three destroy useful information.

Reconciliation instead records the disagreement explicitly.

```mermaid
flowchart LR
    TX["Transaction reconstruction: 90"] --> CMP{"Compare"}
    BR["Broker observation: 100"] --> CMP
    CMP --> EVT["Quantity reconciliation: +10"]
    EVT --> FUT["Future reconstructed state: 100"]
```

The system can now say both things truthfully: history reconstructed 90, and independent broker evidence required a +10 correction.

## Quantity and cost basis are different disagreements

A position can have the correct quantity and the wrong basis. That is not a quantity problem.

Quantity reconciliation changes inventory. Cost-basis reconciliation scales or adjusts the economic basis of existing state. Keeping those events separate makes later FIFO, tax, and audit interpretation far clearer.

## Synthetic state carries different evidence quality

A reconciliation-origin lot may be necessary so future FIFO state matches observed holdings. But that lot was not observed as an ordinary purchase.

That distinction should survive downstream. Tax and analytics can use the state while still knowing its provenance is different.

> Reconciliation does not rewrite inconvenient history. That would make the numbers prettier and the evidence worse, which is an impressive trade if the goal is to lose trust.

## Replay is related to identity, but not identical

Deterministic identities make repeated reconstruction stable when the defining evidence is the same. Replay asks a wider question: can a recorded run be reconstructed from its saved context?

Financial reconstruction and stochastic FIRE replay therefore use different concepts. A Monte Carlo seed/fingerprint describes a simulation context; it is not a purchase identity wearing a probabilistic hat.

## A compact truth model

```mermaid
mindmap
  root((Financial truth))
    Observed
      Source transactions
      Broker holdings
      Market prices
      FX
    Canonical
      Purchases
      Sales
      Ledger facts
    Reconstructed
      Lots
      Historical holdings
      Valuations
    Reconciled
      Quantity corrections
      Basis corrections
    Estimated
      Indicative tax
      FIRE distributions
```

This vocabulary matters because later chapters rely on it. “Derived” is not a criticism. It is a statement about how the value came to exist.

## Go deeper

- [Deterministic Identity and Replay](../docs/architecture/deterministic-identity-and-replay.md)
- [Identity and Grain Contracts](../docs/reference/identity-and-grain-contracts.md)
- [Investment Reconciliation](../docs/finance/investment-reconciliation.md)

## Continue

← **Previous:** [04 · Operational Truth](04-Operational-Truth)  
**Next:** [06 · Financial Model](06-Financial-Model) →
