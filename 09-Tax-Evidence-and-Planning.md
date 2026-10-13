# 09 · Tax Evidence & Planning

The Tax Engine has a deliberately narrow job: turn tax-relevant household and investment evidence into a canonical event layer and decision-facing summaries. It is **not** a full statutory income-tax engine, and that boundary is one of its strengths.

## Two evidence streams meet in Tax

```mermaid
flowchart LR
    HH["Household income ledger"] --> BASE["Tax event builder"]
    Q["Quant realized events"] --> BASE
    RULES["FinancialRules"] --> BASE
    BASE --> EVT["f_Tax_Events"]
    EVT --> GOLD["Tax Gold views"]
```

Household evidence contributes non-investment tax events. Quant contributes realized investment events because FIFO and disposed basis have already been established there.

## Why investment exclusions are necessary

The household ledger can contain categories that resemble capital gains. If those rows and Quant realized events both enter Tax, one economic gain can be counted twice.

FinancialRules therefore define investment-related STCG/LTCG exclusions for ledger evidence where Quant is authoritative.

```mermaid
flowchart TD
    LEDGER["Ledger tax-like rows"] --> FILTER{"Investment realization already owned by Quant?"}
    FILTER -->|yes| EX["Exclude from ledger tax evidence"]
    FILTER -->|no| KEEP["Keep"]
    QUANT["Quant realized events"] --> UNION["Canonical TaxEvents"]
    KEEP --> UNION
```

This is a domain-ownership rule, not a convenience filter.

## TaxEvents normalize evidence before summarizing it

A canonical TaxEvent can carry classification, financial year, amount, taxability/method context, source identity, and evidence-quality status.

The important move is that Gold summaries consume this normalized event universe rather than reinterpreting raw household or investment tables independently.

## `CHECK_REQUIRED` and estimate availability are separate ideas

An event can need human review while still carrying an indicative estimate.

That is intentional. Evidence quality answers “how confident are we in classification/completeness?” Estimate availability answers “can the current methodology produce a useful planning amount?”

Conflating those would either hide uncertainty or throw away useful information.

## Tax lineage remains connected to investment history

```mermaid
flowchart LR
    BUY["Purchase"] --> LOT["FIFO lot"]
    SALE["Sale"] --> REAL["Realized event"]
    LOT --> REAL
    REAL --> TAX["TaxEvent"]
    TAX --> Y["Tax Year Summary"]
    TAX --> B["Income Breakdown"]
    TAX --> R["Tax Reconciliation"]
```

That lineage is one reason Tax should not recalculate investment gains. The economic event already has an authoritative history.

## The three Gold views answer different questions

- **Tax Year Summary**: what is the high-level tax-facing picture by financial year?
- **Tax Income Breakdown**: what income/event categories drive that picture?
- **Tax Reconciliation**: where does tax evidence require review or comparison?

These are planning and evidence views, not filing forms.

## What the engine deliberately does not model

The current Tax Engine does not claim complete statutory treatment of every deduction, exemption, loss set-off, carry-forward rule, surcharge, cess, filing form, or jurisdictional edge case.

That is not an embarrassing TODO hidden in the basement. It is an explicit product boundary.

A smaller evidence-first engine with visible limitations is more useful than a “complete tax calculator” whose completeness exists mainly in marketing copy.

## Tax is downstream, but it feeds wealth back

Tax does not end at a tax dashboard. Estimated exposure can inform after-tax wealth and planning.

```mermaid
flowchart LR
    REAL["Realized / unrealized investment state"] --> TAX["Tax evidence / estimates"]
    TAX --> AT["After-tax wealth"]
    AT --> FIRE["Planning"]
```

That makes Tax part of the financial state model without turning it into the owner of every financial calculation.

## Go deeper

- [Tax Methodology](../docs/finance/tax-methodology.md)
- [Financial Rules Reference](../docs/configuration/financial-rules-reference.md)

## Continue

← **Previous:** [08 · Cash Flow & Wealth](08-Cash-Flow-and-Wealth)  
**Next:** [10 · FIRE & Planning](10-FIRE-and-Planning) →
