# SEO & AEO vault

Notes on how to rank in Google and get cited by AI answer engines (ChatGPT, Gemini, Perplexity, Google AI Overviews), plus a writing skill that turns those notes into blog articles. AEO stands for Answer Engine Optimization.

You don't need to read it all. Open the folder in an AI tool, paste the first prompt, and let the tool do the reading.

## Write articles with it

### 1. Get the folder

On this page, click **Code → Download ZIP** and unzip it. If you use git:

```bash
git clone https://github.com/kevinkliimask/seo-aeo-vault.git
```

### 2. Paste the first prompt

Open the folder in an AI tool that can read files and browse the web, such as Claude Code, Codex or Cursor. Fill in the brackets and paste this:

```text
This folder is an SEO and AI-search knowledge vault with a blog writing skill. Use it to plan and write blog articles for [COMPANY] ([WEBSITE]), which [WHAT YOU SELL AND TO WHOM].

Read these first:
- 00 - SEO & AEO Home.md
- skills/seo-aeo-writing-skill/SKILL.md and both files in its references folder
- 02 - Core Concepts/Search Intent & Commercial Conversion.md

Then read my whole site, including existing blog posts.

- Write in [LANGUAGE] and match the tone of my site.
- The vault was written mostly with software in mind. Adapt its examples to my business. The main action I want readers to take is [ACTION], at [LINK].
- Never invent prices, numbers, customer stories or competitor facts. Check them on official pages today and link them.
- Don't compete with my existing pages. Suggest updating one if it already covers the topic.

Don't write an article yet. First give me:
1. A fact sheet about my business, with the source page for each fact.
2. Questions about anything missing or unclear.
3. A plan for 8 to 10 articles in priority order, each with the target search phrase, the reader's intent, a working title, and the pages it should link to. Say which phrases you checked in search results and which are guesses.

Then recommend which article to write first and wait for my answers.
```

### 3. Write the articles

Answer its questions and correct the fact sheet. Every article relies on those facts. Then go one article at a time:

```text
Save the corrected fact sheet as fact-sheet.md. Then write article 1 using the skill, run the pre-publish checklist on it, and show me the article with the checklist results.
```

```text
List every price, number and claim in this article with its source, and mark anything you couldn't verify.
```

Read the article yourself before you publish it. AI tools can still get facts wrong.

## What's inside

| Folder or file | What it covers |
| --- | --- |
| [00 - SEO & AEO Home](<00 - SEO & AEO Home.md>) | Starting point, with links to everything else |
| [00 - Primary Sources & Studies](<00 - Primary Sources & Studies.md>) | The studies and Google docs behind the advice |
| [01 - MOCs](<01 - MOCs>) | Topic overviews ("maps of content") |
| [02 - Core Concepts](<02 - Core Concepts>) | Search intent, topic clusters, how AI tools choose sources |
| [03 - Off-Site & Authority](<03 - Off-Site & Authority>) | Reviews, Reddit, YouTube and press mentions |
| [04 - On-Page & Structure](<04 - On-Page & Structure>) | Headings, titles, article length, images, keeping posts fresh |
| [05 - Diagnostics & Myths](<05 - Diagnostics & Myths>) | Common mistakes, and what to do with weak pages |
| [The writing skill](skills/seo-aeo-writing-skill/SKILL.md) | The writing process, with [article templates](skills/seo-aeo-writing-skill/references/article-templates.md) and a [pre-publish checklist](skills/seo-aeo-writing-skill/references/pre-publish-checklist.md) |

## Optional extras

**Use the skill in every project.** From this folder, copy it to where your tool looks for skills.

Claude Code, then type `/seo-aeo-writing-skill`:

```bash
mkdir -p ~/.claude/skills && cp -R skills/seo-aeo-writing-skill ~/.claude/skills/
```

Codex, then mention `$seo-aeo-writing-skill`:

```bash
mkdir -p ~/.agents/skills && cp -R skills/seo-aeo-writing-skill ~/.agents/skills/
```

**Browse the notes in Obsidian.** In [Obsidian](https://obsidian.md), choose **Open folder as vault** and pick this folder. Links like `[[Topic Clusters & Internal Linking]]` work there, but show as plain text on GitHub.

## Good to know

- The notes were last updated in December 2026. Search and AI tools change quickly, so check a study's date before relying on it.
- Some advice comes from single cases rather than large studies. The sources note says which.
