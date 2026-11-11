---
name: obsidian-kb
description: Use this skill when the user wants to build, maintain, or query a Karpathy-style LLM-wiki inside their Obsidian vault. Triggers on requests to "ingest [thing] into my notes", "build a knowledge base in Obsidian", "set up an LLM wiki", "summarize this and put it in Obsidian", "what do my notes say about X", or any task where the right answer is "first read the user's compiled wiki, then update it". Implements the index-first / append-only-log / schema-doc / wikilink workflow from Karpathy's gist (gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) on top of the Obsidian MCP.
---

# obsidian-kb — Karpathy-style LLM wiki for any Obsidian vault

This skill implements the Karpathy "LLM wiki" pattern as a reusable workflow over the Obsidian MCP. It assumes the user has the Obsidian MCP installed and an Obsidian vault open. It does **not** assume any specific folder layout — it discovers the layout, or bootstraps one, on first use.

## The pattern (from Karpathy's gist)

Three layers:
1. **Raw sources** — immutable inputs (pasted articles, repo READMEs, PDFs, web clips). Live wherever the user keeps them; the wiki **points to** them, doesn't move them.
2. **The compiled wiki** — markdown notes the LLM writes, organized by topic, cross-linked with `[[wikilinks]]`.
3. **A schema doc** (`<topic>/CLAUDE.md` or similar) — tells future LLM sessions how the wiki is structured and what conventions apply.

Three workflows the LLM runs against the wiki:
- **Ingest** — process a new source, write/update topic pages, refresh `index.md`, append to `log.md`.
- **Query** — answer a user question by reading `index.md` first, then targeted topic pages, then synthesizing with citations.
- **Lint** — periodic health check for stale claims, orphan pages, missing cross-references.

## Folder convention (per topic / kb)

Each knowledge base lives under a topic folder in the vault (e.g. `Projects/`, `Research/`, `Books/`, `People/`). Inside that folder:

```
<Topic>/
  CLAUDE.md          # schema + workflows (read once per session if writing)
  index.md           # catalog — ALWAYS read first
  log.md             # append-only ingest log, newest at top
  _skills-matrix.md  # optional: cross-reference table for CV/skills KBs
  <Entry>.md         # one note per entry (project, paper, book, person, etc.)
```

Cross-topic refs use folder-prefixed wikilinks: `[[Projects/lifeBot]]`, `[[People/Jane Doe]]`. This avoids Obsidian picking the wrong note when titles collide.

## Frontmatter convention

Every entry note carries minimal frontmatter so it can be queried later:

```yaml
---
type: project | paper | book | person | concept | source
status: active | maintenance | archived | draft
tags: [tag1, tag2]
# topic-specific fields below
---
```

## Workflows

### Ingest

When the user says "add this to my notes", "ingest this", "summarize this and save it", "compile my notes on X":

