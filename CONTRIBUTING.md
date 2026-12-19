# Contributing to `code-os`

`code-os` is structure, synced policy patterns, verified hooks, and grounded references. Contributions that keep it simple, generic, and drop-in adoptable are welcome.

`code-os` pairs with [`cowork-os`](https://github.com/yempik-ai/cowork-os) under **yempik.** This guide covers `code-os` (engineers running AI coding agents on production codebases). Read [`README.md`](README.md) first for the seven-module layout and the Retirement Ledger.

## What good contributions look like

- **Deterministic guardrails over more prose.** Hooks, pre-commit checks, schema validation, and tests that eliminate a real agent failure mode beat another paragraph of markdown rules.
- **Reusable policy, fleet, harness, or vault improvements.** Patterns for `modules/global-policy/`, `modules/multi-model-orchestration/`, `modules/agentic-harness/`, or `modules/second-brain/` that generalize cleanly across repositories and machines.
- **Grounded references.** Updates to `modules/tech-references/` tied to primary sources (release notes, changelogs, `npm view` outputs, or fetched URLs). Folklore without a citation does not merge.
- **Pruned, opinionated entries.** Additions or retirements in `modules/skills-guide/useful-skills.md`, `modules/ai-tools/useful-ai-tools.md`, or `modules/personas/people-to-follow.md` backed by concrete production experience.
- **Sharper wording.** Concrete, direct English. Zero em-dashes, zero stacked "not X, it's Y" negations, zero marketing superlatives.

## Non-negotiable rules

### 1. Never commit private, client, or employer-derived material

- No real client or employer names, private codebase audits, internal repo paths, commit SHAs, or auth domains.
- No salary, rates, financials, API keys, tokens, credentials, or personal PII.
- Work produced inside an employment or client engagement may belong to that employer or client. Publish only generalized methods, and keep private working drafts in `_private/` (gitignored along with `*-grounded.md` and `.remember/`).

### 2. Keep modules self-contained

Each of the seven modules under `modules/` stands on its own. Do not create hidden cross-module setup dependencies.

### 3. Preserve grounding discipline (`tech-references`)

Cite primary sources inline (release notes, changelogs, version tags, or URLs). Label peer-reviewed results, preprints, and vendor marketing explicitly.

### 4. Respect the Retirement Ledger and pruning discipline

Do not re-introduce retired heavy defaults (built-in auto-memory, GitNexus, Context7, `claude-mem`, `superpowers`, speculative Day-1 MCPs) without concrete production evidence showing they beat the lean baseline.

### 5. Format and hygiene

- Markdown and JSON/YAML metadata only (no `.DS_Store`, no stray binaries; `docs/` holds the README and social PNGs alongside their HTML/SVG sources).
- English-first across the repository (`README.it.md` mirrors `README.md` in Italian; the brand colophon *"In produzione, non in slide."* stays verbatim).
- Scope one logical change per PR with explicit verification notes.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
