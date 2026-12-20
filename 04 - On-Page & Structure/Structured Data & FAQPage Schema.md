---
type: technique
domain: content
tags: [seo, aeo, schema, json-ld, faq]
confidence: high
updated: 2026-12-07
---

# Structured Data & FAQPage Schema

Clean structured data (`Schema.org` JSON-LD) clarifies entities, authorship, and real publication/update dates for search engines — **but it is not a direct AI citation hack**.

## Empirical Reality Check (2026)
- **JSON-LD does not directly boost AI citations:** In **Ahrefs'** controlled May 2026 study (updated Nov 2026) tracking **1,885 pages that added schema**, adding JSON-LD produced **no statistically significant uplift in AI citations** across ChatGPT or Google AI Overviews (AI Overview pages actually dipped `4.6%` in the test). The oft-quoted 3× correlation across 6M URLs was confounding: better-maintained, higher-authority sites simply tend to have schema.
- **Google retired `FAQPage` rich results (May 2026):** `FAQPage` JSON-LD is no longer needed for Google SERP rich results (Google's `/structured-data/faqpage` doc now redirects to documentation updates).
- **What LLMs actually parse:** Clean, semantic HTML — strict `H1 → H2 → H3` headings, crisp Markdown/HTML tables, and concise self-contained Q&A blocks — drives extraction far more than JSON-LD boilerplate.

## High-Value Schema Types Still Worth Maintaining
- **`Article` / `BlogPosting`:** Explicit `datePublished`, `dateModified` (real update dates only — never fake build-time timestamps), author, and publisher entity.
- **`Organization` (with `sameAs`):** Links your official domain to social profiles, app stores, Wikipedia/Wikidata, and review platforms for clean entity disambiguation (see [[Entity Consensus & Disambiguation]]).
- **`SoftwareApplication` / `Product`:** Useful on core product and pricing pages — **keep prices, trial durations, and supported platforms 1:1 synced with visible page copy** (stale JSON-LD contradicts visible copy and confuses parsers).

## Writing AEO-Ready FAQs (Visible HTML, Not Schema)
- End every commercial or pillar post with `## FAQs` (or `## Common questions about [Topic]`) using `### Question?` subheadings.
- Include **4–5 genuine buyer edge-case questions** — not fluff definitions:
  - What happens when you hit usage/credit limits (top-ups, rollover)?
  - Is the free tier actually usable or just a short trial?
  - Cancellation, uninstall, and refund rules.
  - Data/code ownership, privacy boundaries, or platform limitations (e.g., iOS vs. Android).
  - Hidden third-party or year-one costs.
- Keep every answer to **2–3 self-contained sentences** with concrete numbers so an AI engine can quote it verbatim.

## Sources
- Ahrefs (May 11, 2026, updated Nov 18, 2026): [We Tracked 1,885 Pages Adding Schema. AI Citations Barely Moved.](https://ahrefs.com/blog/schema-ai-citations/)
- Google Search Central: [Optimizing Your Website for Generative AI Features on Google Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)

## Related Notes
- [[Heading Hierarchy & Extractability]]
- [[Answer-First Structure & Word Budgets]]
- [[Content Freshness & Live Verification]]
- [[00 - Primary Sources & Studies]]
- [[Content Execution MOC]]
