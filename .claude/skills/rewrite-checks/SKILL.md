---
name: rewrite-checks
description: Check rewrites for accuracy, intent match and accidental loss before publishing.
---

# Rewrite Checks (UPDATES)

## When to use
Check rewrites for accuracy, intent match and accidental loss before publishing. Use when the owner asks for this work or the 30-day workflow reaches it. If the needed data is missing, ask for it — do not guess.

## Inputs (no guessing)
- Old vs new draft, target query/intent, store facts, internal link list.
- `data/store.json` for store facts (platform, policies, currency, catalogue). Prices and availability only from store data/feed, dated.
- Anything not supplied or not checked live is labelled **not checked**.

## Steps
1. Diff claims, specs, prices and policies against store data.
2. Confirm the rewrite still answers the target intent and buying questions.
3. Check internal links, headings, meta and image alt text survived or improved.
4. Flag any new claim without evidence and any removed proof point.

## Output
Pass/fix checklist with line-level issues. End with: evidence used (with dates), what was not checked, and the next owner decision needed.

## Quality bar
- Every fact traceable to supplied data or a dated live check; sample data labelled SAMPLE.
- Specific to this store's catalogue and platform (Shopify/BigCommerce limits respected), not generic advice.
- Prioritised by shopper impact and evidence strength, with owners and recheck dates.

## Rules
- A rewrite that reads better but states wrong facts fails. Accuracy beats style.
- No ranking, traffic, sales or AI-citation guarantees — despite any image/marketing wording.
- No fake reviews, claims, prices, discounts, stock or urgency. Real data only.
- Owner approves publishing, redirects, robots/canonical changes and any spend.
