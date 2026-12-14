---
name: audience-sync
description: Stage a first-party list, hash and consent-check it, then sync to ad platforms and report match rate. Use when uploading CRM contacts for targeting.
---

# Audience sync

## Steps

1. Confirm the source file and the consent basis before hashing anything.
2. `stage_audience_artifact` for the platform. Read the row count and the dropped rows back.
3. Explain every drop: no email, no consent, malformed, duplicate.
4. `sync_audience` per platform, then poll match rate and report it.

## Rules

- Hashes are lowercase, trimmed and SHA-256 for email. Never upload a mixed-case or untrimmed list.
- Below a 30% match rate, say the list is too thin to target alone and propose a lookalike seed instead.
- A list under 300 matched people narrows delivery; warn before attaching it.
- Report counts: uploaded, matched, dropped, and why. No percentages without the counts.
