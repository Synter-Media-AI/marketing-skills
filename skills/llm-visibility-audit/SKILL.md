---
name: llm-visibility-audit
description: Check whether AI answer engines cite the domain and what blocks them, covering crawler access, schema and llms.txt. Use for AI search visibility work.
---

# LLM visibility audit

## Steps

1. `get_llm_visibility` for the domain.
2. Check crawler access for the major answer engines, `llms.txt` presence, JSON-LD coverage and entity consistency.
3. Compare against the two closest competitors.

## Output

A score per check with the evidence, then the three highest-value fixes in order.

## Rules

- A blocked crawler outranks every content fix. Report it first.
- Distinguish "not cited" from "not crawlable"; they need different work.
- No promises about ranking; report what was measured and when.
