---
name: calls-board
description: Operate the MarketPounce calling board and AI SDR dials. Use when reviewing the dial queue, placing AI outbound calls, or managing phones for the user's brand.
---

# Calls Board

## When to use
User asks about dial queue, AI SDR calls, or brand phones.

## Rules
- `calls_board` for queue JSON (not live WebRTC audio).
- Live AI dial: `ai_sdr_place_call` only after confirm (destructive, rate-limited).
- Conference control: `ai_sdr_conference_act` when needed.
- Human dialer enqueue: `outbound_enqueue`. Never claim a call completed without tool evidence.
