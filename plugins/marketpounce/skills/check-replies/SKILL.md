---
name: check-replies
description: Triage MarketPounce growth inbox replies. Use when checking unread email replies, proposing responses, or replying after user confirmation.
---

# Check Replies

## When to use
User wants inbox triage or reply drafting for their brand.

## Rules
- `inbox_list` with `unread=true` (paginate).
- Propose replies; call `inbox_reply` only after user confirms.
- Do not auto-send. Stay on the working brand.
