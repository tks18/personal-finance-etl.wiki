# 14 · Tax Evidence & Planning

The Tax Engine is deliberately evidence-first. It does not independently reconstruct investment gains, and it does not pretend to be a complete statutory filing engine. Its job is to normalize tax-relevant evidence and produce useful indicative views without hiding uncertainty.

## Two evidence streams

```mermaid
flowchart LR
    H["Household income ledger"] --> B["BaseEventsBuilder"]
    Q["Quant realized events"] --> B
    B --> E["f_Tax_Events"] --> G["Tax Gold"]
```

Household income contributes ledger-based tax evidence. Investment Quant contributes realized gain/loss evidence. Tax combines them; it does not recompute FIFO.

## Avoiding double counting

FinancialRules contains investment-related STCG/LTCG subcategory exclusions so ledger representations of investment income can be excluded when canonical Quant realized evidence already exists.

This is a semantic boundary, not a cosmetic filter. Without it, one economic event could appear twice in tax analytics.

## Evidence quality versus estimate availability

A tax event can require review and still carry an indicative amount or rate. `CHECK_REQUIRED` does not automatically mean “no estimate possible.”

That distinction matters because confidence in classification and ability to calculate an indicative financial amount are different questions.

## What the Tax Engine does not claim

It does not currently implement a complete statutory Indian income-tax liability calculation with every exemption, deduction, loss set-off, carry-forward rule and filing determination.

The outputs are preparation and decision-support evidence. That boundary is explicit so useful estimates do not acquire legal certainty by proximity to a table named Tax.

## The three Gold views

The current presentation layer publishes:

- `Tax_Year_Summary`
- `Tax_Income_Breakdown`
- `Tax_Reconciliation`

Together they answer “what tax-relevant evidence exists?”, “where did it come from?”, and “what requires reconciliation or review?” rather than “what exact statutory amount must be filed?”

## A tax event is a normalized interpretation

The canonical tax event gives different source types a shared shape: source identity, tax head/sub-head, period, amount, classification, evidence status and indicative estimate where available.

That normalization lets Gold summarize tax evidence without erasing where the event came from.

## Losses still matter

A realized loss is still tax-relevant evidence even if an indicative “tax due” calculation floors at zero. Economic gain/loss and estimated tax are separate fields/questions.

## Tax credits preserve sign convention

Household tax-credit evidence can retain the ledger's signed convention, including negative TDS amounts. The Tax layer should normalize semantics without casually flipping signs just to make a presentation table look intuitive.

## Reconciliation is informational

`Tax_Reconciliation` helps surface evidence quality and review needs. It is not a statutory reconciliation statement certified for filing.

## Why the boundary is valuable

A smaller Tax Engine with clear evidence ownership is easier to trust than a giant half-complete statutory engine. It can still support planning and review while being honest about what remains outside scope.

## Go deeper

- [Tax Methodology](https://github.com/tks18/personal-finance-etl/blob/master/docs/finance/tax-methodology.md)
- [Gold Contracts](https://github.com/tks18/personal-finance-etl/blob/master/docs/reference/gold-data-contracts.md)
- [Financial Rules](https://github.com/tks18/personal-finance-etl/blob/master/docs/configuration/financial-rules-reference.md)

---

← [[Home]] · [[Next through the guided tour|_Sidebar]]

---

## Continue the journey

← **Previous:** [07 · Cash Flow & Wealth](08-Cash-Flow-and-Wealth) · **Next:** [08 · FIRE & Planning](10-FIRE-and-Planning) →
