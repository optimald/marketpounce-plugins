---
name: ads-desk
description: Manage MarketPounce ads campaigns, settings, spend, and ads OAuth for brands the user owns.
---

# Ads Desk

## When to use
User wants ads campaigns, budgets, or ads-platform connect.

## Rules
- Read: `ads_campaigns`, `ads_settings_get`, `ads_spend`.
- Mutate: `ads_campaign_create`, `ads_campaign_act`, `ads_settings_patch`. Ad spend allocation happens in the MarketPounce app, not over MCP.
- Connect: `ads_oauth_start` → browser consent → poll status.
