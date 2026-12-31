---
name: schema-checks
description: Validate Product/Offer/review structured data against visible page content and Google rules.
---

# Schema Checks (TECHNICAL)

## When to use
Validate Product/Offer/review structured data against visible page content and Google rules. Use when the owner asks for this work or the 30-day workflow reaches it. If the needed data is missing, ask for it — do not guess.

## Inputs (no guessing)
- Product page URLs/HTML or crawl export, store prices/stock, Merchant Center status if supplied.
- `data/store.json` for store facts (platform, policies, currency, catalogue). Prices and availability only from store data/feed, dated.
- Anything not supplied or not checked live is labelled **not checked**.

## Steps
1. Merchant listing markup needs Product with name, image and an Offer (not AggregateOffer alone) with price > 0 and ISO 4217 priceCurrency; add availability, condition, brand, GTIN/MPN where they exist.
2. Markup price/availability must match the visible page and feed; mismatches risk disapproval.
3. Put markup in initial HTML on product pages (not category pages); JavaScript-injected markup can make Shopping crawls less reliable.
4. Review/AggregateRating only from genuine user reviews visible on the page; no fake or undisclosed incentivised reviews.
5. Pair markup with a Merchant Center feed (id, title, link, image_link, price, availability, brand/GTIN/MPN as applicable) for free listings; neither guarantees display.

## Output
Schema check report per template/page type with errors, warnings and fixes. End with: evidence used (with dates), what was not checked, and the next owner decision needed.

## Quality bar
- Every fact traceable to supplied data or a dated live check; sample data labelled SAMPLE.
- Specific to this store's catalogue and platform (Shopify/BigCommerce limits respected), not generic advice.
- Prioritised by shopper impact and evidence strength, with owners and recheck dates.

## Rules
- Structured data helps eligibility/understanding; it never guarantees rich results, rankings or AI citations. Prices/availability only from store data.
- No ranking, traffic, sales or AI-citation guarantees — despite any image/marketing wording.
- No fake reviews, claims, prices, discounts, stock or urgency. Real data only.
- Owner approves publishing, redirects, robots/canonical changes and any spend.
