---
name: weekly-report
description: Cross-platform ad report with spend, clicks, conversions, CPA and ROAS by platform and campaign. Use for weekly, monthly or ad-hoc performance reporting.
---

# Weekly report

## Inputs

Ask for the date range if it is missing. Default to the last 7 days and say so.

## Steps

1. `list_ad_accounts` to see which platforms are connected. Name any that are missing and report across the rest; do not stall.
2. `get_performance` per platform with the requested range, split by campaign.
3. `get_daily_spend` when a trend matters more than a total.
4. Compute CPA and ROAS from the returned numbers. Never quote a ratio the tool did not give you and you cannot derive.

## Output

A table per platform: campaign, status, spend, clicks, conversions, CPA, ROAS. Then three lines: total spend, total conversions, blended CPA. Then the two changes worth considering, each with the number that justifies it.

State the exact date range and the timezone the platforms report in.

## Rules

- Label ROAS as synthetic when the platform uses a flat conversion value, and give the per-conversion value used.
- No commentary on campaigns below 30 clicks unless the spend is material.
- If a platform returns nothing, say "no delivery" rather than omitting the row.
