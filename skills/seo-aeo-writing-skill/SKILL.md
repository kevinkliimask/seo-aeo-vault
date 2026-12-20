---
name: seo-aeo-writing-skill
description: >-
  Product-agnostic framework to research, structure, write, and audit blog
  articles optimized for traditional SEO and Answer Engine Optimization (AEO —
  ChatGPT, Gemini, Google AI Mode, AI Overviews, Perplexity). Use when drafting
  new articles, refreshing existing posts, building competitor clusters
  (alternatives, pricing, vs), or auditing headings, copy, metadata, and media.
tags: [skill, seo, aeo, writing]
updated: 2026-12-09
---

# Generalized SEO & AEO Blog Writing Skill

A reusable, product-agnostic playbook for writing articles that rank in Google,
earn citations in AI answer engines, and convert high-intent buyers — without
word-count bloat, stale facts, or decorative filler.

> Before drafting, define a brief **Product Truth Sheet** (verified plans,
> pricing, free-tier/trial limits, core capabilities, honest boundaries, and
> canonical URLs for `[PRODUCT]`). Use
> [article-templates.md](./references/article-templates.md) for exact Markdown
> skeletons and [pre-publish-checklist.md](./references/pre-publish-checklist.md)
> before shipping.

---

## 1. End-to-End Writing Workflow

1. **Lock search intent, cluster role & check for cannibalization:** Choose one
   clear angle — `[competitor] pricing`, `[competitor] alternatives`,
   `[A] vs [B]`, migration/conversion guide, or commercial how-to guide. Check
   existing blog AND subdomain/help-center URLs (`support.`, `help.`) so you do
   not create competing pages.
2. **Verify live facts first (non-negotiable):** Check live official competitor
   pricing, free-tier/trial restrictions, usage limits, top-ups, export terms,
   and platform limits. Never trust older reviews or training memory.
3. **Outline with strict headings & word budget:** Lock `H1 → H2 → H3` nesting
   and target word count before writing prose.
4. **Draft front-loaded, balanced, citation-ready copy:** Non-redundant opening
   (either Answer-First Capsule OR Framing + 3–4 bullet Quick Picks / Key
   Takeaways), single dated verification line, compact comparison table near the
   top, `[PRODUCT]` surfaced early, each fact stated once, 4–5 tight FAQs.
5. **Run the QA checklist:** Audit every draft against
   [pre-publish-checklist.md](./references/pre-publish-checklist.md).
6. **Review before publishing:** Present a draft (or side-by-side diff for
   refreshes) for human approval before overwriting live CMS content.

---

## 2. Word-Count Budgets & Anti-Bloat Rules

Unedited AI drafts bloat to 3,000–5,500 words, which hurts reader engagement
and dilutes AI passage extraction. Stay strictly within intent budgets:

| Article Type | Target Words | Headings | Goal |
| --- | --- | --- | --- |
| Competitor pricing / `X vs Y` | **1,200–1,600** | 8–12 | Fast price/trade-off lookup + comparison |
| Competitor alternatives listicle | **1,500–2,000** | 10–14 | Ranked shortlist with clear differentiation |
| Broad pillar / how-to / migration guide | **1,700–2,500** | 12–20 | Practical end-to-end decision & execution guide |

**Hard anti-bloat rules:**
- **Never triple-stack redundant intros:** Do not repeat the same winners across
  a `Key Takeaways` box, a prose `"Short answer:"` paragraph, AND an overview.
  Pick one clean above-the-fold pattern (see Section 3).
- **State every fact once.** Put prices, limits, and caveats in their dedicated
  section (plus the summary table or FAQ when helpful) — never repeat them
  15–40 times.
- **One closing decision section only.** Never write two overlapping *"Which
  should you choose?"* wrap-ups back-to-back.

---

## 3. Winning Article Anatomy (First 30% Front-Loading)

1. **Choose ONE Non-Redundant Opening Pattern:**
   - **How-To / Educational Guides (no top table):** 1–2 sentence hook framing
     the reader's problem → styled **`Key Takeaways` box (3–4 tight bullets)** →
     first `H2`.
   - **Commercial Listicles / Alternatives — Option A (Hybrid Quick Picks, best
     when your CMS has a styled `Key Takeaways` box):** 1–2 sentence framing +
     plain ownership disclosure (do *not* list winners in prose) → **3–4 bullet
     `Key Takeaways / Quick Picks` box** with anchor links and starting prices.
   - **Commercial Listicles / Pricing — Option B (Lean Answer Capsule):** Direct
     **40–60 word Answer Capsule** answering the query immediately + brief
     ownership/methodology disclosure.
2. **Single Source-Verification Line:** Directly beneath the lead/takeaways,
   cite live official links and today's verification date once:
   ```markdown
   *Pricing and product details verified [Month Day, YYYY] against [Competitor Pricing](...), [Competitor Docs](...), and [Product Pricing](...).*
   ```
3. **Compact Summary / Comparison Table Near the Top:** Put a clean **3–5 column**
   pricing or comparison table inside the first `H2` (never duplicate it with a
   second 8–10 column table at the bottom). Surface `[PRODUCT]` in row 1.
4. **Focused Body Sections:** Follow the intent-specific skeleton in
   [article-templates.md](./references/article-templates.md).
5. **Buyer-Focused FAQs (4–5 Questions):** Real decision edge cases (limits,
   free-tier/trial reality, cancellation/uninstall, ownership/privacy, platform
   limits) in 2–3 self-contained sentences each.

---

## 4. AEO Optimization Rules (ChatGPT, Gemini, Google AI Mode, Perplexity)

- **Strict `H1 → H2 → H3` hierarchy:** Every major section or ranked alternative
  MUST be an `H2` (`## 1. [Tool]: Best for...`); use `H3` strictly for
  sub-steps or FAQ questions. Never dump 7–15+ `H3`s under a wrapper `H2` or
  create bold pseudo-`H4` walls.
