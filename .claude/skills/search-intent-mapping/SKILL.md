---
name: search-intent-mapping
description: Classify ecommerce queries by shopper intent so each lands on the right page type.
---

# Search Intent Mapping (SEARCH)

## When to use
Classify ecommerce queries by shopper intent so each lands on the right page type. Use when the owner asks for this work or the 30-day workflow reaches it. If the needed data is missing, ask for it — do not guess.

## Inputs (no guessing)
- Query list with source; catalogue/category list; store.json.
- `data/store.json` for store facts (platform, policies, currency, catalogue). Prices and availability only from store data/feed, dated.
- Anything not supplied or not checked live is labelled **not checked**.

## Steps
1. Label each query transactional, commercial-investigation, informational or navigational, with the wording that proves it.
2. Map transactional to product/category, comparison to guide/comparison, how-to to blog/help, brand to the exact product/brand page.
3. Flag mixed-intent queries and check what actually ranks before deciding.
4. Record one primary intent and one target page per query; list conflicts for owner decision.

## Output
Intent map table with rationale per query and conflicts list. End with: evidence used (with dates), what was not checked, and the next owner decision needed.

## Quality bar
- Every fact traceable to supplied data or a dated live check; sample data labelled SAMPLE.
- Specific to this store's catalogue and platform (Shopify/BigCommerce limits respected), not generic advice.
- Prioritised by shopper impact and evidence strength, with owners and recheck dates.

## Rules
- Intent is inferred from wording and live results, not guessed from volume. Mark unchecked SERPs 'not checked'.
- No ranking, traffic, sales or AI-citation guarantees — despite any image/marketing wording.
- No fake reviews, claims, prices, discounts, stock or urgency. Real data only.
- Owner approves publishing, redirects, robots/canonical changes and any spend.
