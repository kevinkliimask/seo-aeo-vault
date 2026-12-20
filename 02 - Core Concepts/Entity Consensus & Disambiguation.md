---
type: concept
domain: aeo
tags: [aeo, entities, positioning]
confidence: high
updated: 2026-12-04
---

# Entity Consensus & Disambiguation

Answer engines do not just rank URLs — they model **entities** (brands, products, categories, features) and estimate confidence from how consistently independent sources describe them.

## Core Rule: Claims vs. Proof
- **Your own site = claims.** Necessary so LLMs know your exact specs, pricing, and boundaries, but rarely sufficient on its own.
- **Independent third-party sources = proof.** When [[YouTube Mentions & Transcripts]], [[Reddit & Community Consensus]], [[Review Platforms & Third-Party Listicles]], and press all associate `[Brand]` with the same clear category phrase, LLM citation probability jumps sharply.
- **Focus sharpens association:** Publishing noisy, off-topic content dilutes what category an LLM associates your brand with.

## Disambiguating Shared / Generic Names
When a product or competitor shares a common word (e.g., a SaaS tool named "Spark" vs. unrelated data frameworks, email clients, or consumer brands):
1. Pair the brand name with its explicit **product category** in the SEO title, meta description, and opening sentence (`[Tool] [product category]`, not bare `[Tool]`).
2. Never stuff unrelated namesakes into body copy.
3. Expect mismatched broad-term impressions in GSC if the name is ambiguous — see [[Low-Value Impressions Myth]].

## Concrete Boundaries Beat Hype
LLMs extract verifiable facts and penalize vague marketing fluff (*"revolutionary"*, *"seamless"*, *"game-changing"*). Always state clear boundaries:
- Exact free vs. paid limits and pricing currency/cadence.
- What is included vs. what requires external accounts or fees.
- Exact export, lock-in, and ownership terms.
- Real published customer examples and verifiable outcomes.

## Related Notes
- [[Earned Media & Unlinked Brand Mentions]]
- [[Platform Citation Signatures]]
- [[Titles, Meta Descriptions & CTR]]
- [[AEO & AI Search MOC]]
