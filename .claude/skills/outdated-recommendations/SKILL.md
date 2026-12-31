---
name: outdated-recommendations
description: Find guides/comparisons recommending discontinued, out-of-stock or superseded products.
---

# Outdated Recommendations (UPDATES)

## When to use
Find guides/comparisons recommending discontinued, out-of-stock or superseded products. Use when the owner asks for this work or the 30-day workflow reaches it. If the needed data is missing, ask for it — do not guess.

## Inputs (no guessing)
- Content inventory with publish/update dates; current catalogue/stock; price list.
- `data/store.json` for store facts (platform, policies, currency, catalogue). Prices and availability only from store data/feed, dated.
- Anything not supplied or not checked live is labelled **not checked**.

## Steps
1. Match every recommended product in content to current stock/status.
2. Flag discontinued, long-term out-of-stock, price-changed and spec-changed picks.
3. Decide per page: update pick, note unavailability honestly, or retire/redirect the page.
4. Update dates only when content genuinely changed.

## Output
Outdated-pick list with per-page action and owner. End with: evidence used (with dates), what was not checked, and the next owner decision needed.

## Quality bar
- Every fact traceable to supplied data or a dated live check; sample data labelled SAMPLE.
- Specific to this store's catalogue and platform (Shopify/BigCommerce limits respected), not generic advice.
- Prioritised by shopper impact and evidence strength, with owners and recheck dates.

## Rules
- Never leave 'buy now' recommendations for products that cannot be bought without saying so.
- No ranking, traffic, sales or AI-citation guarantees — despite any image/marketing wording.
- No fake reviews, claims, prices, discounts, stock or urgency. Real data only.
- Owner approves publishing, redirects, robots/canonical changes and any spend.
