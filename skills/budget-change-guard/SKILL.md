---
name: budget-change-guard
description: Change a campaign budget safely within the 2x single-call ceiling and prove the new value with a readback. Use for any budget increase or decrease.
---

# Budget change guard

## Steps

1. Read the current budget with `list_campaigns` and record it.
2. Compute the new daily budget. If the ratio is over 2.0x, either split the change into steps or say it will be clamped.
3. `update_campaign_budget`, then `run_tool` with `get_ad_readback` for the campaign.
4. Compare the readback to the requested value. Only report success when they match.

## Rules

- Increases over 20% inside a learning phase get a warning, not a block.
- Decreases never take a campaign under the platform minimum; quote the minimum.
- A clamped or rejected change is reported as clamped or rejected, with the reason.
- Batch changes to one platform into one approval, listing every campaign and amount.
