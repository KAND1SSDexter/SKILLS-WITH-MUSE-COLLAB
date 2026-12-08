# Skills Collection — with Muse

A collection of **235,514 SKILL.md files** gathered from [skills.rest](https://skills.rest) on 2026-12-08, out of 419,230 indexed skill pages. The rest could not be downloaded — mostly because the linked GitHub paths are dead.

## What's here

- **Releases** hold the full collection as 10 compressed archives, one per shard (`skills-shard-0.tar.gz` … `skills-shard-9.tar.gz`). Each archive contains one folder per skill, with `SKILL.md` and `meta.json` (source URL, title, raw URL used).
- **`manifest.jsonl`** (in the release) lists every skill with its shard, title, source URL and byte size, so you can find anything without opening the big archives.
- **235,514 skills, ~2.45 GB uncompressed, ~700 MB compressed.** Median skill is ~7.4 KB.

## What the analysis found

- Only about **115,000 distinct skill names** — 60% share a name with another skill, and 30% of files are byte-identical copies. The true distinct count by content is ~181,000.
- This is a **Claude Code / AI-coding-agent catalogue**: web development and AI-agent work are about a third of it; JS/TS first, Python second; Claude mentioned in titles nearly 5× as often as OpenAI; MCP in 4,000+ titles.
- About **45–55% are genuinely usable** as-is. 20–25% are thin stubs pointing at companion files (`scripts/`, `references/`, `workflow.md`) that were not collected, and 20–25% are bloated doc dumps.
- About **6,600 skills are mostly Chinese, Japanese or Korean** inside, despite English titles.
- Full analysis: see `analysis.md` in the release assets (or in this repo once added).

## Licence — read this first

**This repo is private for a reason.** No licence is recorded for ~85% of these skills (~200,000 files), which legally means all rights reserved. Only ~15% declare a licence in their file, mostly MIT.

- Private use and learning from the collection: fine.
- Publishing it publicly, or building a commercial product on it: **not safe as-is**. A per-repo licence check (16,633 source repos) is needed first; after that, roughly 27,000 skills would be cleanly publishable.
- Keep the `meta.json` attribution with each skill.

## Layout

```
skills-shard-N.tar.gz   one archive per shard (N = 0–9)
  <slug>/
    SKILL.md            the skill itself
    meta.json           source URL, title, raw URL used
manifest.jsonl          every skill: slug, shard, title, source_url, bytes
README.md               this file
analysis.md             deep analysis of the whole collection
```

## Second pass (planned)

- Dedupe by content hash (~115k distinct skills).
- Retry the ~183,716 failed downloads: ~2,900 are easy wins, and ~2,100 repos fail 100% of the time.
- Fetch companion `scripts/` and `references/` files for the pointer skills.
- Licence pass over the 16,633 source repos before anything goes public.
