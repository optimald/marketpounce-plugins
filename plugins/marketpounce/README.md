# MarketPounce

Run your [MarketPounce](https://www.marketpounce.com) Growth Desk from Claude Code, Cursor, or any MCP client. Find and enrich leads, run email/SMS/social outreach and calls, and track SEO, reviews and ads for brands you own or belong to.

This plugin connects to the hosted MarketPounce MCP server and adds a few workflow skills. You sign in with your MarketPounce account (OAuth). The config holds no API keys.

## Install

**Claude Code**

```bash
claude plugin marketplace add optimald/marketpounce-plugins
claude plugin install marketpounce@marketpounce
```

Then run `/mcp`, pick MarketPounce, and sign in.

**Cursor:** install MarketPounce from the plugin directory, then open **Tools & MCP**, find MarketPounce, and sign in.

**Any MCP client:** add the remote server `https://www.marketpounce.com/api/mcp/connector` (streamable HTTP, OAuth).

## First steps

Ask the agent to run `whoami`, `list_brands`, then `set_brand`. Every tool works only on brands your account can access.

## Skills

| Skill | What it does |
|---|---|
| lead-hunter | Find, import and enrich prospects; manage do-not-contact lists |
| brand-email | Draft, proof and approve one-off brand emails |
| check-replies | Triage inbox replies and propose responses |
| social-posting | Draft and schedule social posts |
| calls-board | Calling board, pipeline and AI SDR status |
| ads-desk | Ads campaigns and settings |
| seo-measure | Rank tracking, geogrid, citations, GA/GSC, competitors |
| reviews-listing | Reviews and Google Business Profile listing |
| creative-kits | Creative kits, briefs and asset library |

## Safety

- Tools that send, publish, dial or delete are marked destructive; confirm with the user before calling them.
- The server cannot move money. Payments happen only in a Stripe Checkout page the user opens in a browser.
- Email respects mailbox caps, do-not-contact lists and role-address rules.
- Writes are rate-limited and audit-logged.

## Links

- Docs: https://www.marketpounce.com/docs/mcp
- Privacy: https://www.marketpounce.com/privacy
- Terms: https://www.marketpounce.com/terms
- Support: https://www.marketpounce.com/support · hello@marketpounce.com

## License

The plugin packaging in this repository is MIT-licensed. The MarketPounce service is proprietary and governed by its [Terms](https://www.marketpounce.com/terms).
