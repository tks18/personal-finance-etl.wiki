# Follow the Data

The easiest way to understand the system is to stop thinking in packages for a moment and follow one piece of evidence.

Imagine a broker statement appears in the configured source folder.

What happens next?

## Stage 1: discovery asks “what changed?”

The application does not blindly rebuild the world because a folder exists.

It discovers artifacts, computes/uses stable file evidence, compares them with known history, and classifies what is new, changed, renamed, missing, or already known.

```mermaid
flowchart LR
    F["File discovered"] --> H["Hash / identity"]
    H --> CP["Compare with Control Plane"]
    CP --> C{"Classification"}
    C -->|new/changed| A["Actionable"]
    C -->|unchanged| S["Skip/reuse"]
    C -->|rename| R["Preserve continuity"]
```

The goal is incremental processing **without losing historical provenance**.

## Stage 2: Bronze preserves source-shaped evidence

Bronze is intentionally close to the source.

It does not need to be pretty.

Its job is to preserve evidence in a form the analytical rebuild can use later.

That gives the application two useful properties:

- repeated analytical work does not require rereading every external source;
- canonical logic can evolve while raw evidence remains available.

Bronze is therefore less “first transform layer” and more **evidence memory**.

## Stage 3: Silver gives evidence a canonical financial meaning

Silver is where source-specific shapes become stable financial facts.

Examples include:

- normalized household transactions;
- investment purchases/sales;
- market observations;
- FX observations;
- masters/dimensions.

```mermaid
flowchart LR
    B1["Broker A columns"] --> N["Canonical transform"]
    B2["Broker B columns"] --> N
    H["Household source"] --> N2["Household canonical transform"]
    N --> S["Silver financial facts"]
    N2 --> S
```

This is where the system says:

> I no longer care what the vendor called the field. I care what the transaction *means*.

## Stage 4: domain engines reconstruct state

Not every important financial fact is directly observable.

A sale statement does not necessarily tell me:

- which historical acquisition lots were consumed;
- what realized gain belongs to each lot;
- what the remaining book basis is;
- what reconstructed holding state should exist on every prior valuation date.

Those are reconstructed by deterministic domain algorithms.

```mermaid
flowchart LR
    P["Canonical purchases"] --> FIFO["FIFO state"]
    S["Canonical sales"] --> FIFO
    FIFO --> LOTS["Open lots"]
    FIFO --> REAL["Realized events"]
    LOTS --> VAL["Valuation / performance"]
```

That distinction matters: reconstructed state is **derived from evidence**, not independently observed.

## Stage 5: reconciliation brings independent observations back in

Later broker holdings can be compared with reconstructed holdings.

If they disagree, the application does not simply choose whichever number is more convenient.

It emits reconciliation evidence and, where appropriate, explicit adjustment state.

This preserves the difference between:

```text
what transactions imply
vs
what an independent snapshot observed
```

That difference is financially useful information.

## Stage 6: Gold turns canonical state into decision surfaces

Gold datasets are designed for analysis and presentation.

Examples include:

- portfolio summaries;
- wealth analytics;
- Tax summaries;
- FIRE outputs;
- BI-friendly marts.

Gold should **present** financial meaning rather than invent a second version of it.

```mermaid
flowchart LR
    S["Silver facts"] --> D["Domain calculations"]
    D --> G["Gold marts"]
    G --> BI["Power BI"]
    G --> UI["CLI/Desktop summaries"]
```

## Stage 7: Meta stores current analytical context

DuckDB Meta contains current analytical context about the most recent warehouse state.

It is not the full operational history.

That distinction is easy to miss because both kinds of metadata sound like “run information.”

The Control Plane exists precisely because historical operations deserve a different authority.

## The data journey has two parallel stories

Every run produces:

### Financial state

```text
evidence → canonical facts → reconstructed state → analytics
```

### Operational history

```text
discovery → lifecycle → events → commits → recovery/provenance
```

```mermaid
flowchart TB
    subgraph Financial
        E[Evidence] --> C[Canonical] --> R[Reconstructed] --> G[Gold]
    end

    subgraph Operational
        D[Discovery] --> L[Lifecycle] --> EV[Events] --> CP[Control Plane]
    end

    E -. provenance .-> D
    R -. run context .-> L
    G -. commit outcome .-> CP
```

The two stories meet constantly but should not be confused.

## Why this separation matters

Suppose the financial transformation succeeds but the final operational commit does not.

The analytical numbers may exist, yet the run cannot honestly be described as fully successful.

Or suppose a provider returns partial evidence.

The pipeline may technically have a DataFrame, yet completeness policy can still reject the run.

That is why the system tracks both **data state** and **operational truth**.

And operational truth deserves its own chapter.

[[Next: Operational Truth →|04-Operational-Truth]]

For exact layer contracts, see the [Data Lifecycle specification](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/data-lifecycle.md).
