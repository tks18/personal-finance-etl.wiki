# 10 · Warehouse & Power BI

By the time data reaches the warehouse serving layer, the hardest questions should already have been answered upstream.

Power BI should not need to reconstruct FIFO, infer tax lots, guess financial classifications, or average child XIRRs into a portfolio return.

The warehouse exists to serve **explicit financial contracts**.

---

## The storage architecture

```mermaid
flowchart LR
    CP[("SQLite<br/>Control Plane")] --> BR[("DuckDB<br/>Bronze")]
    BR --> SIL[("DuckDB<br/>Silver")]
    SIL --> GOLD[("DuckDB<br/>Gold")]
    CP -. current projection .-> META[("DuckDB<br/>Meta")]
    SIL --> BI["Power BI"]
    GOLD --> BI
    META --> BI
```

Each layer owns a different kind of state.

---

## Bronze · persistent source state

Bronze is deliberately source-shaped.

It exists so the system does not need to repeatedly parse a growing source history.

```text
Raw Evidence
     ↓
Extractor
     ↓
Bronze
```

Historical sources can use file-aware replacement.

Current/reference sources can use complete replacement.

Bronze therefore optimizes **source synchronization**, not semantic elegance.

---

## Silver · canonical financial contracts

Silver is where source vocabulary disappears.

The current architecture publishes:

```text
20 Silver contracts
```

comprising:

```text
11 dimensions / reference models
9 facts
```

Examples include:

```text
d_Calendar
d_Investment_Master
f_Income_Transactions
f_Expense_Transactions
f_Transfer_Transactions
f_Investment_Purchase_Data
f_Investment_Sale_Data
f_Investment_Analytics_Lot
```

Silver is the stable financial vocabulary downstream systems can reason about.

---

## Gold · decision-support contracts

Gold currently publishes:

```text
17 marts
```

across:

```text
Wealth
Cash Flow
Planning
Portfolio Management
Investment Analytics
```

Gold is intentionally **multi-grain**.

```mermaid
flowchart TB
    LOT["Silver<br/>Date × ISIN × Lot"] --> ISIN["Gold<br/>Date × ISIN"]
    ISIN --> CLASS["Date × Class"]
    ISIN --> SECTOR["Date × Sector"]
    ISIN --> PORT["Date × Portfolio"]

    HH["Household State"] --> MONTH["Month"]
    HH --> ASSET["Month × Asset"]
    HH --> CAT["Month × Category"]
```

Different decisions need different grains.

---

## Grain is part of the contract

Consider these two marts:

```text
Wealth_Asset_Breakdown
→ Month × Asset
```

and:

```text
Investment_By_ISIN
→ Date × ISIN
```

They may both contain market values.

That does not make them interchangeable.

The grain tells the consumer what one row means.

---

## The DataContract registry

Persistent analytical identity is declared explicitly.

```python
@dataclass
class DataContract:
    contract_id: str
    layer: str
    physical_table: str
    domain: str
    grain: str
    producer: str
    publication_order: int
```

A representative Gold contract looks like:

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

This connects:

```text
in-memory output
→ logical contract
→ physical table
→ domain
→ grain
→ producer
```

---

## Publication is registry-driven

The loader does not guess table identity from variable names.

```python
contracts = sorted(
    (c for c in DATA_CONTRACT_REGISTRY if c.layer == "gold"),
    key=lambda c: c.publication_order,
)
```

Then:

```python
for contract in contracts:
    if contract.contract_id in dfs:
        self._write(
            dfs[contract.contract_id],
            contract.physical_table,
        )
```

That makes the registry executable metadata.

---

## Why Silver and Gold rebuild

The system already pays the complexity cost of incremental synchronization where it matters most:

```text
Raw / Bronze
```

Once complete Bronze exists, rebuilding derived financial state gives a simpler correctness model.

```text
Complete Bronze
      ↓
Canonical State
      ↓
Financial Engines
      ↓
Silver / Gold Replace
```

This avoids maintaining a separate incremental-repair algorithm for every downstream financial dependency.

---

## Why this is affordable

On the current production environment, **as of 24 September 2026**:

```text
1,608 source artifacts
```

the hardened end-to-end run is roughly:

```text
~14–17 seconds
```

Those numbers are environment-specific.

The architectural point is that persistent Bronze makes complete downstream reconstruction operationally affordable at the current scale.

---

## Non-additive metrics stay upstream of BI

Power BI is excellent at slicing and presentation.

It should not be asked to invent financial methodology that depends on state/history.

For example:

```text
Portfolio XIRR
≠ average(ISIN XIRR)
```

Portfolio XIRR requires reconstruction of portfolio-level dated cash flows.

Likewise:

```text
Max Drawdown
allocation weights
tax-lot state
After-Tax XIRR
```

have methodology that belongs upstream.

---

## What Power BI should do

Power BI can focus on:

```text
filtering
slicing
visual aggregation
presentation measures
relationships
decision dashboards
```

while Python owns:

```text
stateful accounting
cash-flow-aware returns
tax methodology
simulation
complex reconciliation
```

That boundary prevents DAX from becoming a second financial engine.

---

## Gold domains

### Wealth

```text
Core_Monthly_Fact
Wealth_Asset_Breakdown
```

### Cash Flow

```text
Cashflow_Expense_Breakdown
Cashflow_Income_Breakdown
Cashflow_Efficiency_Analytics
Cashflow_Activity_Summary
```

### Planning

```text
Wealth_FIRE_Analytics
Forecast_Tax_Liability
Forecast_Budget_Variance
```

### Portfolio Management

```text
Investment_Portfolio_Summary
```

### Investment Analytics

```text
Investment_By_ISIN
Investment_By_Subtype
Investment_By_Class
Investment_By_Instrument_Type
Investment_By_Sector
Investment_By_Industry
Investment_By_Portfolio
```

This is the decision-support surface presented to downstream consumers.

---

## Meta stays lean

DuckDB Meta contains current analytical context such as:

```text
m_File_Registry
m_Table_Row_Counts
m_Financial_Rules
m_Settings
```

Historical execution truth remains in SQLite.

This prevents the warehouse from becoming a second operational control system.

---

## Row-count telemetry uses contract identity

The hardened Meta path resolves physical identity from `DATA_CONTRACT_REGISTRY`.

Conceptually:

```text
contract_id
      ↓
DataContract
      ↓
layer + physical table
      ↓
current row count
```

That is safer than inferring:

```text
"this variable name looks Gold"
```

from naming conventions.

---

## Physical contracts are interfaces

Once Power BI consumes a Gold table:

```text
column rename
grain change
semantic rename
```

are interface changes.

This is why the hardening cycle corrected names such as:

```text
Outperformance_Probability
→ Outperforming_Lot_Ratio
```

and:

```text
ISIN_Monthly_Return
→ Monthly_Market_Value_Change_Pct
```

The old names invited stronger interpretations than the calculations supported.

---

## The serving principle

> **Python reconstructs financial truth. DuckDB persists explicit contracts. Power BI turns those contracts into decisions.**

That is the warehouse/BI boundary.

---

## Go deeper

### Canonical docs

- [Warehouse Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/warehouse-architecture.md)
- [Silver Data Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/silver-data-contracts.md)
- [Gold Data Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/gold-data-contracts.md)
- [Adding a Gold Mart](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/adding-gold-marts.md)

### Continue the tour

**← [[FIRE & Monte Carlo|09-FIRE-and-Monte-Carlo]] · Next → [[Reliability & Recovery|11-Reliability-and-Recovery]]**
