---
name: wasted-spend-finder
description: Find spend with zero conversions and keywords that cannot pay for themselves, then stage a pause list for approval. Use on any account spending without return.
---

# Wasted spend finder

## Steps

1. `list_campaigns` on each connected platform, keeping enabled campaigns only.
2. `get_performance` at campaign and keyword level for the last 30 days.
3. Flag, in order of wasted amount: campaigns with spend and zero conversions past 2x target CPA, keywords with spend over 1.5x target CPA and zero conversions, and keywords with more than 100 clicks and no conversion.
4. Before any pause, run the pre-pause-analysis checks.

## Output

One table: entity, platform, spend, clicks, conversions, days live, and the reason it qualifies. Then a single total of recoverable spend.

Group the recommendation: pause now, watch another 7 days, or leave. Only the first group gets a pause call.

## Rules

- A campaign under 7 days old or under 50 clicks is a watch, not a pause.
- Check the learning phase before blaming the campaign.
- Pause with `pause_campaign`, then read the entity back and confirm status.
- Never pause the only campaign on a platform without saying so.
