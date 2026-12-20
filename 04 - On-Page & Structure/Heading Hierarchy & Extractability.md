---
type: technique
domain: content
tags: [seo, aeo, onpage, headings, tables]
confidence: high
updated: 2026-12-04
---

# Heading Hierarchy & Extractability

AI crawlers and Google AI Mode do not read a page like a novel — they chunk pages by heading boundaries and lift self-contained passages and tables. Disorganized heading nesting can cause strong content to be skipped entirely.

## Strict `H1 → H2 → H3` Rules
- **One `H1` per page** (the article headline).
- **Every major section or ranked alternative MUST be an `H2`.**
- **Use `H3` strictly for sub-points inside an `H2`** (such as numbered workflow steps or individual FAQ questions).
- **Never dump 15+ `H3`s under 1–2 `H2`s:** Flat `H3`-only lists break Table of Contents generation, flatten semantic structure, and directly correlate with Google AI Mode citation drops.

## Designing Extractable Passages
- **Self-contained paragraphs:** Write opening sentences under each `H2` so an LLM can quote that single paragraph verbatim without needing the previous section for context.
- **Clean Markdown tables over prose walls:** Tables with explicit column headers (`Tool | Output | Free Tier | Entry Paid | Key Limitation`) are among the easiest structures for LLMs to parse and compare accurately.
- **Explicit formatting for skimmability:** Bold lead-in labels on bullets (`- **Best for:** ...`, `- **Trade-off:** ...`) help both human scanners and semantic chunkers isolate facts cleanly.

## Related Notes
- [[Answer-First Structure & Word Budgets]]
- [[Structured Data & FAQPage Schema]]
- [[Images, Media & Visual Policy]]
- [[AEO & SEO Anti-Patterns]]
- [[Content Execution MOC]]
