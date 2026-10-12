# 13 · Evidence, Identity & Reconciliation

Three ideas tie much of the modern architecture together: preserve evidence, give important facts stable identities, and make disagreement explicit instead of silently “fixing” it.

## Why identity matters

A financial fact should not receive a completely new identity merely because row order changed or a source file moved. Deterministic identity lets rebuilt analytical state preserve continuity across reruns.

The implementation uses canonical serialization and namespace-specific identity contracts for purchases, sales, lots, realized events, reconciliation groups/events and tax events.

## Identity forms a lineage

```mermaid
flowchart LR
    P["Purchase_ID"] --> L["Lot_ID"]
    S["Sale_ID"] --> R["Realized_ID"]
    L --> R
    OBS["Observed broker state"] --> RG["Reconciliation group"] --> RE["Reconciliation event"]
    R --> TAX["Tax event"]
```

Stable identity lets downstream events say what they are about rather than relying on incidental row position.

## Reconciliation is not evidence laundering

Suppose reconstructed holdings say 95 units while an independent broker observation says 100. The system can create reconciliation state that brings future analytics into alignment.

What it should not do is rewrite old purchase history to pretend those five units were always observed. The mismatch itself is useful information.

## Quantity and cost basis are separate disagreements

A portfolio can agree on quantity and disagree on acquisition basis. Those are different problems with different financial consequences.

Quantity reconciliation may create/remove lot state. Cost-basis reconciliation can adjust basis while quantity remains stable. Keeping them separate preserves meaning for future realized gains and tax analysis.

## Reconstructed US holdings versus canonical FIFO

Historical US holdings reconstruction and Quant FIFO both involve transaction history, but they solve different problems.

- US reconstruction builds a historical daily market-state spine for valuation.
- Quant FIFO owns canonical acquisition lots and realized disposal events.

The distinction prevents a useful market reconstruction technique from accidentally becoming the tax-lot authority.

## Replay is not the same as identity

Deterministic IDs stabilize facts. Simulation replay stabilizes the context of stochastic computation. They share hashing/fingerprinting ideas, but they are different contracts.

One answers “is this the same financial fact?” The other answers “what inputs, rules, seed and model context produced this simulation?”

## Canonical serialization in plain language

To generate a deterministic ID, the system needs two equivalent facts to serialize the same way. That requires stable field order and normalization of values such as nulls, booleans, dates, decimals and Unicode strings before hashing.

The technical docs specify the exact protocol. The conceptual point is simpler: identity should depend on financial meaning, not Python's incidental representation of that meaning.

## Why namespaces exist

A purchase, sale, lot, realized event, reconciliation event and tax event may contain overlapping fields. Namespaces prevent semantically different facts from accidentally sharing an identity domain.

## Identity survives rebuilds, not semantic change

If the identity-defining fields of a financial fact change, a new identity can be appropriate. Determinism is not a promise that every edited row remains “the same thing.” It is a promise that the same canonical meaning maps to the same identity contract.

## Reconciliation creates provenance

Reconciliation groups/events provide a place to say *why* lot state changed outside normal purchase/sale evidence. That makes future realized events auditable even when they consume reconciliation-origin state.

## Identity connects domains

Stable IDs are what allow Tax to reference Quant evidence, realized events to reference sale/lot evidence, and reconciliation to explain mutations without relying on fuzzy joins.

This is infrastructure for financial meaning, not merely a convenient primary-key generator.

## Go deeper

- [Deterministic Identity & Replay](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/deterministic-identity-and-replay.md)
- [Investment Reconciliation](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/investment-reconciliation.md)
- [Identity & Grain Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/identity-and-grain-contracts.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [04 · Operational Truth](04-Operational-Truth) · **Next:** [05 · Financial Model](06-Financial-Model) →