1. **Locate the right topic.** Use `mcp__obsidian__obsidian_search_vault` with a filename search for `index.md` — every topic folder has one, so the hits enumerate the available topics. If no `index.md` comes back for any plausible topic, ask the user where to put it OR offer to bootstrap a new one (see Bootstrap below).
2. **Read `<Topic>/CLAUDE.md`** for the schema if it exists. If it doesn't, infer from existing notes in the folder and propose creating one.
3. **Read the source thoroughly.** Don't write a stub. The whole point of compiling is that querying is cheap later.
4. **Write or overwrite `<Topic>/<Entry>.md`** following the schema in CLAUDE.md (or this skill's defaults if no schema exists). Always include: elevator pitch, key facts, "Related" wikilinks section, "Status / known gaps".
5. **Update `<Topic>/index.md`** — add the new entry under the right section. If the catalog has tables/filters, slot it in.
6. **Append to `<Topic>/log.md`** — `## [YYYY-MM-DD] ingest | <Entry> — <one-line reason>` at the top of the file (newest first). Use `mcp__obsidian__obsidian_edit_note` with `mode: prepend`.
7. **If a `_skills-matrix.md` or other cross-cutting index exists**, update it.

### Query

When the user asks a knowledge question that the wiki might cover ("what do my notes say about X", "tell me about Y from my research", "write a summary using my book notes"):

1. **Read `<Topic>/index.md` FIRST.** Always. Even if you think you remember.
2. From the catalog, identify the relevant entry notes and read them.
3. Synthesize with **explicit citations** to the entry notes (`see [[Topic/Entry]]`).
4. **If the synthesized answer is reusable** (e.g. a tailored CV bullet, a literature review, a comparison table), file it back into the vault under a sensible path (`CV/<job-slug>.md`, `Reviews/<topic>.md`, etc.) so the user doesn't have to ask twice.

### Lint

When the user says "check my notes", "lint my KB", "anything stale in <topic>":

1. Read `<Topic>/index.md`, then every entry note in the topic folder — `obsidian_search_vault` (filename search, scoped to the topic folder) to enumerate them, then `obsidian_read_note` per hit. There is no batch read; read them one at a time.
2. Report:
   - **Orphan notes** — entry files not listed in `index.md`.
   - **Broken wikilinks** — `[[X]]` references whose target doesn't exist.
   - **Stale claims** — entries marked `status: active` whose underlying source (repo, paper revision, etc.) hasn't been touched in N months, or whose external claims contradict the current state.
   - **Missing cross-references** — entries that obviously relate but don't link to each other.
   - **Schema drift** — entries missing required frontmatter fields.
3. Offer to fix each finding interactively. Don't auto-fix without confirmation unless the user said "lint and fix".

### Bootstrap (a brand new topic)

When the user wants a KB for something they don't have yet:

1. Confirm the topic name and folder path.
2. Write `<Topic>/CLAUDE.md` — schema doc using the defaults above, customized to the topic (a Books KB needs `author/year/rating` frontmatter; a Papers KB needs `arxiv_id/venue/year`; a Projects KB needs `github/local_path/languages`).
3. Write a stub `<Topic>/index.md` and an empty `<Topic>/log.md`.
4. Tell the user it's ready and ask what to ingest first.

## Hard rules

- **Always go through the Obsidian MCP** (`mcp__obsidian__obsidian_read_note`, `obsidian_create_note`, `obsidian_edit_note`, `obsidian_search_vault`, `obsidian_move_note`, `obsidian_create_directory`). Every tool takes a vault id as its first argument — this vault is `kb`. Going through the MCP rather than raw file writes is what gets you atomic creates, `etag` preconditions on edits, backlink rewriting on move, and trash-instead-of-destroy on delete.
- **Index-first.** Every query reads `index.md` before anything else. Every ingest updates `index.md`.
- **Newest-first log.** Use `obsidian_edit_note` with `mode: prepend` for `log.md` so the most recent entry is on top without re-reading the file.
- **Never invent.** If a fact isn't in the source, don't write it into the wiki. The whole point of the compiled layer is that future-you trusts it.
- **If the wiki conflicts with the live source, trust the source and update the wiki.** Memories decay; the source of truth doesn't.
- **Wikilinks use folder paths** (`[[Projects/lifeBot]]`) not bare titles, so collisions don't break.
- **Frontmatter is mandatory** on entry notes. It's how queries stay fast.

## Example: bootstrapping a "Papers" KB from scratch

User: "I want to start tracking the LLM-training papers I read in Obsidian, like Karpathy does."

1. Confirm: `Papers/` folder, schema fields = `arxiv_id, venue, year, authors, status (read|skimmed|todo), tags`.
2. Write `Papers/CLAUDE.md` with the schema and ingest/query/lint workflows above, customized: ingest = paste arxiv URL → fetch abstract → write summary page → update index by year and by topic.
3. Write `Papers/index.md` (catalog by year, by topic, by status) and an empty `Papers/log.md`.
4. Reply: "Ready. Drop me an arxiv URL and I'll ingest the first paper."

## Notes on evolution

This skill is intentionally conservative — it codifies the Karpathy pattern without adding novelty. As the user's vault grows, *the user's own per-topic CLAUDE.md docs* become the source of truth for topic-specific conventions, and this skill defers to them.

## Origin

This skill was extracted from the bootstrap of Agustin Blaumann's Projects/Work KB on 2026-04-06. The full source repo (CLI tooling, lint scripts, install instructions) lives at [github.com/ab2891/obsidian-kb](https://github.com/ab2891/obsidian-kb) — install the skill from there with `npx skills add ab2891/obsidian-kb` once published.
