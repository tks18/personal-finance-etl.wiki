# 16 · Running & Exploring the System

You do not need to understand FIFO internals or the Control Plane event vocabulary before running the application. The public surfaces are intentionally simpler than the backend they control.

## Entry points

The package exposes two main launch styles:

```text
shan-fin              → desktop by default
shan-fin tkinter      → desktop
shan-fin-gui          → direct desktop entry point
shan-fin cli          → terminal interface
```

CLI options include configuration/rules selection, auto/cron execution, docs, snapshot and restore workflows.

## One backend, multiple surfaces

```mermaid
flowchart TB
    CLI["CLI"] --> E["PersonalFinanceEngine"]
    GUI["Desktop"] --> E
    E --> P["ETLOrchestrator"]
    E --> B["Snapshot / Restore"]
```

The interfaces do not implement separate finance engines. They are control surfaces over the same backend facade.

## First-run mental model

A working deployment needs valid operational Settings, valid FinancialRules, source/reference inputs compatible with the current adapters, and writable target locations.

A missing `config.toml` can still produce default Settings at parse time, but defaults are not magically runnable. Validation will reject missing required paths. Parseable and operational are different milestones.

## What a successful run produces

A successful run updates the coordinated application state:

- SQLite Control Plane operational history,
- DuckDB Bronze/Silver/Gold/Meta analytical state,
- run and simulation provenance,
- outputs ready for Power BI and application inspection.

The database pair should be treated as one application recovery unit even though the stores have different authority.

## Explore without memorizing everything

A good first exploration path is:

1. Run the application.
2. Open the Wiki Architecture Tour.
3. Inspect `/docs` only when a concept needs exact contracts.
4. Look at the Reference pages when you need a table/grain/column answer.
5. Use Developer docs before changing code.

There is no prize for learning canonical identity serialization before breakfast. The system will still be there after coffee.

## CLI modes

Terminal mode can run interactively or automatically. Cron mode implies auto behavior for unattended execution. The CLI also exposes documentation and snapshot/restore workflows.

The exact flags live in the Getting Started reference so this Wiki can focus on the operating model rather than duplicating command help.

## Desktop mode

The desktop surface provides configuration selection, execution status, recovery operations and integrated documentation. It shares the backend engine, so using the GUI does not change the financial model.

## After the first successful run

A useful exploration sequence is:

- inspect run status and artifact behavior,
- open DuckDB and look at Meta/contract tables,
- inspect a canonical Silver fact,
- compare it with a Gold decision view,
- follow one investment through purchase → lot → realized/reconciliation state,
- inspect the relevant `/docs` page when a field or invariant needs precision.

## When something fails

Start with the run failure context and execution log rather than repeatedly rerunning until the error disappears. The Control Plane is designed to preserve diagnostic history for exactly this reason.

For recovery issues, use the documented snapshot/restore path rather than manually mixing database files from different points in time.

## A good learning order

The project is large enough that reading source alphabetically is not a learning strategy. Start with this Wiki, use `/docs` to deepen one concept, and then open the source modules named by that specification.

That path mirrors the architecture: mental model first, contract second, implementation proof third.

## Go deeper

- [Getting Started](https://github.com/tks18/personal-finance-etl/blob/master/docs/getting-started/README.md)
- [Installation](https://github.com/tks18/personal-finance-etl/blob/master/docs/getting-started/installation.md)
- [Quick Start](https://github.com/tks18/personal-finance-etl/blob/master/docs/getting-started/quick-start.md)
- [CLI & Desktop](https://github.com/tks18/personal-finance-etl/blob/master/docs/getting-started/cli-and-desktop.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [15 · Configuration & Customization](14-Configuration-and-Customization) · **Next:** [12 · Project Journey & What's Next](16-Project-Journey-and-Whats-Next) →