- **Self-contained extractable blocks:** Write opening paragraphs, table cells,
  and FAQ answers so an LLM can quote any single block verbatim with full context.
- **Structured visible FAQs (not schema magic):** End with `## FAQs` (or
  `## Common questions about [Topic]`) using `### Question?` headings and
  2–3 sentence answers. Clean HTML structure drives LLM extraction; Google
  retired `FAQPage` rich results in May 2026 and controlled testing (Ahrefs,
  1,885 pages) showed JSON-LD alone does not lift AI citations.
- **Disambiguate generic/shared names immediately:** When a competitor or
  product shares a common word, pair it with its explicit category in the title,
  meta description, and opening sentence — never mention unrelated namesakes.
- **Balanced, methodology-backed tone beats self-serving hype:** Seer
  Interactive (Feb 2026) measured a ~30% MoM drop in ChatGPT listicle citations.
  Disclose ownership plainly, credit competitor strengths, state honest
  *"Skip [Product] if"* boundaries, and strip empty adjectives (*revolutionary,
  seamless, game-changing*).
- **Explicit boundaries & verifiable proof:** State exact free vs. paid/trial
  limits, platform caveats, third-party fees, and real published user proof.
- **Plan quarterly refreshes:** AI citations churn rapidly — keep pricing,
  trials, and `dateModified` genuinely updated.

---

## 5. Copy, CTR & Conversion Rules

- **SEO Title:** **≤60 characters.** Front-load the target query, add the year
  when timely, and include a crisp value hook. Check your CMS title template so
  you never double the brand suffix (`Title – Brand | Brand`).
- **Meta Description:** **≤155 characters.** Lead with the buyer's decision and
  differentiators.
  - **Never pitch or praise the competitor on an alternatives page.** Lead with
    the alternatives and why switchers compare them.
- **Prioritize commercial & comparison intent** (`alternatives`, `pricing`,
  `vs`, migration guides) over pure `"free"`-only clickbait.
- **Match the competitor to the buyer:** Build clusters first for competitors
  whose customers need `[PRODUCT]`. Comparison traffic from a neighbouring
  category signs up but rarely pays, so for adjacent tools write the angle
  where `[PRODUCT]` is the answer (migrating or extending what the reader
  already built). Judge posts on purchases per landing page, not signups.
- **Never claim unshipped features as live:** Keep roadmap / in-development
  features clearly separated from live capabilities.
- **Honest, direct conversion CTAs:** Match button/link copy to your real offer
  (e.g., `"Start a 3-day free trial"` if there is no free plan — never
  `"Start free"`). Point links straight to signup, trial, or pricing — never
  bounce readers back to a generic homepage `/`.

---

## 6. Images, Visuals & Links Policy

- **Images are optional and NOT required** for SEO or AEO rankings. Clean
  3–5 column Markdown tables outperform decorative graphics for both readers
  and LLMs.
- **Strip or avoid visuals that hurt credibility:**
  - Stale charts/infographics with outdated pricing baked into the image.
  - Fake or hand-coded simulated demos claiming to be real product output.
  - Generic AI filler art pushing the direct answer below the fold.
  - Promotional competitor homepage/hero screenshots (they add clutter and go
    stale quickly).
  - Leaked raw filenames left in body text (e.g., `hero-desktop.jpg`).
- **When to include media:** Only real, verified product UI screenshots or short
  videos that clarify a concrete capability or workflow step, with concise `alt`
  text.
- **Link hygiene:**
  - Cross-link the full topic cluster (`alternatives` ↔ `pricing` ↔ `vs`).
  - Include natural links to core product pages (`/pricing`, flagship feature
    pages, direct signup/trial).
  - Link what the article names: every cluster sibling, your own post on any
    competitor it ranks or tabulates, the product/feature pages behind its
    claims, pricing, and signup. Never pad links to reach a count.
  - Verify every external doc and internal URL returns HTTP 200.

---

## 7. CMS, Subdomain & Publishing Rules

- **Single source of truth:** Keep blog content inside one CMS rather than
  shadowing it with hardcoded overrides in application code.
- **Eliminate subdomain cannibalization cleanly:** If a help center (`support.`)
  hosts rewritten editorial articles on the same topics as `/blog/*`, do **not**
  rely on cross-subdomain `rel="canonical"` (Google ignores canonicals on
  non-duplicate content). Use **301 redirects** to `/blog/*` or `noindex, follow`
  on the help-center copy.
- **Publish full clusters together:** On established sites, batch-publishing a
  verified topic cluster (`alternatives` + `pricing` + `vs`) carries no Google
  velocity penalty and ensures internal cross-links work on day one with zero
  404s.
- **Volume is not the strategy:** No velocity penalty is not a reason to publish
  hundreds of templated posts. Growth plateaus and the traffic is rarely buyers
  (Featurebase, 2026: 613 posts, ~22 extra visits per post per month, flat after
  August). Complete and improve the clusters for direct competitors before
  covering new names.

---

## Vault Cross-Links
- [[Search Intent & Commercial Conversion]] · [[Publishing Velocity Myth]]
- [[00 - SEO & AEO Home]] · [[00 - Primary Sources & Studies]] · [[Content Execution MOC]] · [[AEO & AI Search MOC]]
- [[Answer-First Structure & Word Budgets]] · [[Heading Hierarchy & Extractability]]
- [[Structured Data & FAQPage Schema]] · [[Content Freshness & Live Verification]]
- [[Images, Media & Visual Policy]] · [[Topic Clusters & Internal Linking]]
- [[AEO & SEO Anti-Patterns]] · [[article-templates]] · [[pre-publish-checklist]]
