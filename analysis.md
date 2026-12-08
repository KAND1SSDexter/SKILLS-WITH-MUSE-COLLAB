# What we can learn from all the skills — deep analysis

Date: 2026-12-08. Based on three parallel analyses of the 235,514 downloaded SKILL.md files (2.45 GB, median 7,378 bytes): content sampling (150 files read), full-manifest taxonomy (all 235,514 rows + MD5 hashes of all files), and a licensing/provenance audit (all 419,230 meta.json files + 2,000 sampled bodies).

## 1. What this library actually is

- **Not 235,514 distinct skills.** Only 114,837 distinct base names; 60.6% of skills share their name with at least one other. By content hash, 181,261 distinct contents — 70,873 files (30.1%) are byte-identical copies of another file. The honest size is ~115k distinct skills, ~77% unique content.
- **A Claude Code ecosystem catalogue, not a neutral library.** Claude is mentioned in 5,597 titles vs OpenAI/GPT in 1,164 (nearly 5:1). MCP appears in 4,387 titles. The stack is JS/TS-first (JavaScript 7,786, TypeScript 4,744, React 6,324, Next.js 3,068, Tailwind 1,396), Python second (6,898). Playwright is the testing tool of record; Supabase (621) outranks Firebase; clouds rank Azure > AWS > GCP.
- **Overwhelmingly developer tooling for AI coding agents.** Health, education, legal and science content is nearly absent.

## 2. Taxonomy (first-match keyword classification; categories overlap)

| Category | Skills | Share |
|---|---|---|
| Web development | 35,964 | 15.3% |
| AI agents & LLM apps | 35,883 | 15.2% |
| Design & UX | 22,213 | 9.4% (honest range 12,809–22,213; "design" is also a verb) |
| Dev tools & coding | 15,736 | 6.7% |
| Data & analytics | 14,966 | 6.4% |
| Testing & QA | 14,397 | 6.1% |
| Productivity & docs | 14,108 | 6.0% |
| DevOps & infrastructure | 13,856 | 5.9% |
| Writing & content | 10,476 | 4.4% |
| Security | 9,791 | 4.2% |
| Media & creative | 7,849 | 3.3% |
| Business & marketing | 5,138 | 2.2% |
| Mobile & apps | 3,328 | 1.4% |
| Science & research | 2,634 | 1.1% |
| Uncategorized | 26,652 | 11.3% |

## 3. Quality spectrum

- ~45–55% genuinely useful: concrete, runnable, well-scoped. The best are short-to-medium (300–3,000 words), opinionated, with exact trigger conditions ("Use when X, NOT when Y"), concrete commands and an output contract.
- ~20–25% thin/pointer/boilerplate: 1–3 sentence stubs deferring to a companion file (`scripts/`, `references/`, `workflow.md`) that was **not collected** — these skills are broken stubs as the library stands. Includes unfilled templates, test fixtures, "coming soon" stubs and retired skills.
- ~20–25% bloated doc dumps: vendor manuals pasted wholesale (largest file 1.96 MB, 101,193 words), which would blow up an agent's context if loaded.
- Word count is a bad proxy for quality — the longest files are often the worst.

## 4. Duplication and fork culture

- Most duplicated names: `skill-creator` ×1,230, `frontend-design` ×1,022, `ck` ×769, `code-review` ×533, `pdf` ×484, `vercel-react-best-practices` ×475.
- Most-copied single files: `frontend-design` (359 identical copies), `web-design-guidelines` (267). The canonical core is Anthropic's official-style skills, copied verbatim into hundreds of repos.
- Same-named skills are often forks/variants, not exact copies (60% name duplication vs 30% byte duplication).
- Named method families dominate: BMAD (`bmad-*`, 1,063 slugs), GSD, the "gstack" family (autoplan, plan-ceo-review, office-hours, spec, ship, review — 10,000–40,000 words each), spec-kit.
- Frontmatter fingerprints the author's agent framework: `hermes:`, `robo:`, `clawdbot:`, `openclaw:`, `moltbot:` — the same skill often exists once per framework, differing by one metadata word.

## 5. Hidden non-English content

- Only 172 titles (0.07%) are non-Latin script, but ~2.8% of bodies are CJK-heavy — an estimated ~6,600 skills are predominantly Chinese/Japanese/Korean under English titles. Chinese most common, then Portuguese, some Japanese.
- Examples: Chinese stock analysis, WeChat article publishing, Chinese rail tickets, Japanese POS, Japanese CAD editing.

