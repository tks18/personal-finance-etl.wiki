# 16 · Project Journey & What's Next

The project did not begin with a master plan for a Control Plane, deterministic lot identities, stochastic regimes, and coordinated database recovery. It grew by repeatedly encountering a real limitation and refusing to paper over it.

That history matters because it explains the architecture better than a changelog can. This final chapter closes the Wiki by connecting the project's evolution to its current maturity phase: fewer new features, more documentation, executable QA, validation, maintainability, and deliberate scope discipline.

## The chapter in one picture

```mermaid
flowchart LR
    SCRIPT["Personal scripts"] --> ETL["Repeatable ETL"]
    ETL --> WH["Warehouse"]
    WH --> CP["Control Plane"]
    CP --> QUANT["Quant + Reconciliation"]
    QUANT --> TAX["Tax"]
    TAX --> FIRE["Wealth / FIRE"]
    FIRE --> MAT["Maturity / QA"]
```

## How complexity accumulated

**How complexity accumulated** is easiest to understand as part of the wider project journey & what's next story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## The turning points

**The turning points** is easiest to understand as part of the wider project journey & what's next story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## What the system is now

**What the system is now** is easiest to understand as part of the wider project journey & what's next story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **what the system is now** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

```mermaid
flowchart TD
    NOW["Stable feature baseline"] --> DOC["Documentation"]
    NOW --> QA["Executable QA"]
    NOW --> VAL["Financial validation"]
    NOW --> MAINT["Maintainability"]
    NOW --> PERF["Evidence-driven performance"]
    DOC --> FUT["Selective future evolution"]
    QA --> FUT
    VAL --> FUT
```

## Why feature growth stopped

**Why feature growth stopped** is easiest to understand as part of the wider project journey & what's next story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## QA and financial validation

**QA and financial validation** is easiest to understand as part of the wider project journey & what's next story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Documentation as infrastructure

**Documentation as infrastructure** is easiest to understand as part of the wider project journey & what's next story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **documentation as infrastructure** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Scope discipline

**Scope discipline** is easiest to understand as part of the wider project journey & what's next story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## What may evolve later

**What may evolve later** is easiest to understand as part of the wider project journey & what's next story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

## Closing perspective

**Closing perspective** is easiest to understand as part of the wider project journey & what's next story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **closing perspective** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## The architecture was earned incrementally

The sequence was roughly:

```text
personal finance automation
→ repeatable ETL
→ analytical warehouse
→ durable operational memory
→ deterministic identities
→ investment reconstruction
→ reconciliation
→ tax evidence
→ stochastic planning
→ recovery / provenance
→ documentation and QA maturity
```

Each step solved a limitation exposed by actual use.

## Why the roadmap became smaller

Once the financial platform reached a stable feature baseline, adding more engines stopped being the obvious next move.

The highest-value work shifted toward:

- executable regression coverage,
- financial golden scenarios,
- failure injection,
- configuration fixture modernization,
- documentation QA,
- maintainability,
- measured performance,
- careful simplification.

That is not the project slowing down. It is the project becoming less impressed by feature count.

## What remains intentionally out of scope

The system is not trying to become:

- a universal statutory tax platform,
- a brokerage execution engine,
- a multi-tenant SaaS,
- a cloud data platform,
- an ERP,
- an institutional risk platform.

Those are different products with different trust boundaries.

## The closing mental model

Personal Finance ETL is best understood as a local financial evidence system with four connected responsibilities:

```mermaid
flowchart LR
    E["Preserve evidence"] --> R["Reconstruct state"]
    R --> D["Support decisions"]
    D --> P["Preserve provenance"]
    P --> E
```

The loop matters. Decisions are useful because state can be explained; state is trustworthy because evidence and provenance survive.

The project started with a month-end question. The mature version is still answering the same question, just with far fewer places for ambiguity to hide.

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

- [Project](../docs/about/project.md)
- [Roadmap](../docs/roadmap.md)

## Continue the journey

← **Previous:** [15 · Running & Exploring](15-Running-and-Exploring)
**You reached the end of the guided Wiki journey.**
