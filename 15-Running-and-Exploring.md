# 15 · Running & Exploring

After all the architecture, the application still needs to be usable. Personal Finance ETL exposes CLI and Desktop interfaces over the same backend so operating style can change without changing financial semantics.

## Entry points

```mermaid
flowchart LR
    CMD["shan-fin"] --> GUI["Desktop default"]
    CMD --> CLI["shan-fin cli"]
    GUI2["shan-fin-gui"] --> GUI
    CLI --> API["PersonalFinanceEngine"]
    GUI --> API
```

The default `shan-fin` entry point opens the Desktop interface. Terminal workflows use the explicit `cli` subcommand. `shan-fin-gui` provides a direct GUI launcher.

## Parseable configuration is not runnable configuration

Settings can be constructed with defaults, but the pipeline still validates required paths and dependencies before running.

```text
Pydantic model exists
        ≠
source environment is ready
```

This distinction prevents “config loaded successfully” from being mistaken for “the application can find your financial evidence.”

## A successful run creates coordinated state

```mermaid
flowchart TD
    CFG["Settings + FinancialRules"] --> RUN["Run"]
    RUN --> CP["SQLite Control Plane"]
    RUN --> WH["DuckDB warehouse"]
    CP --> NEXT["Operational memory for next run"]
    WH --> BI["Power BI / analysis"]
```

Future runs therefore begin with history: known artifacts, prior synchronization, previous runs, and persistent Bronze state.

## CLI is the automation surface

CLI options support configuration/rules selection, automatic/headless execution, cron-oriented behavior, documentation access, snapshots, and restores.

Automation still uses the same engine. There is no “lite” financial pipeline hiding behind cron mode.

## Desktop is an orchestration surface, not a second backend

The Desktop app adds interaction, preferences, progress/status handling, and integrated documentation. Financial work remains in backend processes rather than being reimplemented in UI callbacks.

That separation also keeps long-running work from turning the interface into a frozen rectangle of regret.

## Snapshots and restores are available from the same backend

Whether initiated from CLI or Desktop, backup/recovery operations use the shared engine and the same coordinated database semantics described in the reliability chapter.

## Documentation is packaged into the product

The docs manifest lets the application expose the same Markdown knowledge base used in the repository.

```mermaid
flowchart LR
    MD["/docs Markdown"] --> MAN["docs/manifest.json"]
    MAN --> CLI["CLI docs"]
    MAN --> GUI["Desktop docs"]
    MD --> GH["GitHub"]
```

Yes, the documentation architecture has an architecture. At this point resisting the recursion would only make it stronger. 😄

## When a run fails

The useful first question is not “which line threw?” but “which lifecycle stage owned the failure?”

- configuration / source discovery;
- extraction;
- Bronze synchronization;
- canonical transformation;
- financial engine;
- publication;
- commit;
- recovery.

The Control Plane and logs preserve the context needed to narrow that search.

## Where to explore next

If you want to **use** the application, Getting Started is the operational source of truth. If you want to **understand** a financial result, follow the Wiki chapter for that domain. If you want exact contracts or algorithms, drop into `/docs`.

## Go deeper

- [Quick Start](../docs/getting-started/quick-start.md)
- [CLI and Desktop](../docs/getting-started/cli-and-desktop.md)
- [Configuration](../docs/configuration/README.md)

## Continue

← **Previous:** [14 · Configuration & Customization](14-Configuration-and-Customization)  
**Next:** [16 · Project Journey & What's Next](16-Project-Journey-and-Whats-Next) →
