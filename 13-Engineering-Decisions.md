# 13 · Engineering Decisions

The architecture of Personal Finance ETL is easier to understand when the decisions are viewed as **trade-offs for one workload**, not universal prescriptions.

The recurring pattern is:

```text
problem
→ decision
→ benefit
→ cost
```

Here are the decisions that shape the system most strongly.

---

## 1 · SQLite for operational truth

### Problem

The system needs durable local ownership of:

```text
artifacts
raw payloads
sync state
runs
failures
configuration provenance
logs
```

### Decision

Use SQLite as the Control Plane.

### Why it fits

The state is relational, local, compact, and transaction-oriented.

### Cost

The application now coordinates SQLite and DuckDB rather than one database.

That is accepted because the ownership boundary is clearer.

---

## 2 · DuckDB for analytical state

### Problem

The project needs:

```text
persistent Bronze
canonical Silver
decision-oriented Gold
SQL inspection
Power BI consumption
fast local rebuilds
```

### Decision

Use embedded DuckDB.

### Why it fits

Columnar local analytics without running a database server.

### Cost

This is not a multi-user transactional warehouse.

The current workload does not require one.

---

## 3 · Separate operational and analytical truth

Before the Control Plane, DuckDB Meta naturally accumulated more responsibility because DuckDB was the only database.

The hardened architecture changed that.

```mermaid
flowchart LR
    CP["SQLite<br/>Operational Truth"] -. current projection .-> META["DuckDB Meta<br/>Analytical Context"]
```

Now the answer to:

> **Where does historical run truth live?**

is unambiguous:

```text
SQLite
```

---

## 4 · Persist raw payload bytes

### Decision

Store the actual source bytes in the Control Plane.

### Benefit

A source can be rebuilt even if the original file location later disappears.

### Cost

Storage duplication.

For personal financial evidence, recoverability is worth that cost.

---

## 5 · Persistent Bronze + rebuilt Silver/Gold

This is one of the defining trade-offs.

```mermaid
flowchart LR
    RAW["Raw / Bronze"] -->|"incremental synchronization"| FULL["Complete State"]
    FULL -->|"deterministic rebuild"| SG["Silver / Gold"]
```

### Why?

The growing source population is expensive to repeatedly parse.

Downstream financial state is easier to reason about when rebuilt coherently.

So:

```text
incrementalize the growing evidence side
rebuild the derived truth side
```

---

## 6 · Source semantics decide replacement strategy

A daily historical snapshot and a current mapping table do not represent the same kind of evidence.

Therefore Bronze supports:

```text
file-aware historical replacement
```

and:

```text
full replacement
```

depending on source meaning.

One universal "append everything" strategy would be simpler code and worse semantics.

---

## 7 · Canonical finance before analytics

### Decision

Source-specific vocabulary terminates before the shared financial engines.

```text
source
→ normalize
→ canonical finance
→ analytics
```

### Benefit

FIFO, wealth, and FIRE do not become broker-aware.

### Cost

The transformation boundary carries substantial semantic responsibility.

That is where the complexity belongs.

---

## 8 · Polars for tabular work

The project uses Polars LazyFrames for composable dataframe transformation.

Independent presentation graphs can be collected together:

```python
results = pl.collect_all(
    lazy_frames,
    engine="streaming",
)
```

### Benefit

Vectorized expressions, lazy optimization, streaming execution.

### Cost

Lazy plans can be less immediately intuitive to debug than eager step-by-step frames.

---

## 9 · Stateful Python for FIFO

FIFO disposal changes the inventory available to the next event.

### Decision

Represent that state explicitly.

```text
purchase
→ create lot

sale
→ consume oldest lot
→ preserve remainder
```

### Why not force vectorization?

Because readable state transitions are more important than technological uniformity.

---

## 10 · Per-ISIN multiprocessing

ISIN is a natural state-isolation boundary.

```mermaid
flowchart LR
    P["Portfolio"] --> A["ISIN A"]
    P --> B["ISIN B"]
    P --> C["ISIN C"]
    A --> COMB["Combine"]
    B --> COMB
    C --> COMB
```

### Benefit

Parallelism without shared mutable lot inventory.

### Cost

Worker serialization and explicit failure propagation become important.

---

## 11 · Broker state anchors current truth

### Problem

Historical transaction evidence can be incomplete.

### Decision

Reconcile reconstructed current state against broker-reported current quantity/cost where available.

> **Transactions explain history; broker state anchors current truth.**

### Cost

