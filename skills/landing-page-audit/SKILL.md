---
name: landing-page-audit
description: Check ad-to-landing-page message match, CTA path and load problems. Use when clicks are cheap and conversions are not.
---

# Landing page audit

## Steps

1. `list_landing_pages` for the pages in use.
2. For each, compare the ad headline promise with the page headline. Flag mismatch of offer, audience or price.
3. Check: form fields against the offer, CTA above the fold, mobile tap targets, one primary action.
4. Note load weight signals and any redirect chain.

## Output

Per page: match verdict, the specific mismatch, and the smallest edit that fixes it. Rank by spend on the traffic landing there.

## Rules

- High CTR with zero conversions points here, not at creative. Say so explicitly.
- No redesign proposals; name the smallest change.
- Confirm the page loads at all before analysing it.
