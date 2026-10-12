# 09 · Tax Evidence & Planning

The Tax Engine deliberately does **less** than a statutory filing engine and does that smaller job clearly. Household income evidence and Quant realized investment evidence are normalized into canonical tax events, with explicit exclusions preventing investment gains from being counted twice.

The result is evidence-first tax preparation and indicative estimation. It is designed to support review and planning, not to cosplay as the Income Tax Act in Python.

## The chapter in one picture

```mermaid
flowchart LR
    LED["Household Income Ledger"] --> BASE["Tax Event Builder"]
    QUANT["Quant Realized Events"] --> BASE
    EX["Investment exclusions"] --> BASE
    BASE --> TAX["f_Tax_Events"]
    TAX --> GOLD["Tax Gold Views"]
```

## Why Tax is downstream of Quant

**Why Tax is downstream of Quant** is easiest to understand as part of the wider tax evidence & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Tax illustrates the ownership rule particularly well: Quant owns investment realization because FIFO determines which acquisition basis was consumed. Tax consumes that realized evidence, classifies and normalizes it, and produces planning views. Rebuilding FIFO inside Tax would create two authorities for the same economic event, which is exactly the sort of cleverness that becomes expensive later.

## Ledger evidence

**Ledger evidence** is easiest to understand as part of the wider tax evidence & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Tax illustrates the ownership rule particularly well: Quant owns investment realization because FIFO determines which acquisition basis was consumed. Tax consumes that realized evidence, classifies and normalizes it, and produces planning views. Rebuilding FIFO inside Tax would create two authorities for the same economic event, which is exactly the sort of cleverness that becomes expensive later.

## Investment exclusions

**Investment exclusions** is easiest to understand as part of the wider tax evidence & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Tax illustrates the ownership rule particularly well: Quant owns investment realization because FIFO determines which acquisition basis was consumed. Tax consumes that realized evidence, classifies and normalizes it, and produces planning views. Rebuilding FIFO inside Tax would create two authorities for the same economic event, which is exactly the sort of cleverness that becomes expensive later.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **investment exclusions** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

```mermaid
flowchart TD
    EVENT["Tax-relevant event"] --> CLASS["Classification"]
    CLASS --> QUALITY["Evidence quality"]
    QUALITY --> EST["Indicative estimate"]
    EST --> REVIEW["Planning / review"]
```

## Tax-event normalization

**Tax-event normalization** is easiest to understand as part of the wider tax evidence & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Tax illustrates the ownership rule particularly well: Quant owns investment realization because FIFO determines which acquisition basis was consumed. Tax consumes that realized evidence, classifies and normalizes it, and produces planning views. Rebuilding FIFO inside Tax would create two authorities for the same economic event, which is exactly the sort of cleverness that becomes expensive later.

## Evidence quality

**Evidence quality** is easiest to understand as part of the wider tax evidence & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Tax illustrates the ownership rule particularly well: Quant owns investment realization because FIFO determines which acquisition basis was consumed. Tax consumes that realized evidence, classifies and normalizes it, and produces planning views. Rebuilding FIFO inside Tax would create two authorities for the same economic event, which is exactly the sort of cleverness that becomes expensive later.

## Indicative estimates

**Indicative estimates** is easiest to understand as part of the wider tax evidence & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Tax illustrates the ownership rule particularly well: Quant owns investment realization because FIFO determines which acquisition basis was consumed. Tax consumes that realized evidence, classifies and normalizes it, and produces planning views. Rebuilding FIFO inside Tax would create two authorities for the same economic event, which is exactly the sort of cleverness that becomes expensive later.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **indicative estimates** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Three decision views

**Three decision views** is easiest to understand as part of the wider tax evidence & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Tax illustrates the ownership rule particularly well: Quant owns investment realization because FIFO determines which acquisition basis was consumed. Tax consumes that realized evidence, classifies and normalizes it, and produces planning views. Rebuilding FIFO inside Tax would create two authorities for the same economic event, which is exactly the sort of cleverness that becomes expensive later.

