---
name: valuation-scan-cn-a-ah
description: Deprecated legacy skill. Apply the A-share or A/H valuation-pressure contract for one verified non-financial issuer. Use after valuation-scan routing; verified A/H issuers require both A-price and H-price views.
---

# A-share and A/H Valuation Scan: Public Contract

> **Deprecated · 2026-12-12.** This legacy copy is retained for existing installations. Development has moved to [valuation-scan-runtime](https://github.com/archerswufeopenclaw-oss/valuation-scan-runtime) (private, access required).

## Purpose

Produce a fast CNY pressure-screen card for one verified A-share or A/H-listed non-financial issuer.

This is a screening contract, not a filing-reconciliation workflow, target-price model, full DCF, or buy/sell recommendation.

## Identity boundary

The execution adapter accepts an explicit six-digit A-share symbol or a verified company-name resolution. A pure Hong Kong listing is a capability boundary unless a private executor supplies the required consolidated financial inputs.

A small verified A/H identity map may override issuer-name matching when the legal issuer uses materially different A- and H-market names. Symbol-level evidence takes precedence over fuzzy name similarity; ambiguous unmatched candidates remain unresolved.

Banks, insurers, and securities firms are outside this industrial-company cash-flow bridge unless a separate contract is provided.

## Calculation contract

For an annual row:

```text
Owner FCFF proxy = operating cash flow - long-term construction spending
```

For a cumulative interim row, use a period bridge:

```text
TTM component = latest YTD + prior FY - prior same YTD
TTM FCFF = TTM operating cash flow - TTM long-term construction spending
```

Use the interim bridge only when its period ends after the latest complete fiscal year. An older interim TTM must not replace a newer complete annual result. Do not annualize a single quarterly or half-year cumulative value. If the bridge is unavailable, use the latest complete fiscal year and label the fallback.

The lightweight Operating EV combines total equity market value with debt-like liabilities, leases, minority interests, preferred/perpetual instruments, and cash-like deductions. Missing required inputs remain `partial`; optional zero defaults must remain visible in provenance.

Do not deduct the broad other-current-assets balance from EV as though it were entirely financial assets. Cash-like deductions must use separately identified eligible items. When preferred and perpetual instruments are included, do not add the aggregate other-equity-instruments balance again.

Historical pressure compares the bounded implied five-year Owner FCFF CAGR with the lowest valid Revenue, NOPAT, and Owner FCFF three-year/five-year CAGR reference. Invalid or non-positive endpoints are excluded rather than changed to zero.

The frozen ruler is five explicit years, a 10% discount rate, and 0% terminal growth. A gap of at most 2% is `light`; above 2% through 8% is `explainable`; above 8% through 15% is `stretched`; above 15% is `high_pressure`.

## A/H price views

For an A/H issuer:

- use separately verified issued A- and H-share counts;
- use one shared consolidated Owner FCFF and historical reference;
- render A-price and H-price Operating EV, Yield, implied five-year CAGR, gap, and pressure separately;
- treat the two values as alternative whole-company price views, never as additive market values;
- do not use book-value share-capital fields as a share count.

The card may retain a combined market-value calculation for internal audit compatibility, but it must not be the human-facing headline.

## FX dates and incomplete views

Prefer a historical HKD/CNY rate for the H-price date. If that rate is unavailable, a timestamped spot quote on the same Hong Kong calendar day may be used. Retain its source timestamp, actual date, and rate type; identify spot FX and its date in the card. Never substitute the request date or retrieval time for a missing source date, or label a spot quote as a historical close.

Missing or date-mismatched FX leaves the H-price EV, Yield, implied growth, and pressure conclusion unformed. Preserve an independently valid A-price view and shared financial inputs, with an overall `partial` status. Show the actual A- and H-price dates when they differ; do not imply that both views use the same trading instant.

## Output boundary

Return one `valuation_scan_terminal_receipt_v2` object with a deterministic Chinese `markdown_v1` presentation. Bold the `隐含 5Y Owner FCFF CAGR` heading and both A- and H-price values. End the card with the H symbol and result status. Keep source names, raw rows, credentials, local paths, adapter details, and detailed status reason codes outside the public presentation.

For a single A-share card, use the same Chinese pressure labels, hundred-million CNY amounts, percentage ratios, historical comparison, and explicit result status. Internal metric keys and raw decimal ratios do not belong in the card.

## Prohibitions

- No target price, fair value, or investment recommendation.
- No invented share count, FX rate, or historical CAGR.
- No silent fallback that hides a missing or partial input.
- No filing, transcript, or broader research workflow.
