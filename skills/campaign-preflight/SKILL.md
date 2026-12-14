---
name: campaign-preflight
description: Dry-run a campaign build and check it before it can spend, including objective, bidding, geo, URL and tracking. Use on every new campaign before enabling.
---

# Campaign preflight

## Steps

1. Gather the brief: objective, platform, daily budget, geo, audience, landing URL.
2. `create_search_campaign`, `create_meta_campaign`, `create_pmax_campaign` or the platform equivalent with `dry_run: true`.
3. Check the payload against the list below and report every failure with the field name.

## Fails, every one of them blocking

- No geo target, or geo set to presence-only when the account needs residence.
- Campaign not creating `PAUSED`.
- Bidding without a target CPA or ROAS on a conversion campaign.
- Search network with Search Partners and display expansion on by default.
- Integer budget without a currency, or a budget under the platform minimum.
- Landing URL missing `utm_source`, `utm_medium` and `utm_campaign`.
- Primary conversion action missing or not firing.
- Ad copy over the platform character limits, or an asset count under the platform floor.

## Output

Pass or fail per check, then the exact corrected payload. Nothing is created until preflight is clean, and nothing is enabled until the operator says so.
