---
type: checklist
domain: content
tags: [skill, qa, checklist, seo, aeo]
updated: 2026-12-07
---

# Pre-Publish SEO & AEO QA Checklist

Run every new or refreshed article through this pass/fail checklist before publishing to your CMS.

## Structure & Word Budget
- [ ] **Word count in range:** Pricing/`vs` **1,200–1,600**; alternatives **1,500–2,000**; pillar/how-to **1,700–2,500**.
- [ ] **Non-redundant opening in the first 30%:** Either **(a) How-to:** 1–2 sentence hook + 3–4 bullet `Key Takeaways`; **(b) Hybrid listicle:** 1–2 sentence framing/disclosure + 3–4 bullet `Quick Picks` (zero winner recap in prose); or **(c) Lean listicle:** 40–60 word Answer Capsule (zero separate Key Takeaways box).
- [ ] **Single dated source-verification line** appears right under the lead/takeaways with links to live official docs.
- [ ] **Zero triple-stacked intros** and **zero duplicate comparison tables** (keep tables compact at 3–5 columns, responsive on mobile).
- [ ] **Zero duplicate closing sections** (only one *"How to choose"* wrap-up).
- [ ] **Each key fact stated once** in its dedicated section (not repeated 15–40×).

## AEO & Heading Hygiene
- [ ] **Strict `H1 → H2 → H3` hierarchy:** Every major section or ranked tool is an `H2` (`## 1. Name: Best for...`); zero flat `H3`-only tool walls and zero `H4` pseudo-headings.
- [ ] **Structured comparison/pricing table** appears near the top (first `H2`), with your product positioned clearly in row 1.
- [ ] **Ambiguous brand names disambiguated** in title, meta, and sentence 1 (zero unrelated namesakes in body copy).
- [ ] **Balanced, non-hype tone:** Plain ownership disclosure, accurate competitor strengths, honest *"Skip [Product] if"* boundaries (no empty buzzwords).
- [ ] **4–5 buyer-edge-case FAQs** under `## FAQs` / `## Common questions...` using `### Question?` and **2–3 sentence** self-contained answers (visible HTML structure for LLM parsing; `FAQPage` JSON-LD is not required).

## Metadata, Brand & CTR
- [ ] **SEO Title ≤60 characters**, front-loading primary query + concrete hook (check CMS template for doubled `| Brand | Brand` suffixes).
- [ ] **Meta Description ≤155 characters** — on alternatives pages, **never pitches/praises the competitor**.
- [ ] **Locale, voice & taxonomy match the brand** (e.g., US vs. UK spelling, natural contractions, consistent CMS tags).

## Factual Verification & Architecture
- [ ] **All competitor pricing, trials, free tiers, and platform limits verified today** against live official docs.
- [ ] **Own product claims 100% accurate** — zero unshipped/in-development features claimed as live; JSON-LD offers match visible pricing 1:1.
- [ ] **No cannibalization with existing blog posts or subdomains (`support.` / `help.`):** Overlapping help-center editorial URLs are 301-redirected or `noindex, follow` (never rely on cross-subdomain `rel="canonical"` on rewritten articles).

## Media & Links
- [ ] **Zero stale pricing charts, fake demos, AI filler art, or generic competitor homepage screenshots.**
- [ ] **Zero leaked raw image filenames** in body text; real product UI images have concise `alt` text.
- [ ] **Honest, direct conversion CTAs** match the real offer (e.g., `"Start a 3-day free trial"` vs. `"Start free"`) and point straight to signup/trial/pricing (never bounced to `/`).
- [ ] **Internal cluster cross-links** (`alternatives` ↔ `pricing` ↔ `vs`) and core product pages included, plus your own post on every competitor the article ranks or tabulates (no padding to a count); every URL verified HTTP 200.

---
Up: [[SKILL|SEO & AEO Blog Writing Skill]] | Sibling: [[article-templates]] | Related: [[AEO & SEO Anti-Patterns]] · [[00 - Primary Sources & Studies]]
