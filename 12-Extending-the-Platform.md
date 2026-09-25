# 12 · Extending the Platform

Extensibility in Personal Finance ETL is not about turning every class into an interface.

It is about making sure **real variation enters through the right boundary**.

The central rule is:

> **Source-specific behaviour should terminate before canonical finance. Decision-specific behaviour should not leak backward into ingestion.**

---

## The extension map

```mermaid
flowchart TB
    SOURCE["New Source"] --> ADAPT["Adapter / Extractor"]
    ADAPT --> CAN["Canonical Contracts"]

    ASSET["New Asset Behaviour"] --> PIPE["Asset Pipeline / Strategy"]
    PIPE --> CAN

    CAN --> ENG["Existing Financial Engines"]

    ENG --> MART["New Decision Question"]
    MART --> GOLD["Gold Contract"]

    RULE["New Parameter"] --> CFG["FinancialRules / Settings"]
    CFG --> ENG
```

Different changes belong in different places.

---

## Decision 1 · Is this just a new value?

Examples:

```text
rebalance tolerance
cash-pool membership
target allocation
FIRE assumption
```

If the algorithm stays the same:

```text
→ configuration
```

Do not create a new strategy merely because a number changed.

---

## Decision 2 · Is the source behaviour different?

Suppose a new broker arrives with different:

```text
file layout
column names
transaction codes
worksheet structure
```

but the downstream financial concepts are still:

```text
purchase
sale
market observation
```

Then the change belongs upstream.

```mermaid
flowchart LR
    NEW["New Broker"] --> EXT["Extractor / Mapping"]
    EXT --> CAN["Existing Canonical Investment Contracts"]
    CAN --> FIFO["Existing FIFO / Tax / Benchmark Engine"]
```

That is the architecture working correctly.

---

## Adding a data source

A new source generally moves through:

```text
classify source semantics
      ↓
discovery category
      ↓
hash / artifact lifecycle
      ↓
extractor
      ↓
Bronze persistence
      ↓
canonical mapping
      ↓
existing engines
```

The first question is whether the source represents:

```text
historical/event evidence
```

or:

```text
current/reference state
```

because that changes Bronze replacement semantics.

---

## Reuse the Control Plane

A new source should not create its own file registry.

The existing Control Plane already owns:

```text
identity
hash
payload
sync state
run context
```

So new source integration should enter that lifecycle.

For provider/API data, virtual artifacts provide the same provenance pattern.

---

## Decide where source-specific logic stops

Bad:

```text
if broker == "X":
    special_case_inside_portfolio_xirr()
```

Better:

```text
Broker X
   ↓
adapter / mapping
   ↓
canonical purchase/sale/market state
   ↓
unchanged portfolio XIRR
```

This is the anti-corruption role of the canonical layer.

---

## Adding an asset pipeline

A new asset family deserves a pipeline only when behaviour genuinely differs.

Ask:

```text
Does source normalization differ?
Does market-state preparation differ?
Does transaction normalization differ?
Does instrument identity differ?
Does tax only differ by policy?
Does FIFO still apply?
```

Then classify:

```text
same behaviour, different values
→ configuration/reference state

different upstream behaviour
→ asset pipeline

different accounting algorithm
→ strategy / engine behaviour
```

---

## The success test for a new asset

The strongest outcome is:

```text
new asset family
      ↓
new upstream pipeline
      ↓
existing canonical contracts
      ↓
existing investment engine
      ↓
existing household / FIRE model
```

If adding an asset requires rewriting cash-flow reconciliation and FIRE, the boundary probably leaked.

---

## Adding a Gold mart

A Gold mart begins with a decision, not a DataFrame.

```mermaid
flowchart LR
    Q["Decision Question"] --> G["Define Grain"]
    G --> BUILD["Build Output"]
    BUILD --> REG["Register DataContract"]
    REG --> DDL["Define DDL"]
    DDL --> LOAD["Publish"]
    LOAD --> META["Meta Row Count"]
    META --> BI["Power BI"]
```

The first sentence should be:

```text
One row represents...
```

If that sentence is unclear, the mart is not ready.

---

## Example contract

```python
DataContract(
    contract_id="df_f_investment_analytics_isin",
    layer="gold",
    physical_table="gold.Investment_By_ISIN",
    domain="Investments",
    grain="Date-ISIN",
    producer="InvestmentQuantEngine",
    publication_order=200,
)
```

The contract makes analytical identity explicit.

Do not create a second manual mapping dictionary beside it.

---

## Non-additive metrics need methodology

If the new mart contains:

```text
XIRR
CAGR
Max Drawdown
weights
rates
```

the builder must implement target-grain semantics.

Do not create:

```text
Portfolio XIRR
= mean(ISIN XIRR)
```

merely because the aggregation is convenient.

Financial methodology outranks implementation convenience.

---

## Physical DDL is part of the interface

A Gold/Silver contract can affect:

```text
builder output
DataContract registry
DuckDB DDL
Meta row counts
Power BI
documentation
```

That means a column rename can be a real interface change.

Builder and DDL must agree.

---

## Failure semantics are part of extension design

Before swallowing an exception, ask:

> **Is partial output financially valid?**

For investment analytics:

```text
19 instruments succeeded
1 disappeared
```

is not a successful portfolio.

New extensions should preserve that principle unless partial success becomes an explicit product mode with explicit semantics.

---

## FinancialRules is not a programming language

There is a temptation to make everything configurable.

Avoid this:

```text
if mode == A ...
if mode == B ...
if special_case_X ...
if special_case_Y ...
```

inside one giant configuration-driven algorithm.

Use:

```text
parameter variation
→ configuration

behavioural variation
→ strategy / pipeline
```

That keeps the system understandable.

---

## Documentation is part of extension work

The packaged docs are discovered through:

```text
manifest.json
→ DocsCatalog
→ DocsRenderer
```

A substantive new guide should be added to the manifest.

A new contract should update Reference.

A routine Gold addition should not force a rewrite of System Architecture unless the architecture itself changed.

Documentation ownership should mirror code ownership.

---

## The extension checklist

Before merging a meaningful extension, ask:

```text
Where does the variation belong?
Does source-specific logic terminate upstream?
Is the grain explicit?
Is policy explicit?
Are failures explicit?
Is publication registered?
Does DDL match the builder?
Do financial outputs reconcile?
Are the canonical docs updated?
```

That checklist is more valuable than adding another abstraction by default.

---

## The deeper idea

Extensibility is not:

> **How many things can I plug in?**

It is:

> **How much can vary without destabilizing the financial model that should remain stable?**

That is the standard the extension seams are designed around.

---

## Go deeper

### Canonical docs

- [Development Guide](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/development-guide.md)
- [Adding a Data Source](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/adding-data-sources.md)
- [Adding an Asset Pipeline](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/adding-asset-pipelines.md)
- [Adding a Gold Mart](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/adding-gold-marts.md)

### Continue the tour

**← [[Reliability & Recovery|11-Reliability-and-Recovery]] · Next → [[Engineering Decisions|13-Engineering-Decisions]]**
