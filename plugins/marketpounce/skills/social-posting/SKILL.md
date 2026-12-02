---
name: social-posting
description: Create and publish social posts for a MarketPounce brand. Use when connecting social accounts, drafting posts, uploading media, or publishing after confirmation.
---

# Social Posting

## When to use
User wants social drafts, media upload, or publish for their brand.

## Rules
- `connections_status` / `social_token_status`; `connector_connect` or `oauth_start` if needed (browser consent).
- Draft with `social_post_create`; media via `media_upload` (prefer over `media_upload_url`).
- Publish only with `social_post_act(publish)` after confirm (destructive).
