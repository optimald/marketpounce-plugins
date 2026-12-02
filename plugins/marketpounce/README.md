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

## Contact data and AI calls

**Where lead contact data comes from.** Lead hunts and enrichment use Google Maps business listings, public company websites, and business contact data providers (Hunter.io, Findymail, Prospeo, and Exa web search). An AI model may read those public pages to pick out a company phone or email, or the name and title of an owner or manager. Customers can also import their own lists.

**Legal basis.** MarketPounce holds business contact details of people in their work role on the basis of legitimate interests: helping businesses reach other businesses (GDPR Article 6(1)(f) and similar laws). Each customer is responsible for the outreach rules that apply to them, such as CAN-SPAM and the TCPA.

**How a listed person opts out.** Anyone can have their email address or phone number removed for every MarketPounce customer at https://www.marketpounce.com/do-not-contact or by emailing support@marketpounce.com. Contact stops right away, and stored details are deleted within 30 days.

**AI phone calls.** Calls placed with `ai_sdr_place_call` always open with "Hi, this is an AI assistant calling on behalf of <the brand>." The AI never claims to be human, and numbers on do-not-call lists are refused.

## Links

- Docs: https://www.marketpounce.com/docs/mcp
- Privacy: https://www.marketpounce.com/privacy
- Terms: https://www.marketpounce.com/terms
- Support: https://www.marketpounce.com/support · hello@marketpounce.com

## License

The plugin packaging in this repository is MIT-licensed. The MarketPounce service is proprietary and governed by its [Terms](https://www.marketpounce.com/terms).
