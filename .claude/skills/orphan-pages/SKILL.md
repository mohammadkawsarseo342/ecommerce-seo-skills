---
name: orphan-pages
description: Find indexable pages with no internal links and fix or retire them.
---

# Orphan Pages (LINKING)

## When to use
Find indexable pages with no internal links and fix or retire them. Use when the owner asks for this work or the 30-day workflow reaches it. If the needed data is missing, ask for it — do not guess.

## Inputs (no guessing)
- Crawl export, sitemap, analytics/Search Console landing pages.
- `data/store.json` for store facts (platform, policies, currency, catalogue). Prices and availability only from store data/feed, dated.
- Anything not supplied or not checked live is labelled **not checked**.

## Steps
1. Compare sitemap + indexed pages against pages with internal inlinks.
2. Classify orphans: valuable product/category/guide vs thin/duplicate/legacy.
3. Link valuable orphans from relevant hubs; noindex/redirect/remove the rest with owner approval.
4. Recheck after the fix crawl.

## Output
Orphan list with classification and action per URL. End with: evidence used (with dates), what was not checked, and the next owner decision needed.

## Quality bar
- Every fact traceable to supplied data or a dated live check; sample data labelled SAMPLE.
- Specific to this store's catalogue and platform (Shopify/BigCommerce limits respected), not generic advice.
- Prioritised by shopper impact and evidence strength, with owners and recheck dates.

## Rules
- An orphan product page still needs a feed/sitemap path, but links are the durable fix. Verify before deleting anything.
- No ranking, traffic, sales or AI-citation guarantees — despite any image/marketing wording.
- No fake reviews, claims, prices, discounts, stock or urgency. Real data only.
- Owner approves publishing, redirects, robots/canonical changes and any spend.
