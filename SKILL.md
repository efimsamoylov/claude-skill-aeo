---
name: aeo
description: Review a blog draft against AI Overview / LLM citation best practices ("AEO"), or turn a content brief (title, agenda, target keywords) into a pre-write structure recommendation. Use when asked to check, audit, or optimize a blog post for AI Overviews, ChatGPT/Perplexity/Claude citation, LLM-readability, "AEO", or when given a brief and asked how to structure a post for AI search before it's written.
---

# AEO — AI Overview & LLM Best Practices

Source: SALT.agency guide for JetBrains / Qodana, August 2026 (internal reference doc, not public). This skill operationalizes that guide as a checklist plus two usage modes. If the agency issues an updated version, update the checklist below rather than creating a second skill.

Default entity/product: **Qodana**. If the draft or brief is for a different product, swap the entity name throughout — the mechanics stay the same.

## Why this checklist exists (context, keep in mind when judging edge cases)

LLMs don't read a post as one narrative. Text is chunked into segments (roughly a few hundred words), each embedded and retrieved independently against a query. **The unit of competition in AI search is the passage, not the page.** A section that is self-contained, front-loaded with a quotable answer, and doesn't depend on context from elsewhere in the article can be surfaced and cited on its own — even if the rest of the post is unrelated to the query. A section that depends on "as mentioned above" or an unresolved "it" becomes meaningless if retrieved alone, and is less likely to be cited at all.

Every rule below is a specific consequence of that fact. When something isn't explicitly covered, judge it by this test: **if this section were lifted out and shown with nothing else, would it still make sense and answer a specific question?**

## The checklist

### 1. Content structure & chunking
- Sections self-contained, **≤300 words**. Split anything longer.
- Each section follows: **claim/definition → reasoning/example → takeaway**. One idea per paragraph.
- The **first sentence** of each key section is a direct, quotable, self-contained answer or definition — not a lead-in. Expand after it, not before it.
- Clear **H2** per section (H3 to split further if a section runs long). Headings are descriptive and, where the section answers a specific question, phrased as that actual question (matches conversational/PAA-style queries) rather than a topic label.
- Short paragraphs and/or bulleted lists inside sections. If a list enumerates points covered elsewhere in the post, link each item to that section.
- Comparisons (tool vs. tool, feature vs. feature) go in a **table** with clear row/column headers, never prose-only.
- **Avoid:** rambling narrative intros before the real answer; multiple ideas crammed into one paragraph; screenshots used as a substitute for text; vague headings ("Advanced Tips", "How It Works") with no standalone context; "as mentioned above" / order-dependent references; comparative claims stated only in prose.

