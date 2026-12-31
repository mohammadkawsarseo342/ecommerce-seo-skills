# Ecommerce SEO Skills

**32 Claude Skills for Ecommerce SEO — Everything to grow Google & AI search traffic.**
Better Data. Better Skills. Better Rankings.

For Claude Code, Claude.ai Projects and AI agents working on Shopify, BigCommerce and other stores, using Search Console, Merchant Center, genuine reviews and dated AI-search checks (Google AI Overviews/AI Mode, ChatGPT, Gemini, Perplexity).

> **Honesty first:** despite the image wording, this pack does **not** guarantee rankings, traffic, sales or AI citations — nobody can. It gives 32 structured skills that work only from real store data, label samples as SAMPLE, mark unchecked items "not checked", and refuse fake reviews, claims, prices or stock.

> **Note on the 32:** the source image lists "Product Comparisons" twice (Competitors and Writing columns). To make 32 unique skills it is split into **product-comparison-research** (evidence/spec research) and **product-comparison-writing** (fair comparison pages).

## The 32 skills

| # | Group | Skill | What it does |
|---|---|---|---|
| 1 | SEARCH | [search-console-queries](.claude/skills/search-console-queries/SKILL.md) | Mine real Search Console queries to find product/category demand, mismatched landing pages and quick wins. |
| 2 | SEARCH | [search-intent-mapping](.claude/skills/search-intent-mapping/SKILL.md) | Classify ecommerce queries by shopper intent so each lands on the right page type. |
| 3 | SEARCH | [low-ctr-optimization](.claude/skills/low-ctr-optimization/SKILL.md) | Find pages earning impressions but few clicks and improve titles/snippets honestly. |
| 4 | SEARCH | [keyword-mapping](.claude/skills/keyword-mapping/SKILL.md) | Build one keyword map: one primary query cluster per page, no two pages chasing the same query. |
| 5 | CUSTOMERS | [buying-questions](.claude/skills/buying-questions/SKILL.md) | Collect the real questions shoppers ask before buying and turn them into page content. |
| 6 | CUSTOMERS | [product-reviews-seo](.claude/skills/product-reviews-seo/SKILL.md) | Use genuine reviews to help shoppers and search engines understand products, within Google and FTC rules. |
| 7 | CUSTOMERS | [purchase-objections](.claude/skills/purchase-objections/SKILL.md) | Find why shoppers hesitate and answer objections with evidence on the right pages. |
| 8 | CUSTOMERS | [faq-research](.claude/skills/faq-research/SKILL.md) | Research which FAQs each product/category genuinely needs. |
| 9 | COMPETITORS | [content-gap-analysis](.claude/skills/content-gap-analysis/SKILL.md) | Find topics/categories competitors cover that the store genuinely should too. |
| 10 | COMPETITORS | [product-comparison-research](.claude/skills/product-comparison-research/SKILL.md) | Research fair, evidence-based comparisons shoppers actually search for. |
| 11 | COMPETITORS | [supporting-evidence](.claude/skills/supporting-evidence/SKILL.md) | Gather proof — tests, specs, certifications, expert/user evidence — that makes claims believable. |
| 12 | COMPETITORS | [content-briefs](.claude/skills/content-briefs/SKILL.md) | Turn research into writer-ready briefs for category, product and guide pages. |
| 13 | WRITING | [buying-guides](.claude/skills/buying-guides/SKILL.md) | Write buying guides that help shoppers choose, using real criteria and products in stock. |
| 14 | WRITING | [product-comparison-writing](.claude/skills/product-comparison-writing/SKILL.md) | Write clear, fair comparison pages/tables from the research sheet. |
| 15 | WRITING | [category-page-seo](.claude/skills/category-page-seo/SKILL.md) | Make category/collection pages rank and convert: intro, filters, links and product order. |
| 16 | WRITING | [product-faq-writing](.claude/skills/product-faq-writing/SKILL.md) | Write concise, factual FAQs for product pages from the approved FAQ bank. |
| 17 | UPDATES | [declining-traffic-diagnosis](.claude/skills/declining-traffic-diagnosis/SKILL.md) | Diagnose why organic traffic/sales fell before changing anything. |
| 18 | UPDATES | [outdated-recommendations](.claude/skills/outdated-recommendations/SKILL.md) | Find guides/comparisons recommending discontinued, out-of-stock or superseded products. |
| 19 | UPDATES | [blog-refreshes](.claude/skills/blog-refreshes/SKILL.md) | Refresh existing posts/guides so they stay accurate and useful. |
| 20 | UPDATES | [rewrite-checks](.claude/skills/rewrite-checks/SKILL.md) | Check rewrites for accuracy, intent match and accidental loss before publishing. |
| 21 | LINKING | [anchor-text-audit](.claude/skills/anchor-text-audit/SKILL.md) | Audit internal anchor text so links describe their destination clearly. |
| 22 | LINKING | [product-internal-links](.claude/skills/product-internal-links/SKILL.md) | Build internal links that help shoppers and crawlers reach every product. |
| 23 | LINKING | [orphan-pages](.claude/skills/orphan-pages/SKILL.md) | Find indexable pages with no internal links and fix or retire them. |
| 24 | LINKING | [competing-pages-cannibalization](.claude/skills/competing-pages-cannibalization/SKILL.md) | Find pages competing for the same query and consolidate signals. |
| 25 | TECHNICAL | [crawl-error-audit](.claude/skills/crawl-error-audit/SKILL.md) | Find and fix crawl/index errors blocking products and categories. |
| 26 | TECHNICAL | [robots-txt-audit](.claude/skills/robots-txt-audit/SKILL.md) | Audit robots.txt so important pages are crawlable and junk URLs are controlled. |
| 27 | TECHNICAL | [canonical-audit](.claude/skills/canonical-audit/SKILL.md) | Check canonicals across variants, filters, pagination and duplicate product URLs. |
| 28 | TECHNICAL | [schema-checks](.claude/skills/schema-checks/SKILL.md) | Validate Product/Offer/review structured data against visible page content and Google rules. |
| 29 | AI SEARCH | [ai-brand-mentions](.claude/skills/ai-brand-mentions/SKILL.md) | Track and earn genuine brand mentions that AI answers may draw on. |
| 30 | AI SEARCH | [competitor-citations](.claude/skills/competitor-citations/SKILL.md) | See which sources AI answers cite for category queries and why. |
| 31 | AI SEARCH | [answer-rewrites](.claude/skills/answer-rewrites/SKILL.md) | Rewrite key answers so shoppers — and AI systems reading the page — get clear, accurate facts. |
| 32 | AI SEARCH | [ai-visibility-tracking](.claude/skills/ai-visibility-tracking/SKILL.md) | Track presence in Google AI Overviews/AI Mode, ChatGPT, Gemini and Perplexity over time, honestly. |

