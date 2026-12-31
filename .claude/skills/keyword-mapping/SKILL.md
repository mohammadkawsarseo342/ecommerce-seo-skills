---
name: keyword-mapping
description: Build one keyword map: one primary query cluster per page, no two pages chasing the same query.
---

# Keyword Mapping (SEARCH)

## When to use
Build one keyword map: one primary query cluster per page, no two pages chasing the same query. Use when the owner asks for this work or the 30-day workflow reaches it. If the needed data is missing, ask for it — do not guess.

## Inputs (no guessing)
- Query/intent data; URL list (products, categories, guides); store.json.
- `data/store.json` for store facts (platform, policies, currency, catalogue). Prices and availability only from store data/feed, dated.
- Anything not supplied or not checked live is labelled **not checked**.

## Steps
1. Cluster queries that mean the same shopper need; keep variants with different intent separate.
2. Assign each cluster one primary page and supporting pages; note cannibalisation risks.
3. Mark clusters with no page as content/category gaps with demand evidence.
4. Add funnel stage, priority and owner; freeze the map version with a date.

## Output
Keyword map (data/templates/keyword-map.md format) with primary/supporting pages and gaps. End with: evidence used (with dates), what was not checked, and the next owner decision needed.

## Quality bar
- Every fact traceable to supplied data or a dated live check; sample data labelled SAMPLE.
- Specific to this store's catalogue and platform (Shopify/BigCommerce limits respected), not generic advice.
- Prioritised by shopper impact and evidence strength, with owners and recheck dates.

## Rules
- One primary page per cluster. Demand evidence must come from supplied data, not invented volumes.
- No ranking, traffic, sales or AI-citation guarantees — despite any image/marketing wording.
- No fake reviews, claims, prices, discounts, stock or urgency. Real data only.
- Owner approves publishing, redirects, robots/canonical changes and any spend.
