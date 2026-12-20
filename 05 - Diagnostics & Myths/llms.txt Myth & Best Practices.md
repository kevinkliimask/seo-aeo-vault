---
type: myth
domain: aeo
tags: [aeo, myth, llms-txt, docs]
confidence: high
updated: 2026-12-04
---

# llms.txt Myth & Best Practices

**Myth:** *"Maintaining a detailed marketing `/llms.txt` boosts ChatGPT, Perplexity, or Google AI citations."*

**Reality:** Empirical studies (300k-domain citation analyses and server-log audits) and Google’s own guidance confirm `/llms.txt` has **no measurable impact on SEO rankings or AI search citations** (comparable to `<meta name="keywords">`). Verified AI search bots rarely fetch it; most traffic comes from SEO audit tools.

## Where It *Is* Actually Useful
- **Developer docs & coding agents:** Coding assistants and agentic browsers use auto-generated docs `/llms.txt` and `/llms-full.txt` files as token-efficient Markdown indexes instead of scraping HTML.

## Best Practices (Zero Manual Upkeep)
- **Let your docs platform generate it** (e.g., `/docs/llms.txt` and `/docs/llms-full.txt`). Many top AI-visibility sites skip root `/llms.txt` entirely and only expose auto-generated docs indexes.
- **If you keep a root `/llms.txt`:** Keep it tiny (~2–5 KB) — a short positioning summary, dynamic pricing/catalog pulled from code, top-level hub links (`/pricing`, `/features`, `/blog`), and pointers to your auto-generated `/docs/llms.txt`.
- **Never hand-maintain blog slugs or duplicated marketing/competitor copy** in `/llms.txt` or `/llms-full.txt` — it drifts silently and creates stale or contradictory claims (see [[Content Freshness & Live Verification]]).

## Related Notes
- [[AEO & AI Search MOC]]
- [[AEO & SEO Anti-Patterns]]
- [[Content Freshness & Live Verification]]
- [[Removing Dead Pages (404 vs 301)]]