## Architecture

```
.claude/skills/<skill>/SKILL.md   32 skills (8 groups x 4)
data/store.json                   your real store facts (fill first)
data/store-example.json           SAMPLE fictional store
data/templates/                   11 templates (keyword map, briefs, FAQ bank,
                                  evidence register, link map, technical audit,
                                  AI visibility tracker, refresh tracker, report)
examples/ecommerce-seo-example.md SAMPLE walkthrough, not a case study
WORKFLOW.md                       30-day plan
GLOSSARY.md
```

## How to use

**Claude Code:** copy `.claude/skills/` into your project (or clone this repo), fill `data/store.json`, then ask e.g. "Use search-console-queries on this export" or "Run the 30-day workflow, week 1".
**Claude.ai Project:** upload the SKILL.md files you need plus `data/store.json` as project knowledge and name the skill in your prompt.
Always supply real exports/data; skills ask rather than guess.

## Platform & policy notes baked in

- **Google product data:** use both Product structured data and a Merchant Center feed. Merchant listings need name, image and an Offer (price > 0, ISO 4217 currency) matching the visible page; feed needs id, title, link, image_link, price, availability, plus brand/GTIN/MPN where applicable. Free-listing eligibility never guarantees display.
- **Shopify:** fixed /products/, /collections/, /pages/, /blogs/ prefixes (handle editable only); sitemap generated, not editable; robots.txt via the robots.txt.liquid theme template — incorrect use can cause loss of all traffic, per Shopify; collection-product duplicate URLs canonicalise to the product URL.
- **BigCommerce:** configurable URL structures (short/long/custom), robots.txt via control panel/API, generated sitemap, built-in product structured data/canonicals — verify live per theme/store.
- **Faceted navigation:** filter combinations can create infinite URL spaces; block unwanted filter crawling in robots.txt or use fragments, keep only demand-backed filter pages indexable; canonical/nofollow alone are weaker. Paginated pages self-canonicalise.
- **Reviews:** genuine customers only, collected equally, incentives disclosed. Google bans fake/undisclosed incentivised reviews in markup; the FTC Consumer Reviews Rule (effective 2024-10-21) bans fake and sentiment-gated reviews.
- **AI search:** Google says AI Overviews/AI Mode need no llms.txt, special markup, chunking or AI-specific rewrites; pages must be indexed and snippet-eligible, with accurate product data. Structured data still helps merchant/rich results. AI citation checks are dated samples, not rankings.

## Rules

1. Real data only; prices/availability only from store data/feed, dated.
2. No fake reviews, claims, discounts, stock, urgency or testimonials.
3. No ranking/traffic/sales/citation guarantees.
4. Owner approves publishing, redirects, robots/canonical changes and spend.
5. Mark everything unchecked as "not checked"; label SAMPLE data.

## FAQ

**Will this rank my store #1 or get me cited by ChatGPT?** No guarantee — it improves eligibility, accuracy and coverage; results depend on competition, catalogue, prices and demand.
**Shopify or BigCommerce?** Both work; skills respect each platform's URL/robots/sitemap limits and verify live.
**Do I need llms.txt or special AI schema?** Not for Google AI features, per Google. Keep accurate product data, markup and feed instead.
**Can I use it for clients?** Yes, under the MIT licence; keep client data real and approvals documented.
**How fast?** The 30-day workflow sequences the work; recheck dates matter more than speed.

## Licence

MIT © 2026 Mohammad Kawsar. Free to use.
