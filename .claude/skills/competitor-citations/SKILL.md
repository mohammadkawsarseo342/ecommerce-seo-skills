---
name: competitor-citations
description: See which sources AI answers cite for category queries and why.
---

# Competitor Citations (AI SEARCH)

## When to use
See which sources AI answers cite for category queries and why. Use when the owner asks for this work or the 30-day workflow reaches it. If the needed data is missing, ask for it — do not guess.

## Inputs (no guessing)
- Dated AI answer checks (engine, prompt, citations) supplied or manually run with permission; competitor list.
- `data/store.json` for store facts (platform, policies, currency, catalogue). Prices and availability only from store data/feed, dated.
- Anything not supplied or not checked live is labelled **not checked**.

## Steps
1. Log cited sources per prompt/engine/date; note source type (retailer, review site, guide, forum, manufacturer).
2. Analyse what cited pages provide: clear specs, comparisons, prices, first-hand evidence, freshness.
3. Find gaps where the store's page could be the better source; brief improvements.
4. Repeat checks on a schedule; treat single answers as samples, not rankings.

## Output
Citation log (data/templates/ai-visibility-tracker.md) with gap briefs. End with: evidence used (with dates), what was not checked, and the next owner decision needed.

## Quality bar
- Every fact traceable to supplied data or a dated live check; sample data labelled SAMPLE.
- Specific to this store's catalogue and platform (Shopify/BigCommerce limits respected), not generic advice.
- Prioritised by shopper impact and evidence strength, with owners and recheck dates.

## Rules
- AI answers vary by prompt, time and user. Never present one check as a stable ranking or share of voice without sample size.
- No ranking, traffic, sales or AI-citation guarantees — despite any image/marketing wording.
- No fake reviews, claims, prices, discounts, stock or urgency. Real data only.
- Owner approves publishing, redirects, robots/canonical changes and any spend.
