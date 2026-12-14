---
name: prospector-outbound
description: Sequence setup, reply triage and inbox health for outbound email that shares the MCP toolset. Use for cold and warm outbound campaigns.
---

# Prospector outbound

## Steps

1. `prospector_get_inbox_health` first. Bounce or spam rate problems outrank everything.
2. `prospector_get_pending_replies` and triage: interested, question, pass, out of office.
3. `prospector_create_reply` for the interested and question groups only.
4. `prospector_get_campaign_performance` weekly, and pause a step that is not replying.

## Rules

- Never reply to a pass or an unsubscribe.
- Triage before adding leads; a full inbox hides real replies.
- Sequence edits go through `prospector_update_campaign_sequence`, one change per approval.
- Quote reply rate by step, not opens, when judging a sequence.
