---
name: lead-hunter
description: Find and enrich B2B leads for a MarketPounce brand. Use when hunting prospects, scraping campaigns, Bubble apps, importing CSVs, enriching contacts, or managing DNC.
---

# Lead Hunter

## When to use
User wants new leads, enrichment, ICP hunting, or DNC cleanup for **their** brand.

## Rules
- Call `whoami` → `list_brands` → `set_brand` (or pass `brandId`).
- Prefer `scrape_campaign` + `pipeline_jobs`, or `prospects_import` + `enrich_run`. Bubble apps: `bubble_hunt`.
- Respect DNC: `leads_dnc_list` / `leads_dnc_add` before outbound.
- Never invent emails; use enrich tools. Cap imports; paginate lists (`limit` ≤ 100).
