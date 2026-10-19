# Evidence, Identity & Reconciliation

Financial systems repeatedly face three questions:

1. **Is this the same economic event I saw before?**
2. **Can I rebuild the same derived state from the same evidence?**
3. **What should happen when independent evidence disagrees?**

Identity and reconciliation are the mechanisms that keep those questions separate.

## Identity begins with economic grain

A stable ID should represent the grain of the thing being identified.

Examples:

```text
one purchase event
one sale event
one acquisition lot
one realized sale × consumed-lot event
one Tax event
```

If the grain is vague, identity will be vague too.

## Deterministic IDs come from canonical values

The identity engine normalizes values before serialization:

- null representation;
- dates/datetimes;
- booleans;
- integers;
- decimals/floats;
- strings with Unicode normalization;
- namespace-specific ordered fields.

Then the canonical payload is hashed.

```mermaid
flowchart LR
    R["Financial record"] --> N["Canonical normalization"]
    N --> O["Namespace field order"]
    O --> J["Stable serialization"]
    J --> H["SHA-256"]
    H --> ID["Deterministic ID"]
```

The important property is not the hash algorithm by itself.

The important property is that **the same economic identity produces the same canonical input**.

## Why field order is part of the contract

Consider these two records:

```text
asset=A, date=D, quantity=Q
```

and:

```text
quantity=Q, asset=A, date=D
```

A generic dictionary serializer might produce different byte sequences depending on ordering.

The identity namespace removes that ambiguity by defining ordered identity fields.

That makes identity semantics explicit instead of accidental.

## Replay is not the same as simulation replay

Deterministic financial reconstruction should reproduce the same IDs/state from the same canonical evidence and rules.

Stochastic FIRE simulation has a different reproducibility model: seeds and input/model fingerprints make a run reproducible, but the output represents **modeled futures**, not historical reconstruction.

Both use provenance. They do not represent the same epistemic claim.

## Identity continuity makes rebuilds safe

Persistent Bronze plus deterministic canonical identity allows the analytical warehouse to be rebuilt without inventing entirely new economic events every time.

```mermaid
flowchart LR
    B["Persistent Bronze"] --> T["Canonical transforms"]
    T --> ID["Deterministic IDs"]
    ID --> S["Silver / domain state"]
    S --> G["Gold"]

    B2["Same Bronze later"] --> T2["Same transforms/rules"]
    T2 --> ID2["Same IDs"]
```

That is a very different model from treating row numbers or insertion order as identity.

## Reconstruction can still disagree with observation

Suppose deterministic FIFO replay says:

```text
11.5 shares
```

but a later broker holding snapshot says:

```text
12.0 shares
```

Determinism does not prove the reconstruction is complete.

It only proves it is reproducible from the evidence it has.

The discrepancy may reveal:

- missing historical transactions;
- corporate actions;
- provider gaps;
- unsupported event types;
- rounding;
- historical source limitations.

That is why reconciliation is a first-class financial process.

## Reconciliation preserves both sides

```mermaid
flowchart LR
    TX["Transaction-derived state"] --> CMP["Compare"]
    OBS["Independent observed holdings"] --> CMP
    CMP --> DIFF{"Difference?"}
    DIFF -->|no| OK["Converged"]
    DIFF -->|yes| EVT["Reconciliation event"]
    EVT --> ADJ["Explicit lot/basis adjustment where supported"]
```

The observed snapshot is not rewritten to match transactions.

The transaction history is not silently rewritten to match the snapshot.

The system records the correction mechanism and its provenance.

## Zero-cost reconciliation does not mean “free investment”

When missing historical basis cannot be known, a synthetic/reconciliation lot can carry zero or otherwise incomplete basis according to the implemented semantics.

That is an **uncertainty marker**, not a claim that the asset was literally acquired for free.

Downstream Tax/performance interpretation must preserve that distinction.

## Reconciliation belongs inside the same lot state

An important design choice is that reconciliation adjustments mutate the same canonical lot state later used by future sales.

That means a subsequent FIFO disposal can consume reconciled state consistently.

Creating a separate “reconciliation portfolio” would make future lineage fork into competing realities.

## Identity + reconciliation = honest continuity

Identity answers:

> Is this the same economic thing?

Reconciliation answers:

> Does the reconstructed state still agree with independent evidence?

Together they allow the project to rebuild confidently **without pretending reconstruction is observation**.

Now that those foundations are clear, the next chapter can finally ask the bigger question:

> What exactly is the financial model that all of this machinery is protecting?

[[Next: Financial Model →|06-Financial-Model]]

For exact namespace/grain contracts, see the [Identity & Grain reference](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/identity-and-grain-contracts.md).