### 2. Code snippets
- Heading above the snippet is descriptive of what the code does, not "Example."
- 1–2 sentence plain-English intro *before* the code, stating intent — so meaning survives even if the snippet gets truncated.
- Each snippet does **one thing** (send a request, handle an error, parse JSON — pick one). Length: **200–600 characters** for a standard post, **600–1200** for tutorial-style content, still succinct.
- Annotate longer snippets (inline comments explaining what each part does).
- Proper markdown: fenced code block, triple backticks, **language always specified**.
- Explain the output/result in text *after* the block.
- **Avoid:** large undocumented code dumps; code shown as a screenshot/image; inline code in prose for anything beyond a literal function/variable/parameter name (don't inline whole expressions or calls).

### 3. Entity & context clarity
- **Re-anchor the entity name every section** — write "Qodana integrates with GitHub Actions," not "It integrates with GitHub Actions." Never assume the reader (or retriever) has seen the intro.
- **One canonical term per concept.** Pick the primary term, introduce a synonym once tied explicitly to it ("Static code analysis (sometimes called SCA)…"), then use the canonical term for the rest of the section — don't rotate freely between synonyms.
- Name the **specific product/feature** ("Qodana's Quality Gate"), not a generic label ("this feature", "the platform").
- Internal-link to the relevant Guide/Use Case pages with anchor text matching the destination's topic (e.g. "quality gates"), not "learn more" / "read here."
- **Avoid:** pronoun chains ("it… this… that…" across consecutive sentences); introducing a concept only via a synonym without ever tying it to the canonical term; unexplained acronyms (spell out at least once *per section*, since sections are retrieved independently — once in the intro isn't enough).

### 4. Structured data & schema
- **Article/TechArticle** schema on every post (headline, author, datePublished, dateModified, body).
- **FAQPage** schema only where content is genuinely Q&A-shaped — don't force it onto a heading that isn't really answering a discrete question.
- **HowTo** schema for step-by-step/procedural content.
- Schema must **match visible content exactly** — mismatches are a trust/retrieval red flag.

### 5. Other technical considerations
- `robots.txt` must not block AI crawlers (GPTBot, PerplexityBot, ClaudeBot, GoogleExtended, Amazonbot) unless deliberate.
- `llms.txt` — not a confirmed ranking/citation factor yet, but worth flagging as something to monitor.

### 6. Trust & freshness signals (E-E-A-T)
- Visible author byline with relevant credentials (e.g. a JetBrains engineer, not "the team").
- Visible "last updated"/"reviewed" date — especially important for tooling/CI/CD topics where guidance changes.
- Any statistic is attributed to a **named, linkable source** (benchmark, study, dataset).
- **Avoid:** unattributed numbers; no visible byline or date.

## Mode: `review` — auditing an existing draft

Trigger: user provides a finished or in-progress blog post and asks for a check/audit/optimization pass.

**Output is a violations-only audit. Never include a "what's done well" section, never praise, never summarize positives — only report problems and their fixes.**

1. Read the whole draft first to identify the entity/product name and canonical terms already in use.
2. Go through the six checklist categories **in order, one at a time, against the full text** — not a single section-by-section pass that mixes categories together. For each category, re-read the whole post specifically looking for that category's violations before moving to the next category. This catches cross-section patterns (e.g. a naming inconsistency that only shows up when you scan every mention of the entity name at once) that a single combined pass misses.
3. If a category has zero applicable content in this post (e.g. no code snippets, no comparisons), say so in one line — "Category N: not applicable, no code/tables in this post" — instead of silently skipping it. This proves the category was checked, not ignored.
4. Report every issue found using exactly this format, no extra framing text around it:

   **[N. Category] — short label**
   - Quote/location: the exact offending text, or its section if quoting the whole thing is unwieldy
   - Why this is a problem: one sentence tying it to the *specific mechanism* it breaks — chunking/retrieval (a section fails alone), entity matching (the model can't resolve what "it" refers to, or treats two spellings as different entities), trust signal (no provenance), or a schema/technical gap — not a generic "best practice says so"
   - Fix: the concrete replacement — actual rewritten sentence, heading, schema snippet, or anchor text, ready to paste in. Never just describe the fix ("make it shorter") without writing the fixed version.

5. Number issues sequentially across the whole audit (not per-category) so they can be referenced in the closing list.
6. Close with a flat, impact-ordered list: issue number + short label only, ordered by expected AEO impact (chunking/quotable-answer and entity-consistency issues usually rank above one-time technical/schema items, since those affect every section vs. one setting).

Do not rewrite the entire post unless asked — the deliverable is the numbered issue list with fixes, not a full rewritten draft.

## Mode: `brief` — recommendations before writing

Trigger: user provides a short brief (working title, agenda/angle, target keyword(s)) and wants structure guidance before a draft exists.

1. Confirm the primary entity/product (default: Qodana) and the primary keyword(s)/query the post should win.
2. Propose an **H2/H3 outline**: each section mapped to a sub-topic or keyword variant, sized to fit the ≤300-word chunk rule, and phrased as the actual question where the section is answering one (PAA-style).
3. For each proposed section, specify the **opening quotable sentence** it should lead with (draft it, don't just say "add one").
4. Decide upfront the **canonical term** for the core concept and note any synonyms that will need to be tied to it once, so the writer doesn't drift into synonym rotation later.
5. Flag where the agenda implies a **comparison** — recommend a table structure (columns/rows) instead of prose.
6. Flag where the agenda implies **code examples** — note expected snippet count, purpose-per-snippet, and the 200–600 / 600–1200 character targets.
7. Recommend the **schema type(s)** to plan for (Article/TechArticle always; HowTo if procedural; FAQPage only if genuinely Q&A).
8. Recommend **internal links** to existing relevant pages (e.g. the Static Code Analysis Guide, Use Cases) with anchor text tied to the destination topic.
9. Remind on **E-E-A-T setup**: who the named byline will be, that a "last updated" date needs to ship with the post, and that any planned statistic needs a source lined up before publish.

Output should read as a pre-writing brief the author can work from directly — outline plus the specific decisions (canonical term, schema types, table/code needs), not a restatement of the whole checklist.
