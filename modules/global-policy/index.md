# Global Policy and Shared Workflows

Running Claude Code, Codex, and Gemini side by side breaks fast when each harness carries its own drifting instruction file, its own hidden auto-memory, and its own habits for reviews and PRs.

This module replaces three separate setups with one version-controlled policy repo rendered identically across every harness and machine, built-in agent auto-memory turned off everywhere, and nine composable engineering workflows shared across `~/.claude/skills/` and `~/.agents/skills/`.

## What is in here

| File | What it covers |
|---|---|
| [`sync-policy-architecture.md`](sync-policy-architecture.md) | The Trust Pyramid rule, turning off built-in auto-memory, the `GLOBAL.md` + adapter + `sync.sh` single-source-of-truth renderer, domain-driven repo `docs/` layout, and the nine shared delivery, review, and continuation workflows. |

## Core architecture in five points

1. **Push rules down the Trust Pyramid.** Our adaptation of Lauren Tan (`@poteto`)'s hierarchy ([talk](https://www.youtube.com/watch?v=O_zcc6Xl12g) · [`pstack`](https://github.com/cursor/plugins/tree/main/pstack)): enforce invariants with codebase structure, strict types, linters, hooks, and tests first. Prose in `AGENTS.md` is the last resort. Delete a prose rule once a mechanical check enforces it.
2. **Turn built-in auto-memory off.** Claude Code and Codex both ship hidden per-machine memory stores that rot silently and contradict each other. Disable both. Repository code and versioned `docs/` own codebase truth; your Obsidian vault owns cross-project decisions.
3. **One `GLOBAL.md`, three thin adapters, zero drift.** Edit one provider-neutral policy file and run `sync.sh` to render `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, and `~/.gemini/GEMINI.md` (plus `~/.gemini/config/GEMINI.md`), with `--check` to catch drift across machines.
4. **Domain-driven `docs/` inside every repo.** Keep a single `AGENTS.md` at repo root with `CLAUDE.md` symlinked to it, backed by `docs/README.md`, `docs/internals/00-glossary.md`, `docs/operations/`, and `docs/archive/` (inspired by [T3 Code](https://github.com/pingdotgg/t3code)).
5. **Nine local adaptations of `tstack`.** Derived from Theo Browne's [tstack](https://github.com/t3dotgg/tstack) (MIT, 10 upstream skills) and adapted locally (dropping `babysit-pr`, adding bounded review loops and SHA-pinned merges). This guide shows how to scaffold and link them across `~/.claude/skills/` and `~/.agents/skills/`: `file-pr`, `full-stop`, `full-send`, `council`, `sol-loop`, `leaving-pr-comments`, `catch-up`, `modernize`, and `takeover`.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