## 6. Standout skills

- `merge-quiz-tommylower` — quiz the user on a delegated diff before merge; tight, original.
- `vulnerability-triage-brocards` — 7 falsifiable brocards for vuln reports; best-structured file read.
- `hunt-oauth-inventashif` — OAuth bug hunting from 19 public bounty reports, payouts $500–$20k+.
- `songsee-quiznat` — spectrograms, mel/chroma/MFCC from audio files via CLI. Directly relevant to DAW work.
- `debugger-chkp-roniz` — breakpoint-driven Python debugging; forbids guessing from reading code.
- `comfyui-heysuhas` — image/video/audio generation via ComfyUI REST + WebSocket.
- `bitbucket-cli` — complete Bitbucket CLI reference, 118 code blocks.
- `python-testing-betatrident`, `tdd-ddsyasas` — pytest/TDD, principled and comprehensive.
- `growth-loops-breethomas` — Elena Verna growth loops; rare opinionated business voice.
- `gtm-meddpicc-analysis` — scores live deals across all 8 MEDDPICC elements.
- `xray-pre-audit` — structured pre-audit reports for Solidity codebases.
- `p5js-eliottbusiness` — generative art with a `related_skills` graph.
- Corpus-within-the-corpus: the gstack family — a complete CEO/design/engineering plan-review pipeline.

## 7. The 183,716 failures (43.8% of the index)

- ok 235,514 (56.2%), download-failed 181,572, error 1,294, skill-page-404 840, rate-limited 2.
- Fail rate uniform across shards (43.0–44.8%) — a property of the catalogue, not the fetching.
- Dominant cause: 404 on the GitHub raw URL (97.1% of failures; 472,944 HTTP 404s). The linked repo/path no longer contains a SKILL.md.
- ~2,100 repos fail 100% (e.g. `TheBushidoCollective/han` 259 fails, 0 ok) — systematic layout/renaming causes; one fix per repo recovers hundreds.
- Easy second-pass wins: 1,570 files returned HTTP 200 but were rejected by the collector's content check, and 1,294 transient errors (timeouts) are retryable.
- Failures are fast (mean 2.5s vs 2.4s for successes), so a second pass is cheap in time.

## 8. Licensing and provenance

- **Licence coverage in metadata: 0%.** meta.json has no licence fields at all; the skills-metadata files have `license` null in 3,934/3,934 rows.
- In SKILL.md bodies (sample n=2,000): 15.1% declare a `license:` in frontmatter — MIT ~65%, Apache-2.0 ~12%, "see LICENSE.txt" ~11%, Proprietary ~4%, plus small numbers of GPL/AGPL, BSL-1.1, Elastic. Extrapolated: ~35,000 declare a licence, ~200,000 (~85%) declare none. Declarations are self-declared by whoever posted the skill — not verified against the source repo.
- Provenance is extremely diffuse: 16,633 distinct source repos, 14,592 owners. Top repo `plurigrid/asi` is 255 skills (0.11%); top 10 repos together 0.8%. Big-company sources include microsoft (440), openai (218), google (205), anthropics (192).
- **Verdict:** personal use and private storage are safe/low-risk. A public repo is **not safe as-is** — ~85% unlicensed means all-rights-reserved by default, including ~1,400 Proprietary and ~300–500 BSL/Elastic skills. Publishable today in principle: the ~11–12% with declared permissive licences (~27,000 skills), after verifying each against its source repo's real LICENSE file.
- Licence-check plan: one GitHub API lookup per repo (16,633 lookups), propagate repo licence to skills, resolve conflicts (repo licence wins), fetch LICENSE files for the "see LICENSE.txt" group (~3,900), quarantine unknown/proprietary/source-available/copyleft, publish only the verified-permissive subset first.

## 9. Recommended next steps

1. **Dedupe by content hash**, keeping the best copy of each base name — cuts the library to ~181k files, ~115k distinct skills.
2. **Second pass over failures**: relax the content check (recovers ~1,570 immediately), retry transient errors (~1,294), and fix the ~2,100 zero-success repos systematically (GitHub API tree search per repo).
3. **Fetch companion files** (`scripts/`, `references/`, `workflow.md`) for pointer skills, or mark them as stubs.
4. **Quality filter**: drop <150-word stubs, templates, fixtures and retired skills — removes ~20%.
5. **Language tags**: ~7% non-English under English titles.
6. **Licence pass** (16,633 repo lookups) before any public GitHub repo; publish only the verified-permissive subset first.
