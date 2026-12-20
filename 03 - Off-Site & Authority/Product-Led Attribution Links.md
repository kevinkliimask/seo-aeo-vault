---
type: signal
domain: seo
tags: [seo, offsite, backlinks, product-led, referral, case-study]
confidence: medium
updated: 2026-12-09
---

# Product-Led Attribution Links ("Powered by")

A product whose output is published on the open web can put its name in front of every visitor to every customer's page. Treat this as a **referral and brand-mention channel first**. As a followed-link ranking tactic it sits inside Google's own list of link-spam examples.

## Case: Featurebase's "Powered by" Footer Link (Teardown, Dec 2026)
- Every customer feedback portal, changelog, roadmap, and help center carries a `Powered by Featurebase` footer link — on `<customer>.featurebase.app`, on customers' own custom domains, in widgets, and in emails.
- The link is **followed** (`rel="noreferrer"`, no `nofollow`) and **deep-links to the matching product page** (changelog → changelog page, roadmap → roadmap page) with UTM tags naming the customer, so every visit is attributable.
- **Removal is a paid add-on** ($69/month on the higher plans), so the default stays on for most accounts and removal becomes revenue.
- Result (third-party estimates): ~`11.7K` referring domains (Semrush), DR `84` (Ahrefs), almost all customer sites. Referral is ~25% of all traffic versus ~11% for organic search. The founders wrote that these links "drove a lot of traffic".

## What Google's Policy Says
Google's spam policies list these as link-spam examples:
- *"Widely distributed links in the footers or templates of various sites"*
- *"Keyword-rich, hidden, or low-quality links embedded in widgets that are distributed across various sites"*
- *"Requiring a link as part of a Terms of Service, contract, or similar arrangement without allowing a third-party content owner the choice of qualifying the outbound link"*

A followed footer link that customers must pay to remove matches the first and third. Third-party tools (DR, Authority Score) count these links at face value; whether Google does is unknown, and it may discount them or act on them.

## How to Use the Pattern Safely
1. **Qualify the link** with `rel="nofollow"`. Referral visits, branded searches, and brand co-occurrence are unaffected, and those are the signals that correlate with AI visibility (classic backlink volume correlates only `0.218` — see [[Earned Media & Unlinked Brand Mentions]]).
2. **Branded, visible, relevant:** plain "Built with / Powered by [Brand]" text linking to the page that describes what the visitor is looking at. No keyword anchors, no hidden links.
3. **Deep-link and tag it** (UTM with the source customer) so signups and purchases from the badge can be measured.
4. **Default on, removable on paid plans.** Removal is a real upgrade reason.
5. **Tell customers the link exists** in the product, not only in the terms.

## Limits
- **One case, not a study.** The mechanism was read from live pages; link counts and traffic are tool estimates.
- **Authority is not demand.** Featurebase's link base did not stop its mass-published blog from plateauing on mostly non-buyer traffic — see [[Publishing Velocity Myth]].
- Pair with [[Review Platforms & Third-Party Listicles]] and [[Reddit & Community Consensus]]; a footer badge does not create the third-party consensus AI answers rely on.

## Sources
- Google Search Central: [Spam Policies for Google Web Search — Link spam](https://developers.google.com/search/docs/essentials/spam-policies#link-spam) (quotes checked Dec 9, 2026)
- Featurebase (Sep 26, 2023): [Bootstrapping our startup to 100K ARR in a highly competitive market](https://www.featurebase.app/blog/bootstrapping-to-100k-arr)
- Featurebase (Dec 29, 2022): [We smashed our $1,000 MRR goal - here are the lessons we learned](https://www.featurebase.app/blog/growing-our-saas-to-1000-mrr)
- First-hand teardown of featurebase.app and customer portals (Dec 8–9, 2026) — see [[00 - Primary Sources & Studies]]

## Related Notes
- [[Earned Media & Unlinked Brand Mentions]]
- [[Review Platforms & Third-Party Listicles]]
- [[Publishing Velocity Myth]]
- [[Sitewide Quality Ratio & Helpful Content]]
- [[00 - Primary Sources & Studies]]
- [[SEO Fundamentals MOC]]
