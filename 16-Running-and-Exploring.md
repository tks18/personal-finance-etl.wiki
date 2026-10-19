# Running & Exploring

After all the architecture, the actual user experience should be much simpler:

> configure the local environment, run the engine, inspect the outputs, and explore the financial state.

The complexity belongs inside the system, not in the first-run ritual.

## Install through the Python package workflow

The package exposes application entry points for CLI and Desktop usage.

The canonical installation instructions live in the Getting Started docs because dependency/setup details can evolve independently of this teaching page.

## The CLI is the operational surface

The CLI is useful for:

- running pipelines;
- operational workflows;
- documentation access;
- repeatable terminal-driven execution.

It is a presentation layer over the same application engine used elsewhere.

## Desktop is another view of the same system

The Desktop application provides a local GUI for users who prefer a visual operational experience.

```mermaid
flowchart LR
    CLI["CLI"] --> ENG["PersonalFinanceEngine"]
    GUI["Desktop"] --> ENG
    ENG --> APP["Application use cases"]
```

That means the interfaces should agree on financial behavior because neither owns it.

## Documentation is part of the application

The repository includes a docs manifest and renderer used by the application surfaces.

The manifest now mirrors the canonical documentation journey:

```text
Overview
→ Getting Started
→ Architecture
→ Finance
→ Reference
→ Configuration
→ Developer
→ About
→ Roadmap
```

This is intentionally the same knowledge architecture used in the repository docs.

The docs are not an external PDF that becomes stale immediately after release. They are part of the product surface.

## A normal operating loop

```mermaid
flowchart TD
    CFG["Configure sources / policy"] --> RUN["Run pipeline"]
    RUN --> CP["Inspect operational result"]
    RUN --> DDB["Inspect analytical state"]
    DDB --> BI["Explore in Power BI"]
    DDB --> UI["CLI/Desktop summaries"]
    CP --> FIX{"Issue?"}
    FIX -->|yes| DOCS["Use docs / recovery / provenance"]
    FIX -->|no| DONE["Use financial outputs"]
```

## When something looks wrong

Start by asking which kind of truth is wrong.

### Source evidence looks wrong

Inspect source/provider and Bronze/provenance.

### Canonical finance looks wrong

Inspect Silver transforms and domain semantics.

### Reconstructed holdings look wrong

Inspect FIFO/reconciliation and independent observations.

### Gold/BI looks wrong

Inspect grain/additivity and upstream canonical state before fixing the dashboard.

### Run state looks wrong

Inspect the Control Plane and lifecycle/recovery status.

This diagnostic framing is far more useful than “the dashboard number is weird.”

## Where to go deeper

- [Getting Started docs](https://github.com/tks18/personal-finance-etl/tree/master/docs/getting-started) for installation and operational instructions.
- [Architecture docs](https://github.com/tks18/personal-finance-etl/tree/master/docs/architecture) for system mechanics.
- [Finance docs](https://github.com/tks18/personal-finance-etl/tree/master/docs/finance) for methodology.
- [Reference docs](https://github.com/tks18/personal-finance-etl/tree/master/docs/reference) for exact schemas/contracts.
- [Developer docs](https://github.com/tks18/personal-finance-etl/tree/master/docs/developer) for extensions and delivery engineering.

## The final question is not how to run it

It is how the project ended up here, what the evolution taught, and what kinds of future changes are still worth making now that the architecture is stable.

[[Next: Project Journey & What's Next →|17-Project-Journey-and-Whats-Next]]
