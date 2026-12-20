---
type: diagnostic
domain: seo
tags: [seo, pruning, redirects, 404, 301]
confidence: high
updated: 2026-12-04
---

# Removing Dead Pages (404 vs 301)

When pruning thin, orphaned, or zero-traffic pages (such as unused programmatic templates), teams often instinctively add bulk `301` redirects to the homepage or `/blog`. That is usually a mistake.

## Decision Matrix: Clean 404 vs. 301 Redirect

| Situation | Best HTTP Status | Why |
| --- | --- | --- |
| **0 traffic, 0 meaningful backlinks, no exact replacement** | **Clean `404` (or `410`)** | Tells Googlebot to drop the dead URL from the index cleanly; avoids soft-404 clutter and redirect sprawl. |
| **Has real traffic, backlinks, or an exact 1:1 replacement page** | **`301` Redirect** to the exact replacement | Preserves link equity, bookmarks, and active referral traffic cleanly. |
| **Needed for paid ads or direct links only, not organic search** | **Keep `200` + `noindex`** (and remove from `sitemap.xml`) | Preserves campaign landing pages without hurting your [[Sitewide Quality Ratio & Helpful Content]]. |

## Why Bulk 301s to Generic Pages Backfire
- Redirecting dozens of dead pages to `/` or a generic index page is treated by Google as a **soft-404**, slows down de-indexing, and adds permanent config maintenance debt.

## Cleanup Checklist When Deleting Routes
1. Confirm no active paid ads (Google, Meta, X), emails, or partner links point to the removed URLs.
2. Remove the routes from `sitemap.xml`.
3. Remove any old redirects pointing *into* the deleted routes (avoid redirect-to-404 chains).
4. Update `/llms.txt`, `/llms-full.txt`, navigation, and internal links so AI crawlers and users point to live canonical pages instead.
5. Delete unused templates, configs, types, and dead exports so the codebase stays clean.

## Related Notes
- [[Sitewide Quality Ratio & Helpful Content]]
- [[Diagnosing Index Bloat in GSC]]
- [[Topic Clusters & Internal Linking]]
- [[SEO Fundamentals MOC]]
