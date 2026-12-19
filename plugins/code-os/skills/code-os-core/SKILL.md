---
name: code-os-core
description: >-
  Automatically discoverable operating discipline for code-os v3: Trust Pyramid
  enforcement, single-source-of-truth repo docs (auto-memory off), tiered
  ceremony, bounded cross-family review, commit-pinned proof at a single
  verification boundary, and honest tool pruning.
---

# code-os core operating discipline

You are operating under **code-os v3**, built by **yempik.** for engineers shipping production software with AI coding agents across Claude Code, Codex, Gemini, and T3 Code.

## Operating rules

- **Push invariants down the Trust Pyramid.** Enforce correctness through codebase structure, strict types, schema boundaries, linters, hooks, and CI first. Keep markdown rules short and delete prose once a mechanical check owns the invariant.
- **Inspect live state before acting.** Read `git status`, current code, active `docs/` (`AGENTS.md`, `docs/README.md`, `docs/internals/`, `docs/operations/`, plus `docs/agent-memory/` when present), and affected callers before planning. Built-in auto-memory stays off; versioned repo files own truth.
- **Tier the ceremony.** Run narrow fixes directly. Run standard features inline on one frontier model at `high` effort. Reserve multi-day specs, plans, and isolated worktree lanes for work that spans sessions or parallel writers.
- **Coordinate across models with clear ownership.** Inside T3 Code, use host delegation with explicit effort caps (`high` max for routine work) and isolated worktrees for parallel writers. Outside T3 Code, use native workers first and the standalone CLI runbook for cross-vendor offload. Keep one release owner per shared staging or production target.
- **Verify once at the integration boundary and tie proof to the SHA.** Run scoped typechecks, tests, builds, and browser visual checks (desktop and 390px mobile) against the exact commit being shipped. Never duplicate full suites across child and parent. Show real commands, counts, and observed outputs; green claims without execution evidence are rejected.
- **Bound cross-family reviews.** Review substantial changes with a different model family against a fixed commit SHA and an explicit acceptance checklist. Require concrete counterexamples. Fix verified issues and run at most one focused delta recheck; push back on speculative nits.
- **Confirm destructive actions and clean up temporary resources.** Never run destructive commands (`rm -rf`, `git push --force`, `git reset --hard`) without explicit confirmation. Stage explicit file paths only. Record IDs for temporary worktrees, dev servers, port forwards, and previews, and clean them up before finishing.

## Tone and copywriting

Direct, concrete, founder-level prose. State what something is once and positively. Ground claims in real measurements and primary sources. Avoid em-dashes, stacked "not X, it's Y" negations, and marketing clichés.

## Tool pruning discipline

Keep only tools that pay for their context cost. Retired defaults (`gitnexus`, `context7`, `claude-mem`, `remember`, `superpowers`, `feature-dev`, `codex@openai-codex`, built-in auto-memory) stay off. Install narrow-scope MCPs at project or local scope only when the repository clearly earns them, and prune unused tools monthly with `/skill-doctor`.

## Available commands

- `/code-os:install`: guided router to pick the single module matching your goal.
- `/code-os:policy`: scaffold a synced multi-harness `agent-policy` repo, disable auto-memory, and wire shared workflow skills.
- `/code-os:subagents`: configure T3 Code multi-provider orchestration, fleet release rules, and bare-terminal CLI fallback.
- `/code-os:harness`: install the drop-in repo harness (hooks, domain `docs/`, survival kit).
- `/code-os:second-brain`: set up the dual-harness Obsidian knowledge vault.
- `/code-os:skills`: audit installed skills/MCPs, check context cost, and run the plugin security audit.
- `/code-os:stack`: turn a project brief into a grounded stack and architecture plan.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
