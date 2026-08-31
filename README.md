# aeo

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that checks blog content against AI Overview / LLM-citation best practices ("AEO" — Answer Engine Optimization).

Based on an internal AI Overview & LLM Best Practices guide (SALT.agency, Aug 2026), reworked into a checklist an LLM can apply directly to a draft or a content brief.

## Why

LLMs don't read a post as one narrative — text gets chunked into passages, and each passage is embedded and retrieved independently against a search query. A self-contained section with a quotable, front-loaded answer can get cited on its own; a section that leans on "as mentioned above" or an unresolved "it" can't. Every rule in this skill is a consequence of that one fact.

## What it checks

1. **Content structure & chunking** — section length, claim → reasoning → takeaway structure, quotable opening sentences, descriptive headings, tables for comparisons.
2. **Code snippets** — descriptive headings, intro before the code, one thing per snippet, annotated, fenced with a language tag.
3. **Entity & context clarity** — re-anchoring the product/entity name per section, one canonical term per concept, no pronoun chains, no unexplained acronyms.
4. **Structured data & schema** — Article/TechArticle, FAQPage, HowTo, and that schema matches visible content.
5. **Other technical considerations** — `robots.txt` AI-crawler access, `llms.txt`.
6. **Trust & freshness (E-E-A-T)** — visible byline, last-updated date, attributed statistics.

## Modes

**`review`** — audits an existing draft or published post. Output is a violations-only, numbered issue list: every checklist category is swept against the full text in turn, and each issue is reported as quote/location → why it breaks (chunking, entity matching, trust, or schema) → a ready-to-paste fix. No praise, no "what's already good" section.

**`brief`** — takes a short brief (title, agenda, target keywords) and produces a pre-write structure recommendation: H2/H3 outline, opening sentence per section, canonical term, comparison/code needs, schema types, internal links, and an E-E-A-T checklist — before a draft exists.

This skill does not write full posts from scratch.

## Install

Drop the skill into your global Claude Code skills directory:

```bash
git clone https://github.com/efimsamoylov/claude-skill-aeo.git ~/.claude/skills/aeo
```

Claude Code picks it up automatically based on `SKILL.md`'s frontmatter — invoke it explicitly with `/aeo`, or just ask Claude to review/audit a post for AI Overviews, or to turn a brief into a pre-write structure.

## Notes

- Default entity/product in the checklist is **Qodana** — swap the name throughout if you're using this for a different product; the mechanics don't change.
- Source guide is internal (not linked here); update the checklist in `SKILL.md` directly if the agency issues a revision, rather than forking a second skill.
