---
name: brand-email
description: Draft and send one-off brand emails via MarketPounce Growth Email. Use when composing, approving, or sending a single email for a brand the user owns.
---

# Brand Email (one-off)

## When to use
User asks to draft/send a one-off brand email (not full drip setup).

## Rules
- `email_overview` first (send readiness, mailbox caps).
- Draft with `email_draft_create` (optional `fromMailbox` must belong to the brand).
- Send only via `email_draft_act` after explicit user confirm. Marked destructive.
- Respect DNC, role-address rejection, warmup/mailbox caps. Prefer proof via `email_proof_send` before live.
- Live sends use AWS SES only.
