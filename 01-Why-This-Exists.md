# Why This Exists

The project started from a boringly ordinary problem: **my financial life did not live in one system**.

Household transactions, Indian investments, US investments, mutual funds, market prices, FX rates, Tax-relevant activity, and planning assumptions all arrived with different grains, conventions, update cycles, and ideas about what a “balance” meant.

The interesting problem was never importing files.

It was deciding **what I was willing to call financial truth after those files disagreed**.

## A spreadsheet can store numbers. That is not the same as preserving evidence.

A workbook is excellent when the job is:

- inspect a statement;
- perform an ad-hoc calculation;
- reconcile a one-off difference;
- build a quick decision model.

The problem appears when the same calculations must be repeated month after month and still answer questions like:

> Where did this number come from?

> Which source file contributed it?

> Was it observed directly or reconstructed?

> Did a broker snapshot disagree with the reconstructed portfolio?

> Which Tax rule or planning assumption was active when this result was produced?

That is when the problem stops being “personal finance automation” and becomes a **small financial data platform**.

```mermaid
flowchart TD
    F["Fragmented evidence"] --> Q1["Can I normalize it?"]
    Q1 --> Q2["Can I identify it deterministically?"]
    Q2 --> Q3["Can I reconstruct state from it?"]
    Q3 --> Q4["Can I reconcile independent observations?"]
    Q4 --> Q5["Can I reproduce the result later?"]
    Q5 --> P["Financial platform"]
```

## The project is really about evidence

I think about the system in five layers of financial certainty.

| Layer | What it means | Example |
| --- | --- | --- |
| **Observed evidence** | What an external source or my own ledger actually supplied | broker trade, bank transaction, market price |
| **Canonical fact** | A normalized financial interpretation of evidence | purchase, sale, income, transfer |
| **Reconstructed state** | State inferred by deterministic processing | FIFO lots, historical holdings, realized events |
| **Analytical presentation** | Decision-ready summaries built from canonical state | Gold marts, Power BI measures |
| **Modeled future** | Assumption-driven forward scenarios | FIRE simulation, stochastic returns |

The distinction sounds philosophical until something disagrees.

Then it becomes the difference between:

> “the broker says 12 shares”

and:

> “my reconstructed transaction history says 11.5 shares.”

Those two statements should **coexist long enough to be reconciled**. One should not silently overwrite the other because matching numbers look prettier.

## Local-first is a design constraint, not a slogan

The application runs locally and keeps financial data under the user's control.

That choice shapes the architecture:

- SQLite is practical for durable operational history;
- DuckDB is excellent for local analytical workloads;
- Polars provides high-performance transformations without requiring a remote compute platform;
- Power BI can consume the local analytical layer;
- CLI and Desktop surfaces can operate the same engine without duplicating business logic.

```mermaid
flowchart LR
    U["Local source files"] --> APP["Personal Finance ETL"]
    APP --> SQL["SQLite\noperational history"]
    APP --> DDB["DuckDB\nanalytical state"]
    DDB --> BI["Power BI"]
    APP --> CLI["CLI"]
    APP --> GUI["Desktop"]
```

No remote service is required to decide what my own cost basis was. That feels like a reasonable baseline. 😄

## Finance forced the engineering to grow up

The project became more sophisticated because the financial questions became more demanding.

### “What do I own?”

Requires normalized investments and current valuations.

### “What did I actually earn?”

Requires cash-flow-aware return measures rather than price change alone.

### “Which acquisition lot did this sale consume?”

Requires deterministic FIFO state.

### “Why does reconstructed quantity differ from the broker?”

Requires reconciliation events and provenance.

### “What happened in INR after a USD investment gained locally but FX moved against me?”

Requires separate local-currency and reporting-currency semantics.

### “Am I on track for financial independence?”

Requires current wealth state, spending policy, future-return assumptions, and stochastic modeling.

Each new financial question exposed an architectural requirement.

```mermaid
flowchart LR
    Q["Financial question"] --> S["Required financial semantics"]
    S --> C["Data contract"]
    C --> A["Architecture"]
    A --> E["Engineering controls"]
```

## Why the system separates history from current state

A recurring theme in the project is that **current truth and historical truth are different products**.

DuckDB is optimized for the analytical state I want to query now.

The SQLite Control Plane remembers operational history:

- which run happened;
- which artifacts were discovered;
- what changed;
- which provider request failed;
- which simulation ran;
- how synchronization behaved;
- whether recovery was required.

That distinction is important enough to deserve its own chapter later.

## Why the project is intentionally opinionated

The system prefers:

- explicit grains;
- deterministic identity;
- typed boundaries;
- fail-closed behavior for important evidence gaps;
- financial rules separated from infrastructure settings;
- reconstruction that preserves uncertainty instead of hiding it;
- documentation that explains *why* the code is shaped this way.

Those choices create more ceremony than a quick script.

They also mean that when a number looks wrong six months later, there is usually somewhere sensible to investigate.

That trade is worth it.

## The first mental model

Everything that follows in this Wiki can be read through one sentence:

> **The system turns imperfect evidence into increasingly useful financial state without pretending the evidence was cleaner than it really was.**

The next question is obvious: if that is the goal, **what architecture keeps all those responsibilities from collapsing into one giant pipeline file?**

[[Next: Architecture Tour →|02-Architecture-Tour]]
