# obsidian-kb

A Karpathy-style **LLM wiki** workflow for any [Obsidian](https://obsidian.md) vault, packaged as a Claude / Copilot CLI / Gemini CLI **skill**.

> Three folders, an `index.md`, an append-only `log.md`, a schema doc, and a discipline of "compile sources into the vault, then query the vault first." Karpathy [described](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) this pattern in April 2026 as his replacement for RAG. This repo turns it into a reusable skill.

## What it does

- **Ingest** new sources (repos, papers, books, web articles, conversations) into your vault as compiled markdown notes with wikilinks, frontmatter, and a per-topic catalog (`index.md`).
- **Query** the vault index-first, so future LLM sessions don't re-read your raw sources every time.
- **Lint** the vault for orphan notes, broken wikilinks, stale claims, and schema drift.
- **Bootstrap** a new topic KB with sane defaults: `CLAUDE.md` schema, `index.md` catalog, empty `log.md`.

It is **agnostic** to topic — works equally well for projects, research papers, books, recipes, people, gym programs, anything you'd want to chat with later.

## Install

> Status: pre-release. The skill works locally; the npm-style installer is not published yet.

Manual install for Claude Code:

```bash
git clone https://github.com/ab2891/obsidian-kb ~/src/obsidian-kb
ln -s ~/src/obsidian-kb/skills/obsidian-kb ~/.claude/skills/obsidian-kb
```

You'll also need the [Obsidian MCP server](https://github.com/) configured in your Claude / Copilot client and pointed at your vault.

## Use

After install, just talk to Claude:

- "Add this paper to my Papers KB: https://arxiv.org/abs/..."
- "What do my notes say about test-time training?"
- "Lint my Projects KB."
- "Bootstrap a Books KB from scratch."

The skill auto-triggers on phrases like *ingest*, *put this in Obsidian*, *what do my notes say*, *lint my KB*, *summarize this and save it*.

## How it's structured

```
obsidian-kb/
├── README.md
└── skills/
    └── obsidian-kb/
        └── SKILL.md      # the skill itself — the whole workflow
```

The skill is intentionally a single self-contained `SKILL.md`. Topic-specific conventions live in **your** `<Topic>/CLAUDE.md` files inside your own vault — the skill defers to them.

## Companion CLI

For use cases where an LLM isn't in the loop — cron-driven lint, git pre-commit hooks for vault sanity, scripted bootstrap of new topic KBs — see the standalone **[`obsidian-kb-cli`](https://github.com/ab2891/obsidian-kb-cli)** repo, published as `obsidian-kb-cli` on npm:

```bash
npm i -g obsidian-kb-cli
obkb lint /path/to/vault
obkb bootstrap Papers --vault /path/to/vault --template papers
obkb index Projects --vault /path/to/vault > new-index.md
```

The two halves share conventions; the skill ingests/queries via the Obsidian MCP and the CLI handles the maintenance/scripting side.

## Conventions (the short version)

Each KB lives under one folder in your vault:

```
<Topic>/
  CLAUDE.md          # schema + workflows for this topic
  index.md           # catalog — read first, every time
  log.md             # append-only ingest log, newest at top
  <Entry>.md         # one note per entry
```

Cross-topic wikilinks always use the folder prefix (`[[Projects/lifeBot]]`, not `[[lifeBot]]`).

## Why not just RAG?

Karpathy's argument, paraphrased: RAG retrieves chunks, but a chunk is not knowledge. A good knowledge base is *compiled* — distilled, deduplicated, cross-referenced, and pruned of dead claims by an agent that actually understood the source. Markdown + wikilinks is enough; an index file beats a vector DB for the way humans actually browse; and the output is usable by humans too. This skill implements that argument.

## Status

- ✅ `obsidian-kb` SKILL.md (the workflow)
- ✅ Standalone `obkb` CLI as a separate repo + npm package: [obsidian-kb-cli](https://github.com/ab2891/obsidian-kb-cli)
- 🚧 Published install via `npx skills add` / listing on skills.sh
- 🚧 Example KB templates (Projects, Papers, Books, People) — currently shipped as `obkb bootstrap` templates in the CLI

## License

MIT.
