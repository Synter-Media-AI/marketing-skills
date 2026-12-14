---
name: organic-crosspost
description: Draft, validate, approve and schedule an organic post without double-posting. Use for LinkedIn, X, Reddit and Facebook page posts.
---

# Organic crosspost

## Steps

1. `get_organic_publishing_readiness` for the platform and destination. Stop on missing scopes.
2. `draft_organic_post` and keep the returned revision hash.
3. `validate_organic_post` with that hash. Any edit means a new draft and a new hash.
4. On approval, `schedule_organic_post` with a stable idempotency key.
5. `list_scheduled_posts` to confirm the queue, and `cancel_scheduled_post` if it is wrong.

## Rules

- Never post identical text across platforms; rewrite the hook per destination.
- No links in outbound-style posts; route to a page only where the platform rewards it.
- Check the queue for a duplicate of the same idea before scheduling.
- Report the live URL after publish, not just the job id.
