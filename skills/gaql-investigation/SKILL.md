---
name: gaql-investigation
description: Run ad-hoc Google Ads queries for questions the standard reports cannot answer. Use for change history, auction insights, criterion-level detail.
---

# GAQL investigation

## Steps

1. State the question in one sentence and the fields that would answer it.
2. `run_tool` with `run_gaql_query` and the smallest field set that answers it. Always bound by date and by campaign where possible.
3. Read the cost of the query from the response and report rows returned.

## Rules

- Never `SELECT *` by habit; name fields.
- Always include a date range on metrics resources, or the query returns the lifetime and runs long.
- Cap at 1000 rows and say when it was capped.
- If the answer needs two queries, run them separately rather than joining in one.
- Report the query itself in a code block so it can be re-run.
