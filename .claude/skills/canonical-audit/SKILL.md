---
name: canonical-audit
description: Check canonicals across variants, filters, pagination and duplicate product URLs.
---

# Canonical Audit (TECHNICAL)

## When to use
Check canonicals across variants, filters, pagination and duplicate product URLs. Use when the owner asks for this work or the 30-day workflow reaches it. If the needed data is missing, ask for it — do not guess.

## Inputs (no guessing)
- Crawl export with canonical tags, variant/filter URL patterns, sitemap.
- `data/store.json` for store facts (platform, policies, currency, catalogue). Prices and availability only from store data/feed, dated.
- Anything not supplied or not checked live is labelled **not checked**.

## Steps
1. Verify self-referencing canonicals on indexable pages and sitemap URLs matching canonicals.
2. Variants via optional parameters should canonicalise to the parameter-free URL unless the variant has its own demand/page.
3. Paginated pages canonicalise to themselves, not page 1; duplicate sort/filter pages get noindex or robots control.
4. Shopify collection-product duplicate URLs should canonicalise to /products/…; check internal links point to the canonical.
5. Fix conflicting signals: redirects, internal links and sitemap must agree with the canonical.

## Output
Canonical audit table: URL pattern, current canonical, correct canonical, fix. End with: evidence used (with dates), what was not checked, and the next owner decision needed.

## Quality bar
- Every fact traceable to supplied data or a dated live check; sample data labelled SAMPLE.
- Specific to this store's catalogue and platform (Shopify/BigCommerce limits respected), not generic advice.
- Prioritised by shopper impact and evidence strength, with owners and recheck dates.

## Rules
- Canonical is a hint; Google may choose another if signals conflict. Never canonicalise distinct products to one page to 'save crawl'.
- No ranking, traffic, sales or AI-citation guarantees — despite any image/marketing wording.
- No fake reviews, claims, prices, discounts, stock or urgency. Real data only.
- Owner approves publishing, redirects, robots/canonical changes and any spend.
