# 14 · Project Journey & Roadmap

Personal Finance ETL did not begin as an architecture exercise.

It began as a financial workflow.

The architecture emerged because the workflow kept demanding stronger answers.

---

## The project evolution

```mermaid
flowchart LR
    FILES["Financial Files"] --> ETL["ETL / Standardization"]
    ETL --> DB["Local Analytical Database"]
    DB --> FIN["Canonical Financial Model"]
    FIN --> INV["Investment Analytics"]
    INV --> WEALTH["Wealth / Cash Flow"]
    WEALTH --> FIRE["FIRE / Planning"]
    FIRE --> CTRL["Control Plane / Production Hardening"]
    CTRL --> DOCS["Documentation as Product Surface"]
```

Each stage solved a problem created by the previous stage becoming useful.

---

## From "load my data" to "trust my state"

The early problem was ingestion.

Then came semantics.

Then reconciliation.

Then performance.

Then tax.

Then planning.

Eventually the central question changed from:

> **Can I load this?**

to:

> **Can I explain, reproduce, reconcile, and recover this financial state?**

That change explains much of the current architecture.

---

## Production scale forced another evolution

As of **24 September 2026**:

```text
1,608 source artifacts
```

participate in the production source environment.

Broker history grows by roughly:

```text
~2 files/day
```

At that scale, repeatedly parsing all historical evidence stopped being a sensible default.

The system evolved toward:

```text
artifact identity
hashing
persistent raw evidence
persistent Bronze
change-aware synchronization
```

The Control Plane is a consequence of that evolution.

---

## Documentation changed the code

One of the more interesting loops in the project has been:

```mermaid
flowchart LR
    CODE["Production Code"] --> DOC["Deep Documentation"]
    DOC --> FIND["Architectural Friction Becomes Visible"]
    FIND --> HARD["Production Hardening"]
    HARD --> REC["Financial Reconciliation"]
    REC --> CODE2["Cleaner Production Code"]
    CODE2 --> DOC2["Stronger Documentation"]
```

The first deep documentation archaeology exposed architectural quirks that were easier to see once the system had to explain itself.

That directly contributed to the 6.2.x hardening cycle.

---

## The 6.2.x hardening cycle

The redesign strengthened the operational shell around the financial model.

Major changes included:

```text
authoritative SQLite Control Plane
deep run lifecycle
structured failure history
execution-log persistence
content-addressed Settings snapshots
content-addressed FinancialRules snapshots
lean DuckDB Meta
explicit DataContract registry
hardened worker failure propagation
manifest-driven documentation
removal of unused analytical metrics
```

The financial truth remained the regression baseline.

---

## Performance improved as a consequence

On the current production environment, end-to-end runtime moved from approximately:

```text
~23 seconds
```

to:

```text
~14–17 seconds
```

while the financial outputs used for reconciliation remained unchanged.

Those figures are environment-specific.

The more interesting lesson was:

> **Some of the best performance optimization came from deleting work that no longer supported a decision.**

---

## Documentation v2 became another milestone

The documentation was then rebuilt around a new rule:

> **Explain less. Show more. Prove the architecture with production code. Connect the pieces with diagrams. Use prose for reasoning code cannot communicate.**

That produced a layered knowledge system:

```text
Source Code
→ implementation truth

/docs
→ canonical technical specification

Wiki
→ guided exploration
```

This Wiki is the final layer of that system.

---

## Where the project is now

The current platform contains:

```text
SQLite Control Plane
raw evidence persistence
change-aware synchronization
persistent Bronze
canonical financial contracts
FIFO / tax / benchmark analytics
cash-flow reconciliation
wealth analytics
FIRE / Monte Carlo
20 Silver contracts
17 Gold marts
Power BI
CLI
desktop application
packaged documentation
```

It is a deeply engineered vertical system for my financial environment.

It is not yet a universal personal-finance platform.

That distinction is important.

---

## The roadmap philosophy

The future direction is:

> **Extract portability from proven behaviour without sacrificing the financial truth of the working system.**

```mermaid
flowchart LR
    PROD["Working Vertical System"] --> CHAR["Characterize Behaviour"]
    CHAR --> ASSUME["Find Hidden Assumption"]
    ASSUME --> BOUND["Extract Adapter / Strategy / Config"]
    BOUND --> ROUTE["Route Current Environment Through It"]
    ROUTE --> REC["Reconcile"]
    REC --> GEN["Adopt Generalized Path"]
```

The current environment remains the behavioural oracle.

---

## Near-term · Wiki and repository polish

With Documentation v2 frozen, the immediate documentation sequence is:

```text
Wiki
→ Wiki QA
→ repository metadata polish
```

