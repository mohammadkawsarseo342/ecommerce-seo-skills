---
name: answer-rewrites
description: Rewrite key answers so shoppers — and AI systems reading the page — get clear, accurate facts.
---

# Answer Rewrites (AI SEARCH)

## When to use
Rewrite key answers so shoppers — and AI systems reading the page — get clear, accurate facts. Use when the owner asks for this work or the 30-day workflow reaches it. If the needed data is missing, ask for it — do not guess.

## Inputs (no guessing)
- Target pages, buying questions, evidence register, store facts.
- `data/store.json` for store facts (platform, policies, currency, catalogue). Prices and availability only from store data/feed, dated.
- Anything not supplied or not checked live is labelled **not checked**.

## Steps
1. Put the direct answer first, then supporting detail, specs and caveats.
2. Use clear headings matching real questions; keep facts consistent across product, category, feed and markup.
3. Add first-hand, non-commodity detail competitors don't have: measurements, compatibility notes, care, real photos.
4. Do not chunk, keyword-stuff or write 'for AI' — Google says no special AI markup/llms.txt is needed for AI Overviews/AI Mode; pages must be indexed and snippet-eligible.

## Output
Rewritten answer blocks with fact sources. End with: evidence used (with dates), what was not checked, and the next owner decision needed.

## Quality bar
- Every fact traceable to supplied data or a dated live check; sample data labelled SAMPLE.
- Specific to this store's catalogue and platform (Shopify/BigCommerce limits respected), not generic advice.
- Prioritised by shopper impact and evidence strength, with owners and recheck dates.

## Rules
- Accuracy first: a clear wrong answer is worse than a vague one. No llms.txt/special-schema promises.
- No ranking, traffic, sales or AI-citation guarantees — despite any image/marketing wording.
- No fake reviews, claims, prices, discounts, stock or urgency. Real data only.
- Owner approves publishing, redirects, robots/canonical changes and any spend.
