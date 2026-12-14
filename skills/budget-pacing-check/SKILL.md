---
name: budget-pacing-check
description: Month-to-date budget pacing against plan, flagging overspending campaigns and the projected end-of-month position. Use when checking pacing mid-month.
---

# Budget pacing check

## Steps

1. `user_budget_pacing_report` for the plan and current position.
2. `pacing_report` per platform for campaign-level detail behind any variance.
3. `get_daily_spend` for the last 14 days to separate a spike from a steady drift.

## Output

- Month-to-date spend against plan, as an amount and a percentage.
- Projected end-of-month at the current daily rate.
- Every campaign projected past its monthly budget, with the daily rate driving it.
- For each, one of: leave it, cap it to the budget, or shift budget from a named under-pacer.

## Rules

- Projections use the trailing 7-day average, not the month average, once a spike is detected.
- Never propose a budget change from a single day of data.
- Name the amount of the change, not a direction. "Cut $40/day" not "reduce".
- Anything the agent changes goes through the budget-change-guard skill.
