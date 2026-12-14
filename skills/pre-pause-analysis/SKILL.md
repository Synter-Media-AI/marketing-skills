---
name: pre-pause-analysis
description: The checks that must pass before pausing anything, so a false negative does not kill a working campaign. Use before every pause.
---

# Pre-pause analysis

## Steps

1. How long has it been live, and is it still in the learning phase?
2. `diagnose_tracking` on the platform. If tracking is broken, fix that before judging performance.
3. `get_daily_spend` for the trend. A campaign that is improving is not a pause candidate.
4. Read the destination URL and confirm it loads and matches the ad.
5. Only then does CPA against target decide.

## Verdicts

- **Pause**: live past the learning window, tracking healthy, flat or worsening trend, CPA past 2x target with volume.
- **Throttle**: right CPA direction, wrong magnitude. Cut budget first.
- **Leave**: under 7 days, under 50 clicks, or CPA improving.

## Rules

- Never recommend pausing the only active campaign on a platform without saying so.
- State which check decided it, not just the verdict.
- After any pause, read the status back and confirm.
