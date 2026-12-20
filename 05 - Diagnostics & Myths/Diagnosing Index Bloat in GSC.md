---
type: diagnostic
domain: seo
tags: [seo, diagnostics, gsc, index-bloat]
confidence: high
updated: 2026-12-04
---

# Diagnosing Index Bloat in GSC

Because Google does not expose an explicit "Helpful Content score," use these five diagnostic checks in **Google Search Console (GSC)** and product analytics to measure whether low-value pages are dragging down your site.

## 1. Submitted vs. Indexed Ratio
Go to **Indexing → Sitemaps** and compare submitted URLs vs. indexed URLs:
- **90–100% indexed:** Healthy.
- **70–89% indexed:** Minor drag — audit unindexed URL patterns.
- **50–69% indexed:** Significant quality or crawl efficiency problem.
- **Below 50% indexed:** Systemic sitewide quality issue.

## 2. `Crawled – currently not indexed` by Folder
Go to **Indexing → Pages → Crawled – currently not indexed** and group URLs by path prefix (`/blog/*`, `/directory/*`, `/alternative/*`, query params).
- This status is rarely a technical bug — it means Googlebot crawled the page, evaluated it, and decided it did not add enough unique value to index.
- Look for thin programmatic templates, orphaned pages with zero internal links, or near-duplicate parameter URLs.

## 3. 90-Day Dead-Weight Ratio
Export all indexed pages and count what percentage received **0 clicks** (or <10 impressions) over 90 days, broken down by template/folder.
- Compare against your `sitemap.xml` URL distribution: if 60–70% of sitemap URLs come from a templated folder generating <1% of organic clicks and conversions, you have index bloat.

## 4. New-Page Indexing Speed & Ceiling
Publish a genuinely strong, well-linked article:
- **Healthy site:** Indexed within 1–3 days and tested on page 1–2 for reasonable queries.
- **Suppressed site:** Sits unindexed for weeks or hits an artificial ranking ceiling on page 3–5 despite strong content.

## 5. Core Update Inflection Check
Plot 12–16 months of non-branded clicks against Google Core Update dates. A sitewide quality suppression appears as a synchronized step-down across *all* folders (including good pages) right on a core rollout.

## Remediation Actions
- Prune dead/thin templates — see [[Removing Dead Pages (404 vs 301)]].
- Use `noindex` on pages that must exist for users/ads (e.g., paid ad variants, utility pages) without polluting search.
- Add real internal links from core hubs to pages worth keeping — see [[Topic Clusters & Internal Linking]].

## Related Notes
- [[Sitewide Quality Ratio & Helpful Content]]
- [[Removing Dead Pages (404 vs 301)]]
- [[Low-Value Impressions Myth]]
- [[SEO Fundamentals MOC]]
