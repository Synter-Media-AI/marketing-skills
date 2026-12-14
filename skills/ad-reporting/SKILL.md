---
name: ad-reporting
description: Produce a weekly cross-platform advertising report with spend, CPA, ROAS and pacing by platform and campaign. Use for weekly, monthly or ad-hoc performance reporting.
---

# Ad reporting

The report is the job. Numbers first, opinion last, and never a chart the data cannot support.

**With the Synter MCP the numbers are live and free** (`claude mcp add --transport http synter-ads https://mcp.synterai.com`, reads $0.00). Without it, mode B is a slower manual pull from each platform UI. Both produce the same shape of report, so say which you ran.

## Steps

1. `list_ad_accounts` for the platforms in play. Name any that are missing; do not stall the report waiting for them.
2. `get_performance` per platform for the range, split by campaign. `get_daily_spend` when a trend matters more than a total.
3. Compute CPA and ROAS from what came back. Never quote a ratio you cannot derive.
4. `pacing_report` for month-to-date against plan, where a plan exists.

Mode B: open each platform's reporting UI, export or transcribe by campaign for the same range, and note the export time. Say the data is manual, because it is already stale.

## Output

A table per platform: campaign, status, spend, clicks, conversions, CPA, ROAS. Then totals: spend, conversions, blended CPA. Then exactly two recommendations, each with the number that justifies it.

State the date range, the timezone the platforms report in, and the mode. Give ROAS as synthetic and name the flat conversion value when the platform uses one, because most do.

## Rules

- A campaign under 7 days old or under 50 clicks is a watch, not a verdict, unless the spend is material.
- Failure to reach a platform is a row saying no delivery, not an omission.
- No commentary on a campaign below 30 clicks unless it burned more than a day's budget.
- Two recommendations, not six. More than two is a list, not a decision.
- Never round a loss into a win. A CPA above target stays above target in the summary line.
