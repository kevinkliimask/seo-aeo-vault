---
type: reference
domain: both
tags: [seo, aeo, anti-patterns, qa]
confidence: high
updated: 2026-12-07
---

# AEO & SEO Anti-Patterns

Concrete failure modes that quietly kill rankings, CTR, AI citations, and conversions. Audit against this list before shipping any article or landing page.

## Structure & AEO Anti-Patterns
- **Flat `H3`-only layouts:** Stuffing 7–15+ ranked tools or `H3` headings under a single wrapper `H2` breaks TOC parsing and hurts Google AI Mode extraction. See [[Heading Hierarchy & Extractability]].
- **3,000–5,500 word padded walls:** Default AI draft bloat hurts reader engagement and dilutes passage extraction. See [[Answer-First Structure & Word Budgets]].
- **Triple-stacked redundant intros:** Stacking `Key Takeaways` + prose `Short Answer` + `Overview` repeating the exact same winners three times before the table. *(A single non-redundant `Key Takeaways / Quick Picks` box paired with a framing-only opener is good; duplicating it in prose is the anti-pattern.)*
- **Duplicate closing wrap-ups & duplicate comparison tables:** Two overlapping *"Which should you choose?"* sections or repeating a 5-column top table as a broken 10-column bottom table.
- **Repeating the same price/caveat 15–40 times:** State facts cleanly once in their dedicated section (plus table/FAQ).
- **Treating JSON-LD / `FAQPage` schema as an AI citation hack:** Controlled testing across 1,885 pages showed adding schema did not lift AI citations, and Google retired `FAQPage` rich results in May 2026. See [[Structured Data & FAQPage Schema]].

## Copy, Trust & Citation Anti-Patterns
- **Overtly self-promotional "Best X" listicles:** Putting your own product #1 with biased hype and zero honest trade-offs — **Seer Interactive (Feb 2026)** measured a **30% MoM drop in ChatGPT listicle citations** across 13 of 16 industries. See [[Review Platforms & Third-Party Listicles]].
- **Pitching the competitor in an alternatives meta description:** Opening with *"Competitor X is one of the fastest ways..."* kills click intent for switchers. See [[Titles, Meta Descriptions & CTR]].
- **Stale competitor facts or mismatched JSON-LD:** Quoting outdated pricing tiers or leaving old trial terms in JSON-LD contradicting live visible copy destroys buyer trust and causes LLMs to drop citations. See [[Content Freshness & Live Verification]].
- **Claiming unshipped features as live:** Promising "coming soon" features drives signup-to-bounce churn.

## Media, Links & Architecture Anti-Patterns
- **Cross-subdomain `rel="canonical"` between rewritten articles:** Slapping a canonical tag on a differently written `support.` / help-center guide pointing to `/blog/*` fails because Google treats canonical as a hint for duplicate/near-duplicate content — use **301 redirects** or `noindex, follow`. See [[Topic Clusters & Internal Linking]].
- **Wide 8–10+ column tables without responsive wrapping:** Break mobile layouts and CMS containers; keep tables to 3–5 columns.
- **Stale pricing charts/infographics, fake demos & generic competitor homepage screenshots:** Clutter the page, go stale quickly, and add zero information gain. See [[Images, Media & Visual Policy]].
- **Leaked raw image filenames in body text** (e.g., `hero-desktop.jpg`).
- **Orphaned programmatic landing pages** with zero internal links, duplicated copy, and dead 404 CTAs. See [[Sitewide Quality Ratio & Helpful Content]].
- **Routing page CTAs back to `/`** instead of direct signup/pricing — kills both conversion momentum and page-level attribution.
- **Shadowing your CMS in git:** Hardcoding overrides in application code instead of keeping the CMS as single source of truth.
- **Hand-maintaining marketing copy or blog slugs in `/llms.txt`:** Duplicates live pages, drifts silently, and yields zero AEO ranking lift. See [[llms.txt Myth & Best Practices]].

## Sources
- Seer Interactive (Feb 25, 2026): [The Listicle Window Is Closing in AI Search: 30% Decline MoM](https://www.seerinteractive.com/insights/the-listicle-window-is-closing-in-ai-search-30-decline-mom)
- Ahrefs (May 11, 2026, updated Nov 18, 2026): [We Tracked 1,885 Pages Adding Schema. AI Citations Barely Moved.](https://ahrefs.com/blog/schema-ai-citations/)
- Google Search Central: [How to Specify a Canonical with rel="canonical" and Other Methods](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)

## Related Notes
- [[SKILL|SEO & AEO Blog Writing Skill]]
- [[pre-publish-checklist|Pre-Publish QA Checklist]]
- [[00 - Primary Sources & Studies]]
- [[SEO Fundamentals MOC]]
- [[AEO & AI Search MOC]]
- [[Content Execution MOC]]
