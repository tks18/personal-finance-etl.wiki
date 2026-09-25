# Personal Finance ETL Wiki

> **A guided tour through the engineering and financial model behind Personal Finance ETL.**

This Wiki is the exploration layer for the project.

If the root README is the trailer and `/docs` is the technical specification, the Wiki is the tour through the system:

```text
Source code
   ↓
implementation truth

/docs
   ↓
canonical technical knowledge

Wiki
   ↓
guided exploration
```

The Wiki does not replace `/docs`.

It connects the pieces. When a Wiki explanation and the frozen canonical documentation ever differ, **`/docs` wins**, and source code remains the implementation ground truth.

**[Repository README](https://github.com/tks18/personal-finance-etl#readme)** → project showcase  
**[Canonical `/docs`](https://github.com/tks18/personal-finance-etl/blob/master/docs/README.md)** → technical specification  
**Wiki** → you are here, the guided exploration layer

---

## What is Personal Finance ETL?

Personal Finance ETL is a local-first financial data engineering and decision-support platform that turns fragmented financial evidence into one reconciled financial state.

```mermaid
flowchart LR
    SRC["Financial Evidence<br/>Bank · Broker · SQLite · CSV · Excel · Market Data"]
    CP["SQLite Control Plane<br/>Evidence · Runs · Failures · Provenance"]
    BR["DuckDB Bronze<br/>Persistent Source State"]
    CAN["Canonical Finance"]
    INV["Investment Engine<br/>FIFO · Tax · Benchmark · XIRR"]
    WEALTH["Wealth Engine<br/>Ledger · Cash Flow · FIRE"]
    SG["Silver + Gold<br/>Analytical Contracts"]
    APP["Power BI · CLI · Desktop"]

    SRC --> CP
    CP --> BR
    BR --> CAN
    CAN --> INV
    CAN --> WEALTH
    INV --> WEALTH
    INV --> SG
    WEALTH --> SG
    SG --> APP
```

The defining architectural boundary is:

> **SQLite owns operational truth and raw evidence. DuckDB owns analytical state.**

---

## This is a production workload

As of **24 September 2026**, my production environment contains:

```text
1,608 source artifacts
```

and the broker-history population grows by approximately:

```text
1 stock snapshot/day
+
1 mutual-fund snapshot/day
=
~2 additional artifacts/day
```

Those files sit alongside transaction history, market/reference data, mappings, masters, opening-state inputs, and my personal-finance SQLite data.

That growing source population is why the application has mechanisms such as:

```text
content hashing
change-aware synchronization
persistent raw evidence
persistent Bronze
file-aware replacement
run tracking
deterministic downstream rebuilds
```

The architecture grew around a real workload.

---

## Pick a journey

### 🏗️ I care about data engineering

Start here:

**[[Architecture Tour|02-Architecture-Tour]] → [[Follow the Data|03-Follow-the-Data]] → [[Inside the Control Plane|04-Inside-the-Control-Plane]] → [[Warehouse & Power BI|10-Warehouse-and-Power-BI]]**

You will see how the project handles source identity, hashing, Raw/Bronze synchronization, canonical transformation, analytical contracts, and serving.

---

### 💰 I care about finance

Follow:

**[[Financial Model|05-Financial-Model]] → [[Investment Engine|06-Investment-Engine]] → [[Tax-Lot Accounting|07-Tax-Lot-Accounting]] → [[Cash Flow & Wealth|08-Cash-Flow-and-Wealth]]**

The focus is financial meaning:

```text
activity
→ reconstructed state
→ reconciliation
→ market value
→ tax state
→ decision support
```

---

### 📈 I care about quantitative modelling

Follow:

**[[Investment Engine|06-Investment-Engine]] → [[Tax-Lot Accounting|07-Tax-Lot-Accounting]] → [[FIRE & Monte Carlo|09-FIRE-and-Monte-Carlo]]**

That route covers:

```text
cash-flow-aware returns
shadow benchmark portfolios
tax-aware terminal state
drawdown
market regimes
fat tails
jump events
human-capital shocks
Monte Carlo
```

---

### 🐍 I care about Python/software architecture

Follow:

**[[Architecture Tour|02-Architecture-Tour]] → [[Inside the Control Plane|04-Inside-the-Control-Plane]] → [[Reliability & Recovery|11-Reliability-and-Recovery]] → [[Extending the Platform|12-Extending-the-Platform]] → [[Engineering Decisions|13-Engineering-Decisions]]**

The interesting boundaries include:

```text
repositories
facades
canonical contracts
asset pipelines
DataContract registry
multiprocessing
failure propagation
configuration vs strategies
```

---

### 📊 I care about BI / analytics engineering

Follow:

**[[Financial Model|05-Financial-Model]] → [[Warehouse & Power BI|10-Warehouse-and-Power-BI]] → [[Follow the Data|03-Follow-the-Data]]**

The core themes are:

```text
semantic modelling
grain
Silver contracts
Gold marts
non-additive metrics
Power BI serving
```

---

## The whole tour

```mermaid
flowchart TB
    WHY["01 · Why This Exists"] --> ARCH["02 · Architecture Tour"]
    ARCH --> DATA["03 · Follow the Data"]
    DATA --> CP["04 · Inside the Control Plane"]
    CP --> FIN["05 · Financial Model"]
    FIN --> INV["06 · Investment Engine"]
    INV --> TAX["07 · Tax-Lot Accounting"]
    TAX --> WEALTH["08 · Cash Flow & Wealth"]
    WEALTH --> FIRE["09 · FIRE & Monte Carlo"]
    FIRE --> WH["10 · Warehouse & Power BI"]
    WH --> REL["11 · Reliability & Recovery"]
    REL --> EXT["12 · Extending the Platform"]
    EXT --> DEC["13 · Engineering Decisions"]
    DEC --> ROAD["14 · Project Journey & Roadmap"]
```

You can read it linearly or jump directly to the part of the system that interests you.

---

## What the project combines

| Discipline | Where it appears |
| --- | --- |
| Data Engineering | Control Plane, hashing, Bronze synchronization, deterministic rebuild |
| Python Engineering | Pydantic, repositories, facades, stateful algorithms, multiprocessing |
| Software Architecture | ownership boundaries, contracts, strategies, failure paths |
| BI Engineering | semantic grain, Silver/Gold contracts, Power BI serving |
| Finance | ledger semantics, reconciliation, wealth, tax |
| Investment Analytics | FIFO, broker reconciliation, benchmark state, XIRR |
| Quantitative Engineering | regimes, fat tails, jumps, Numba Monte Carlo |
| Reliability | run lifecycle, rollback, recovery, provenance |
| Product Engineering | CLI, desktop, Power BI, packaged documentation |

The Wiki will not keep announcing those skills.

The tour shows where they live.

---

## A few principles before entering

### Preserve evidence

Derived state can be rebuilt.

Original financial evidence deserves a stronger durability boundary.

### Respect grain

```text
Portfolio XIRR
≠ average(ISIN XIRR)
```

A correct formula at the wrong analytical grain can still produce the wrong financial answer.

### Reconcile against independent truth

```text
reconstructed quantity
vs
broker quantity
```

and:

```text
calculated closing cash
vs
actual closing cash
```

give the model something capable of proving it wrong.

### Keep policy explicit

Financial assumptions belong in validated policy rather than hidden literals.

### Use the compute model that fits

```text
Polars
→ dataframe transformation

stateful Python
→ FIFO

multiprocessing
→ instrument isolation

NumPy / Numba
→ stochastic simulation
```

---

## Start the tour

**Next → [[Why This Exists|01-Why-This-Exists]]**

### Canonical documentation

For the detailed technical specification:

- [Documentation Portal](https://github.com/tks18/personal-finance-etl/blob/master/docs/README.md)
- [System Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/system-architecture.md)
- [Financial Model](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/financial-model.md)
