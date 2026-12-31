---
name: product-internal-links
description: Build internal links that help shoppers and crawlers reach every product.
---

# Product Internal Links (LINKING)

## When to use
Build internal links that help shoppers and crawlers reach every product. Use when the owner asks for this work or the 30-day workflow reaches it. If the needed data is missing, ask for it — do not guess.

## Inputs (no guessing)
- URL list, category structure, keyword map, related-product logic, orphan list.
- `data/store.json` for store facts (platform, policies, currency, catalogue). Prices and availability only from store data/feed, dated.
- Anything not supplied or not checked live is labelled **not checked**.

## Steps
1. Ensure menu → category → subcategory → product link paths exist with plain <a href> links.
2. Add contextual links: guides/comparisons → products, products → category and genuine alternatives/accessories.
3. Link every indexable product from at least one category or hub; use sitemap/feed only as backup.
4. Check for links to out-of-stock/discontinued pages and redirect chains.

## Output
Internal link map (data/templates/internal-link-map.md) with source → target → anchor. End with: evidence used (with dates), what was not checked, and the next owner decision needed.

## Quality bar
- Every fact traceable to supplied data or a dated live check; sample data labelled SAMPLE.
- Specific to this store's catalogue and platform (Shopify/BigCommerce limits respected), not generic advice.
- Prioritised by shopper impact and evidence strength, with owners and recheck dates.

## Rules
- Google reads structure from links, not just URLs. Don't link to session/tracking-parameter URLs internally.
- No ranking, traffic, sales or AI-citation guarantees — despite any image/marketing wording.
- No fake reviews, claims, prices, discounts, stock or urgency. Real data only.
- Owner approves publishing, redirects, robots/canonical changes and any spend.
