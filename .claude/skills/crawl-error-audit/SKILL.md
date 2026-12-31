---
name: crawl-error-audit
description: Find and fix crawl/index errors blocking products and categories.
---

# Crawl Error Audit (TECHNICAL)

## When to use
Find and fix crawl/index errors blocking products and categories. Use when the owner asks for this work or the 30-day workflow reaches it. If the needed data is missing, ask for it — do not guess.

## Inputs (no guessing)
- Search Console coverage/indexing reports, crawl export, server logs if supplied, sitemap.
- `data/store.json` for store facts (platform, policies, currency, catalogue). Prices and availability only from store data/feed, dated.
- Anything not supplied or not checked live is labelled **not checked**.

## Steps
1. List 404/5xx/redirect-chain/soft-404/blocked URLs, prioritising product/category pages with demand.
2. Check robots.txt, meta robots, canonicals and login/geo blocks on important pages.
3. Fix at source: restore, redirect to the closest equivalent, or remove from sitemap/internal links.
4. Validate fixes in Search Console and recrawl; record dates.

## Output
Crawl error report (data/templates/technical-audit.md) with fix per URL pattern. End with: evidence used (with dates), what was not checked, and the next owner decision needed.

## Quality bar
- Every fact traceable to supplied data or a dated live check; sample data labelled SAMPLE.
- Specific to this store's catalogue and platform (Shopify/BigCommerce limits respected), not generic advice.
- Prioritised by shopper impact and evidence strength, with owners and recheck dates.

## Rules
- Never redirect everything to the homepage. Discontinued products need an honest equivalent or a clear 404/410 decision.
- No ranking, traffic, sales or AI-citation guarantees — despite any image/marketing wording.
- No fake reviews, claims, prices, discounts, stock or urgency. Real data only.
- Owner approves publishing, redirects, robots/canonical changes and any spend.
