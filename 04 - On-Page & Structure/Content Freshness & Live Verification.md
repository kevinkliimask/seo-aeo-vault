---
type: technique
domain: content
tags: [seo, aeo, freshness, fact-checking]
confidence: high
updated: 2026-12-04
---

# Content Freshness & Live Verification

AI search engines heavily weight **recency and factual accuracy**. Unlike older SEO eras where a post could coast unchanged for two years, AEO rewards living, verified pages.

## Why Freshness Is Non-Negotiable
- Empirical AEO analyses indicate pages untouched for **3–6 months are ~3× more likely to lose AI citations**.
- Citation volatility is high (**40–60% of cited domains change monthly** — see [[Citation Economy & Zero-Click Search]]).
- **Quarterly updates** to pricing, comparison, and "best of" pages are now the baseline to hold share of voice.

## Mandatory Live Fact-Checking Protocol
Before drafting *or* refreshing any competitor or pricing article:
1. **Verify directly against live official sources** (pricing pages, billing/credit docs, FAQs, publishing/export docs).
2. **Never recycle facts from older blog posts or training memory.** SaaS pricing tiers, credit top-up rules, free-tier restrictions, and built-in features change constantly — repeating stale claims destroys buyer trust and causes LLMs to drop citations when official sources contradict you.
3. **Never claim unshipped features for your own product.** Clearly separate live capabilities from coming-soon roadmap items.
4. **Date your verification once near the top:**
   ```markdown
   *Pricing and product details verified [Month Day, YYYY] against [Official Pricing](...), [Official Docs](...), and [Your Pricing](...).*
   ```
5. **Update real `dateModified` only when content actually changes** — fake build-time `lastmod` timestamps in `sitemap.xml` are discounted by Google.

## Related Notes
- [[Citation Economy & Zero-Click Search]]
- [[Images, Media & Visual Policy]]
- [[AEO & SEO Anti-Patterns]]
- [[SKILL|SEO & AEO Blog Writing Skill]]
- [[Content Execution MOC]]
