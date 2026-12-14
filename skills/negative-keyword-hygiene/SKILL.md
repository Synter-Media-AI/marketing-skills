---
name: negative-keyword-hygiene
description: Mine search terms into phrase and exact negatives without duplicating existing lists or blocking converting queries. Use when search terms show irrelevant traffic.
---

# Negative keyword hygiene

## Steps

1. `run_tool` with `run_gaql_query` for the search term report: term, campaign, clicks, cost, conversions, last 90 days.
2. Pull existing negatives for the account and each campaign so new ones do not duplicate them.
3. Classify candidates: wrong intent, another brand, job or freebie searchers, wrong geography, competitor terms the account does not want.
4. Propose a level per term: campaign for single-campaign problems, shared list for repeated ones.

## Rules

- Match type matters: `EXACT` for a specific bad query, `PHRASE` only when the bad pattern repeats with variations, `BROAD` rarely.
- Never negative a term that converted in the window, even weakly. List those separately as "keep, watch".
- Minimum 15 clicks before a term qualifies, unless the term is obviously off-intent.
- Add with `add_negative_keywords`, then read the list back and confirm each term and level landed.

## Output

Table by term: clicks, cost, reason, match type, level. Then the count added per level, and a readback line proving it.