Repository-facing metadata should then be aligned with the current platform:

```text
pyproject.toml
package.json
version_info.txt
GitHub description
topics
distribution-facing descriptions
```

The goal is consistency between what the code is and how the repository describes it.

---

## Coordinated system snapshots

The current snapshot utility protects DuckDB.

But operational authority now spans:

```text
Raw_Documents.sqlite
+
Personal_Finance_DB.duckdb
```

A stronger future snapshot model should treat those as one recoverable system bundle.

That would align backup semantics with current ownership.

---

## Deeper lineage

The Control Plane already knows:

```text
artifacts
payloads
sync state
runs
failures
configuration snapshots
execution logs
```

A future lineage model could normalize:

```text
run
→ artifacts
→ stages
→ Bronze partitions
→ Silver contracts
→ Gold contracts
```

Potential structures might include:

```text
run_artifacts
run_stages
run_outputs
lineage_edges
```

That should be added only when the operational value justifies the extra state.

---

## More source adapters

The largest portability constraint remains source specificity.

The desired direction is:

```text
New Institution
      ↓
Adapter / Extractor
      ↓
Canonical Financial Contracts
      ↓
Existing Engines
```

The downstream financial model should become increasingly indifferent to where the evidence originated.

---

## More behavioural strategies

Some variation is not configuration.

Potential examples include:

```text
different asset accounting behaviour
different tax jurisdiction methodology
different reconciliation policy
different withdrawal methodology
```

Those should become explicit strategies only when real variation exists.

Not before.

---

## Stronger assumption provenance

A useful future semantic layer could classify values as:

```text
OBSERVED
CONFIGURED
REFERENCE
FALLBACK
RECONCILED
ESTIMATED
SIMULATED
```

That could make the epistemic status of tax, broker reconciliation, market/reference data, and FIRE outputs even more inspectable.

This is future work, not current behaviour.

---

## AI comes after trustworthy data

My broader engineering interests include semantic/local-AI systems.

If Personal Finance ETL develops an AI interaction layer, the desired order is:

```mermaid
flowchart LR
    RAW["Messy Evidence"] --> MODEL["Reconciled Financial Model"]
    MODEL --> PROV["Explicit Provenance"]
    PROV --> SEM["Semantic Layer"]
    SEM --> AI["AI Interaction"]
```

Not:

```text
messy statements
→ LLM
→ hope
```

The financial model should remain the foundation.

---

## What is intentionally not on the roadmap

The project is not currently optimizing for:

```text
cloud-native multi-tenancy
microservice decomposition
institutional trading execution
universal global tax support
every possible risk metric
distributed processing for its own sake
```

Those can be valid requirements for different products.

They are not requirements of this one.

---

## The project as a convergence point

For me, Personal Finance ETL sits where several paths meet:

```mermaid
flowchart TB
    FIN["Finance / Chartered Accountancy"] --> PF["Personal Finance ETL"]
    DE["Data Engineering"] --> PF
    BI["BI / Analytics Engineering"] --> PF
    PY["Python Engineering"] --> PF
    ARCH["Software Architecture"] --> PF
    QUANT["Quantitative Modelling"] --> PF
    PROD["Product Engineering"] --> PF
```

The project does not need to claim those disciplines.

The repository contains the evidence.

---

## The final principle

The system exists for one practical reason:

> **I wanted a financial state I could trust enough to actually use.**

Everything else:

```text
Control Plane
DuckDB
Polars
FIFO
Monte Carlo
contracts
documentation
```

is engineering in service of that goal.

---

## End of the guided tour

You have now followed the platform from:

```text
WHY
 ↓
ARCHITECTURE
 ↓
DATA
 ↓
CONTROL
 ↓
FINANCIAL MODEL
 ↓
INVESTMENTS
 ↓
TAX
 ↓
WEALTH
 ↓
FIRE
 ↓
WAREHOUSE / BI
 ↓
RELIABILITY
 ↓
EXTENSIBILITY
 ↓
ENGINEERING DECISIONS
 ↓
PROJECT EVOLUTION
```

From here, the canonical `/docs` tree is the place to go deeper.

### Canonical docs

- [Documentation Portal](https://github.com/tks18/personal-finance-etl/blob/master/docs/README.md)
- [Project Overview](https://github.com/tks18/personal-finance-etl/blob/master/docs/about/project.md)
- [Roadmap](https://github.com/tks18/personal-finance-etl/blob/master/docs/about/roadmap.md)
- [About Me](https://github.com/tks18/personal-finance-etl/blob/master/docs/about/about-me.md)

### Navigation

**← [[Engineering Decisions|13-Engineering-Decisions]] · [[Home]]**
