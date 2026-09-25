# 02 · Architecture Tour

The easiest way to understand Personal Finance ETL is not by starting with package names.

Start with **ownership**.

> **SQLite owns operational truth and raw evidence. DuckDB owns analytical state.**

That one boundary explains much of the system.

---

## The whole platform

```mermaid
flowchart TB
    SRC["Financial Sources<br/>Bank · Broker · SQLite · CSV · Excel · Market Data"]

    subgraph OP["Operational Plane · SQLite"]
        ART["Artifacts<br/>identity · hash · payload"]
        RUN["Runs<br/>lifecycle · failures · logs"]
        PROV["Provenance<br/>Settings · FinancialRules"]
    end

    subgraph AN["Analytical Plane · DuckDB"]
        BR["Bronze<br/>source-shaped state"]
        SIL["Silver<br/>canonical contracts"]
        GOLD["Gold<br/>decision marts"]
        META["Meta<br/>current analytical context"]
    end

    POL["Polars<br/>Canonical Transformation"]
    IQ["Investment Quant Engine"]
    WA["Wealth Analytics Engine"]
    APP["Power BI · CLI · Desktop"]

    SRC --> ART
    ART --> BR
    BR --> POL
    POL --> IQ
    POL --> WA
    IQ --> WA
    IQ --> SIL
    WA --> GOLD
    RUN -. current projection .-> META
    PROV -. current projection .-> META
    SIL --> APP
    GOLD --> APP
    META --> APP
```

There are several technologies here, but each has a narrow job.

---

## Plane 1 · Operational truth

SQLite answers questions such as:

```text
What source artifacts exist?
What did their content hash look like?
Do I still have the raw bytes?
Has the artifact reached Bronze?
Which runs occurred?
What failed?
Which configuration produced a run?
What did the execution log say?
```

That state lives behind the `ControlPlane` facade.

A representative production boundary is:

```python
class ControlPlane:
    def __init__(self, base_path: str, db_name: str = "Raw_Documents.sqlite"):
        self.db = SQLiteManager(base_path, db_name)
        self.artifacts = ArtifactRepository(self.db)
        self.runs = RunRepository(self.db)
        self.file_sync = FileSyncService(self.artifacts)
```

The important part is not the code size.

It is the ownership:

```text
ArtifactRepository
→ artifact / payload / sync state

RunRepository
→ run / failure / provenance

FileSyncService
→ discovered-vs-known reconciliation
```

---

## Plane 2 · Analytical state

DuckDB owns:

```text
Bronze
Silver
Gold
Meta
```

But those four schemas have different jobs.

### Bronze

Persistent source-shaped state.

### Silver

Canonical financial/reference contracts.

### Gold

Decision-oriented marts.

### Meta

Lean current-state analytical context.

DuckDB Meta deliberately does **not** own historical execution truth anymore.

That responsibility moved into the Control Plane during production hardening.

---

## The compute plane

Persistence and computation are also separated.

```mermaid
flowchart LR
    BR["Complete Bronze"] --> POL["Polars Lazy DAG"]
    POL --> CAN["Canonical Contracts"]
    CAN --> FIFO["Stateful Python<br/>FIFO / reconciliation"]
    CAN --> WEALTH["Polars / Python<br/>wealth analytics"]
    WEALTH --> MC["NumPy / Numba<br/>Monte Carlo"]
```

The project does not insist that one abstraction solve every problem.

### Polars

Best fit for:

```text
tabular transformation
vectorized expressions
lazy query graphs
```

### Stateful Python

Best fit for:

```text
FIFO inventory
partial lot disposal
state transitions
```

### Multiprocessing

Best fit for:

```text
per-ISIN isolation
```

### NumPy / Numba

Best fit for:

```text
large repeated numerical simulation
```

This is a recurring engineering principle in the project:

> **Use the compute model that matches the problem.**

---

## The canonical boundary

Sources are allowed to be messy.

The financial engines are not.

```mermaid
flowchart LR
    A["Broker Vocabulary"] --> N["Source Normalization"]
    B["Bank Vocabulary"] --> N
    C["Excel / Reference Vocabulary"] --> N
    N --> CAN["Canonical Finance"]
    CAN --> INV["Investment Engine"]
    CAN --> HH["Household Engine"]
```

Canonical concepts include:

```text
Income
Expense
Transfer
Opening Balance
Investment Purchase
Investment Sale
Market Observation
Benchmark Observation
```

If a new broker requires portfolio XIRR to learn the broker's column names, this boundary has failed.

---

## Financial policy is another plane

Not every assumption belongs in code.

`FinancialRules` carries policy such as:

```text
income semantics
expense semantics
cash pools
target allocation
rebalance tolerance
tax assumptions
FIRE assumptions
```

A production example:

```python
class PortfolioManagementRules(BaseModel):
    rebalance_tolerance_pct_points: float = Field(
        default=5.0,
        ge=0.0,
    )
```

The value belongs in configuration.

The algorithm that calculates allocation/drift belongs in code.

---

## Analytical contracts are explicit

Silver and Gold publication use a registry:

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

That tiny object encodes an important architectural idea:

```text
analytical identity
should be declared
rather than inferred
```

The contract says:

```text
what the dataset is
where it lives
what one row means
who produces it
when it publishes
```

---

## Application surfaces sit above the engine

```mermaid
flowchart LR
    ENGINE["Backend / Financial Engine"] --> CLI["Rich CLI"]
    ENGINE --> GUI["Desktop GUI"]
    ENGINE --> AUTO["Headless Execution"]
    WH["DuckDB"] --> BI["Power BI"]
```

The interfaces do not implement their own financial logic.

That lets the same backend support different workflows.

---

## Reliability cuts across every plane

The run lifecycle is explicit:

```text
STARTED
→ RUNNING
→ COMMITTING
→ SUCCESS
```

or:

```text
RUNNING / COMMITTING
→ FAILED
```

The orchestrator coordinates SQLite and DuckDB transactions.

That is deliberately documented as:

```text
application-coordinated transactional consistency
```

not distributed two-phase commit.

Architecture documentation should include where the guarantees stop.

---

## Why this architecture exists

It optimizes for several things simultaneously:

### Evidence durability

Raw evidence survives independently from derived state.

### Analytical coherence

Complete Bronze feeds deterministic downstream reconstruction.

### Performance

Unchanged historical evidence does not need repeated extraction.

### Inspectability

Policy, contracts, run state, and failure state are explicit.

### Local operation

No external database server is required.

### Extensibility

Source/asset variation can converge into canonical financial contracts.

---

## What it deliberately does not optimize for

The project is not currently designed around:

```text
cloud-native multi-tenancy
microservices
distributed compute
institutional trading
universal tax jurisdictions
```

Those are different product requirements.

Architecture is strongest when it matches the actual workload.

---

## Architecture in one picture

```text
Evidence
   ↓
Operational Control
   ↓
Persistent Source State
   ↓
Canonical Finance
   ↓
Domain Engines
   ↓
Analytical Contracts
   ↓
Decision Surfaces
```

That is the system.

Everything else is implementation detail.

---

## Go deeper

### Canonical docs

- [System Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/system-architecture.md)
- [Warehouse Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/warehouse-architecture.md)
- [Design Decisions](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/design-decisions.md)

### Continue the tour

**← [[Why This Exists|01-Why-This-Exists]] · Next → [[Follow the Data|03-Follow-the-Data]]**