Reconciliation inventory has weaker historical evidence than observed transactions.

The model preserves that caveat.

---

## 12 · Shadow benchmark portfolios

### Problem

An index CAGR beside a portfolio return ignores when capital actually entered the portfolio.

### Decision

Deploy benchmark-equivalent shadow capital at matching dates.

### Benefit

Benchmark comparison respects capital timing.

### Cost

Benchmark state becomes another lot-like state machine.

That complexity buys a better financial comparison.

---

## 13 · Recompute XIRR at target grain

### Decision

Never derive portfolio XIRR by averaging child XIRRs.

```text
Portfolio XIRR
≠ average(ISIN XIRR)
```

### Benefit

Return methodology matches the economic object being measured.

### Cost

Aggregation requires cash-flow reconstruction.

Correct finance wins.

---

## 14 · Financial policy in Pydantic models

A threshold such as:

```python
class PortfolioManagementRules(BaseModel):
    rebalance_tolerance_pct_points: float = Field(
        default=5.0,
        ge=0.0,
    )
```

belongs in policy.

The rebalancing algorithm belongs in code.

The rule is:

```text
same behaviour, different value
→ configuration

different behaviour
→ strategy
```

---

## 15 · Explicit analytical contracts

`DataContract` declares:

```text
layer
physical table
domain
grain
producer
publication order
```

### Benefit

Publication identity is inspectable and reusable.

### Cost

Registry metadata must be maintained.

That is preferable to hidden naming heuristics.

---

## 16 · Curated Gold

Earlier versions calculated more institutional-style risk measures.

The hardened serving layer removed metrics that did not support the actual decision workflow.

The principle became:

> **Compute richly. Publish selectively.**

And sometimes:

> **Do not compute what no longer deserves to exist.**

Removing dead analytical work contributed to both conceptual simplification and runtime improvement.

---

## 17 · Application-coordinated transactions

### Decision

Coordinate SQLite and DuckDB begin/commit/rollback from the orchestrator.

### Benefit

Simple local operational model.

### Cost

No formal distributed atomic commit.

For this single-user embedded workload, distributed transaction infrastructure would be disproportionate.

---

## 18 · Manifest-driven documentation

Once `/docs` became a real knowledge system, hard-coded filenames stopped being acceptable.

The application now follows:

```text
Markdown
→ manifest.json
→ DocsCatalog
→ DocsRenderer
→ CLI / Desktop
```

The documentation architecture follows the same principle as the data architecture:

```text
declare structure
rather than scatter assumptions
```

---

## 19 · Local-first by default

The financial data is sensitive.

The workload is manageable locally.

So core processing does not require cloud infrastructure.

### Benefit

```text
privacy
low operational overhead
desktop integration
local performance
```

### Cost

No cloud-native multi-user scalability by default.

That is not currently a product requirement.

---

## 20 · Generalize from working behaviour

Perhaps the most important project-level decision:

> **Do not replace a working vertical system with a speculative universal framework.**

The preferred path is:

```mermaid
flowchart LR
    PROD["Working Behaviour"] --> OBS["Observe Variation"]
    OBS --> BOUND["Extract Boundary"]
    BOUND --> ROUTE["Route Existing Environment Through It"]
    ROUTE --> REC["Reconcile Financial Truth"]
    REC --> ADOPT["Adopt Generalization"]
```

This makes the current production environment a regression oracle.

---

## The decision filter

When considering a new abstraction, dependency, or subsystem:

```text
Does the workload require it?
Does it make financial behaviour clearer?
Does it reduce hidden assumptions?
Does it improve correctness or recovery?
Does it preserve a useful boundary?
```

If the answer is mostly no, the architecture probably does not need it yet.

---

## The deeper idea

The project is not trying to maximize:

```text
number of technologies
number of patterns
number of abstractions
number of metrics
```

It is trying to maximize:

```text
trustworthy financial state
inspectable assumptions
recoverability
useful decision support
```

The engineering choices are subordinate to that.

---

## Go deeper

### Canonical docs

- [Design Decisions](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/design-decisions.md)
- [System Architecture](https://github.com/tks18/personal-finance-etl/blob/master/docs/architecture/system-architecture.md)
- [Development Guide](https://github.com/tks18/personal-finance-etl/blob/master/docs/developer/development-guide.md)

### Continue the tour

**← [[Extending the Platform|12-Extending-the-Platform]] · Next → [[Project Journey & Roadmap|14-Project-Journey-and-Roadmap]]**
