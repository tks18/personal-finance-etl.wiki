# Project Journey & What's Next

Personal Finance ETL did not begin as an architecture exercise.

It began as a practical attempt to understand my own financial data.

The architecture grew because the **questions kept exposing new engineering requirements**.

## Phase 1: consolidate the mess

The earliest problem was fragmentation.

Different financial sources had different structures and update patterns.

The first win was simply getting them into one repeatable processing flow.

## Phase 2: make the flow reproducible

Once the pipeline mattered, rerunning it safely mattered.

That led naturally to:

- stable processing;
- schema discipline;
- incremental ingestion;
- persistent evidence;
- deterministic identity.

## Phase 3: stop treating finance as generic data

The project became much more interesting when the model started expressing actual financial concepts:

```text
cash flow
wealth
lots
realized events
benchmarks
FX
Tax evidence
FIRE
```

This is where finance knowledge and software/data engineering stopped being separate tracks.

## Phase 4: provenance became a first-class problem

As the system grew, “what is the latest table?” was no longer enough.

I needed to know:

- what ran;
- which source artifact changed;
- what the provider returned;
- what became durable;
- what failed;
- what could be replayed.

That led to the Control Plane and a much stronger operational model.

## Phase 5: reconstruction needed reconciliation

Deterministic investment reconstruction solved one class of problems and revealed another:

> A reproducible answer can still disagree with independent evidence.

That led to explicit reconciliation state rather than forcing one source to win silently.

## Phase 6: reliability became architecture

Once the application was processing real personal financial data, backup/recovery, cross-store commit state, stale runs, and snapshots stopped being “ops features.”

They became part of financial trust.

## Phase 7: the codebase itself needed stronger boundaries

As capabilities grew, package ownership, typed contracts, composition, testing, and public APIs became important enough to enforce directly.

```mermaid
flowchart LR
    SCRIPT["Useful script"] --> PIPE["Repeatable ETL"]
    PIPE --> PLATFORM["Financial data platform"]
    PLATFORM --> DOMAIN["Financial domain engine"]
    DOMAIN --> REL["Reliable local product"]
    REL --> ENG["Explicit engineering system"]
```

The interesting part is that none of those stages were planned as a résumé checklist.

They were responses to real constraints.

## Documentation became another engineering surface

As the codebase matured, source alone stopped being a sufficient explanation of the system.

The documentation architecture now deliberately separates:

```text
README = SHOW
Wiki   = TEACH
/docs  = SPECIFY
Code   = PROVE
```

This Wiki is the teaching layer of that system.

## What comes next?

The architecture is intentionally stable now.

That changes the roadmap philosophy.

The next feature should not exist because an empty roadmap looks emotionally incomplete.

A future change should have a trigger.

```mermaid
flowchart TD
    IDEA["New idea"] --> NEED{"Real trigger?"}
    NEED -->|correctness gap| BUILD["Prioritize"]
    NEED -->|reliability gap| BUILD
    NEED -->|observed bottleneck| BUILD
    NEED -->|real financial requirement| BUILD
    NEED -->|new source variation| BUILD
    NEED -->|just shiny| PARK["Park it peacefully"]
```

## Likely future directions

The project can still evolve in areas such as:

- new financial requirements;
- new source integrations;
- carefully justified ML/semantic capabilities;
- performance improvements based on real profiling;
- richer analytics where they add decision value;
- stronger QA as new edge cases appear.

The important word is **justified**.

## What I want the project to remain

Even as features evolve, the core principles should stay recognizable:

- local-first;
- evidence-aware;
- financially explicit;
- deterministic where history should be deterministic;
- probabilistic only where the problem itself is uncertain;
- honest about limitations;
- testable;
- inspectable;
- fun enough that I still want to maintain it. 😄

## The project in one sentence

> **I built a local financial data platform that treats provenance, reconstruction, reconciliation, and planning as engineering problems rather than spreadsheet side effects.**

That is the end of the guided tour.

From here, the best next step depends on what you want:

- return to [[Home]] for another conceptual route;
- open the [canonical `/docs`](https://github.com/tks18/personal-finance-etl/blob/master/docs/README.md) for implementation depth;
- return to the [repository README](https://github.com/tks18/personal-finance-etl) for the project showcase.

And if you made it through the entire Wiki: welcome to the financial engineering rabbit hole. 🐇📚
