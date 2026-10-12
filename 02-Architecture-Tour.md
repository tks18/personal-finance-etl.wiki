# 02 · Architecture Tour

The architecture makes more sense when viewed as **four cooperating spines** rather than one giant ETL arrow: an evidence spine, an analytical reconstruction spine, a decision-support spine, and an operational provenance spine.

The application remains local-first, but local does not mean simplistic. SQLite and DuckDB deliberately own different forms of truth; Polars owns vectorized transformation; stateful investment logic owns FIFO and reconciliation; numerical code owns stochastic simulation; CLI and Desktop remain adapters over one backend façade.

## The chapter in one picture

```mermaid
flowchart TB
    SRC["Evidence Spine"] --> CP["Control Plane"]
    CP --> BR["Bronze"]
    BR --> SIL["Canonical Silver"]
    SIL --> Q["Quant / Tax / Wealth"]
    Q --> GOLD["Gold Decisions"]
    CP -. provenance .-> Q
```

## The four architectural spines

**The four architectural spines** is easiest to understand as part of the wider architecture tour story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Frontend and backend boundary

**Frontend and backend boundary** is easiest to understand as part of the wider architecture tour story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Operational plane versus analytical plane

**Operational plane versus analytical plane** is easiest to understand as part of the wider architecture tour story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **operational plane versus analytical plane** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

```mermaid
flowchart LR
    CLI["CLI"] --> API["PersonalFinanceEngine"]
    GUI["Desktop"] --> API
    API --> PIPE["ETL Orchestrator"]
    PIPE --> DATA["Financial Engines"]
```

## Compute ownership

**Compute ownership** is easiest to understand as part of the wider architecture tour story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Financial-engine dependency order

**Financial-engine dependency order** is easiest to understand as part of the wider architecture tour story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Where state lives

**Where state lives** is easiest to understand as part of the wider architecture tour story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **where state lives** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## How to read the architecture

**How to read the architecture** is easiest to understand as part of the wider architecture tour story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Read the architecture by ownership

A useful architecture diagram is not a list of libraries. The more important question is **who owns which truth?**

| Responsibility | Owner |
| --- | --- |
| Historical source/run provenance | SQLite Control Plane |
| Persistent synchronized source-shaped state | DuckDB Bronze |
| Canonical financial facts | Silver producers / core transforms |
| FIFO, realized gains, reconciliation | Investment Quant |
| Tax normalization and tax-facing views | Tax Engine |
| Wealth and FIRE presentation | Presentation Engine |
| Decision-facing marts | Gold |
| Current analytical metadata | DuckDB Meta |

The architecture becomes much easier to reason about once each concern has one primary authority.

## Why the backend façade matters

CLI and Desktop do not each implement their own version of the financial pipeline. They route through `PersonalFinanceEngine`. This sounds mundane, but it prevents user-interface code from becoming a second orchestration layer.

```mermaid
flowchart TB
    CLI["CLI"] --> API["PersonalFinanceEngine"]
    DESK["Desktop"] --> API
    API --> VALID["Validate config/rules"]
    API --> ETL["ETLOrchestrator"]
    API --> BK["Snapshot / Restore"]
```

The UI can change without redefining financial semantics.

## Why the engines run in an order

The order is not aesthetic:

```text
canonical transformations
        ↓
Investment Quant
        ↓
Tax
        ↓
Wealth / Presentation
```

Tax depends on Quant realized events. Wealth depends on canonical household state plus investment/tax state. Reversing the order would not merely be inconvenient; it would change who is authoritative for financial facts.

## Architecture smell test

When extending the system, a useful test is:

1. Is a second component becoming authoritative for something already owned elsewhere?
2. Is presentation logic beginning to reconstruct financial state?
3. Is current analytical metadata being mistaken for historical provenance?
4. Is a source-specific quirk leaking into canonical consumers?
5. Is configuration being used to hide genuinely different behavior?

If the answer is yes, the architecture is probably being bent rather than extended.

## A worked mental model

When reading this part of the system, follow the same sequence every time:

1. **Start with evidence.** Identify what was directly observed or configured.
2. **Identify the canonical fact.** Determine how source-specific vocabulary is normalized.
3. **Identify reconstructed state.** Ask whether the system inferred holdings, lots, valuations, classifications, or scenarios.
4. **Find the independent challenge.** Broker state, cash balances, contract validation, or runtime checks may disagree with reconstruction.
5. **Follow the provenance.** Determine which run, identity, event, rule snapshot, or simulation context explains the output.
6. **Only then read the presentation.** Gold and Power BI are the end of the reasoning chain, not the beginning.

That sequence is intentionally repetitive across the Wiki because it is the core habit that makes the architecture understandable.

## Common misconceptions

- **Derived does not mean observed.** Reconstructed state can be deterministic and still remain derived.
- **A successful calculation is not automatically a trustworthy financial answer.** Grain, inputs, and ownership still matter.
- **Current analytical state is not historical operational truth.** DuckDB Meta and the SQLite Control Plane answer different questions.
- **Configuration is not harmless metadata.** Some settings change financial interpretation or stochastic behavior.
- **Presentation is not authority.** A Power BI measure cannot repair upstream semantic ambiguity without creating a second model.

## Where the abstraction stops

This Wiki intentionally stops before physical column-by-column contracts, complete algorithms, and every validation branch. Those belong in `/docs`, where the implementation is specified precisely. The Wiki's job is to leave the reader with a correct mental model and enough vocabulary to read those specifications without getting ambushed by terminology.

## Go deeper in `/docs`

- [System Architecture](../docs/architecture/system-architecture.md)
- [Warehouse Architecture](../docs/architecture/warehouse-architecture.md)

## Continue the journey

← **Previous:** [01 · Why This Exists](01-Why-This-Exists)
**Next:** [03 · Follow the Data](03-Follow-the-Data) →