## What is deliberately out of scope

**What is deliberately out of scope** is easiest to understand as part of the wider tax evidence & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Tax illustrates the ownership rule particularly well: Quant owns investment realization because FIFO determines which acquisition basis was consumed. Tax consumes that realized evidence, classifies and normalizes it, and produces planning views. Rebuilding FIFO inside Tax would create two authorities for the same economic event, which is exactly the sort of cleverness that becomes expensive later.

## Worked tax lineage

**Worked tax lineage** is easiest to understand as part of the wider tax evidence & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Tax illustrates the ownership rule particularly well: Quant owns investment realization because FIFO determines which acquisition basis was consumed. Tax consumes that realized evidence, classifies and normalizes it, and produces planning views. Rebuilding FIFO inside Tax would create two authorities for the same economic event, which is exactly the sort of cleverness that becomes expensive later.

| Question | Teaching lens |
| --- | --- |
| What is being protected? | The financial or operational meaning behind **worked tax lineage** |
| What should remain explicit? | Authority, grain, provenance, and failure behavior |
| What should not be inferred? | A stronger guarantee than the implementation actually provides |

## Common misconceptions

**Common misconceptions** is easiest to understand as part of the wider tax evidence & planning story rather than as an isolated feature. The system keeps the boundary explicit because financial meaning becomes fragile when evidence, reconstruction, presentation, and operational history are allowed to collapse into the same layer.

The practical question is not merely *can the software calculate this?* It is *what evidence supports the calculation, what grain does the answer describe, which component owns the interpretation, and can the result be explained after the fact?* Personal Finance ETL repeatedly favors explicit ownership over convenient ambiguity.

This is also where the local-first design earns its complexity. The application can preserve source history, rebuild analytical state, and expose decision-ready outputs without outsourcing trust to a remote service. Local does not remove the need for architecture; if anything, it removes the excuse to hide the architecture behind somebody else's platform.

Tax illustrates the ownership rule particularly well: Quant owns investment realization because FIFO determines which acquisition basis was consumed. Tax consumes that realized evidence, classifies and normalizes it, and produces planning views. Rebuilding FIFO inside Tax would create two authorities for the same economic event, which is exactly the sort of cleverness that becomes expensive later.

## Why investment exclusions exist

A household ledger may contain categories that resemble capital gains while Quant already produces canonical realized investment events.

If both are admitted into Tax without a boundary:

```text
ledger investment income
+
Quant realized gain
=
double-counted tax evidence
```

FinancialRules therefore identifies investment-related STCG/LTCG ledger subcategories that should be excluded when Quant owns the realization evidence.

## Evidence quality and estimated amount are different dimensions

An event can require review while still carrying a useful indicative estimate.

That is why `CHECK_REQUIRED` does not necessarily mean “erase the amount.” It means the evidence/classification deserves human attention.

## Tax event lineage

```mermaid
flowchart LR
    BUY["Purchase evidence"] --> LOT["FIFO lot"]
    SALE["Sale evidence"] --> REAL["Realized event"]
    LOT --> REAL
    REAL --> TAX["Tax event"]
    TAX --> YEAR["Year summary"]
    TAX --> BREAK["Income breakdown"]
    TAX --> RECON["Tax reconciliation"]
```

The chain lets a planning number be traced back toward the economic event that created it.

## What the Tax Engine deliberately does not promise

It is not a complete statutory engine for every deduction, exemption, loss-set-off rule, carry-forward rule, surcharge, cess, filing form, or jurisdictional edge case.

That scope boundary is healthy. A narrower evidence-first engine with explicit limitations is more trustworthy than a “complete tax calculator” whose completeness exists mainly in the README.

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

- [Tax Methodology](../docs/finance/tax-methodology.md)
- [Silver Data Contracts](../docs/reference/silver-data-contracts.md)

## Continue the journey

← **Previous:** [08 · Cash Flow & Wealth](08-Cash-Flow-and-Wealth)
**Next:** [10 · FIRE & Planning](10-FIRE-and-Planning) →
