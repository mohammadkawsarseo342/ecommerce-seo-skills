---
name: robots-txt-audit
description: Audit robots.txt so important pages are crawlable and junk URLs are controlled.
---

# Robots.txt Audit (TECHNICAL)

## When to use
Audit robots.txt so important pages are crawlable and junk URLs are controlled. Use when the owner asks for this work or the 30-day workflow reaches it. If the needed data is missing, ask for it — do not guess.

## Inputs (no guessing)
- Current robots.txt, platform, URL patterns for filters/search/checkout/account, faceted navigation setup.
- `data/store.json` for store facts (platform, policies, currency, catalogue). Prices and availability only from store data/feed, dated.
- Anything not supplied or not checked live is labelled **not checked**.

## Steps
1. Fetch and read the live robots.txt; note platform defaults (Shopify robots.txt.liquid template; BigCommerce control-panel/API settings).
2. Confirm products/categories/guides are not blocked; check blocked CSS/JS needed for rendering.
3. Control infinite filter/sort/search URL spaces: block in robots.txt or use fragments where indexation isn't wanted; canonical/nofollow alone are weaker long-term.
4. Remember robots.txt blocks crawling, not indexing — use noindex for pages that must leave the index (and don't block them first).
5. Test changes and monitor crawl stats after release.

## Output
Robots audit with exact proposed lines and risk notes. End with: evidence used (with dates), what was not checked, and the next owner decision needed.

## Quality bar
- Every fact traceable to supplied data or a dated live check; sample data labelled SAMPLE.
- Specific to this store's catalogue and platform (Shopify/BigCommerce limits respected), not generic advice.
- Prioritised by shopper impact and evidence strength, with owners and recheck dates.

## Rules
- One wrong Disallow can remove a store from search. Shopify warns incorrect robots.txt.liquid use can cause loss of all traffic — change carefully, owner-approved.
- No ranking, traffic, sales or AI-citation guarantees — despite any image/marketing wording.
- No fake reviews, claims, prices, discounts, stock or urgency. Real data only.
- Owner approves publishing, redirects, robots/canonical changes and any spend.
