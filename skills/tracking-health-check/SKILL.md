---
name: tracking-health-check
description: Verify conversions actually fire, which actions are primary, and whether values are real or flat. Use before scaling, on a new connection, or when spend produces no conversions.
---

# Tracking health check

## Steps

1. `list_conversions` per platform. Note which actions are primary for bidding and which are observation only.
2. `diagnose_tracking` per platform for delivery, last-fire time and duplicate suspicion.
3. Flag each of these as pass or fail: a primary action exists, it fired in the last 48 hours, the value is variable rather than a flat placeholder, no two actions count the same event.

## Output

One row per platform per check, pass or fail, with the evidence that decided it. Then a verdict per platform: safe to scale, scale with care, or do not scale.

## Rules

- A pageview set as the primary action is a fail even if it fires reliably.
- A flat conversion value means reported ROAS is synthetic. Say so and give the value.
- Zero conversions on under 100 clicks is a volume problem, not a tracking fail. Say which.
- Do not change goals without approval; list the fix and who should apply it.
