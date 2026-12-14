---
name: creative-refresh
description: Detect creative fatigue from CTR decay and frequency, generate replacements, and upload them paused. Use when CTR falls while CPM holds.
---

# Creative refresh

## Steps

1. `get_performance` by ad for 28 days, plus frequency.
2. Flag ads with a CTR drop over 25% week on week, or frequency over 3.5, or reach saturation.
3. `generate_image` with the winning angle from the surviving ads, three variants.
4. `upload_image`, then attach as new ads, paused.

## Rules

- Frequency rising with CTR flat is audience saturation, not creative fatigue. Refresh the audience, not the asset.
- Low CTR with low CPM is a weak hook. Low CTR with high CPM is audience mismatch. Different fixes.
- Keep the top-performing asset running; never replace everything at once.
- Name the fatigued ads and their CTR numbers in the report.
