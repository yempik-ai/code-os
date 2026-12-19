# Agentic Harness

A drop-in safety, documentation, and memory harness for running AI coding agents across multi-session, multi-day work on real codebases. Stack-agnostic: Node, Python, Go, Rust, Java, and polyglot repositories all work.

## What fails without a harness

- **Context compaction wipes working state.** Once context fills up and compacts, the next turn guesses at prior decisions.
- **Multi-day work drifts.** A multi-session refactor contradicts earlier invariants when no durable record exists in the repo.
- **Destructive commands slip through.** `rm -rf`, `git push --force`, and `git reset --hard` execute if nobody guards shell calls.
- **Unverified work ships as done.** Agents declare victory without running tests, builds, or visual checks.

## How v3 changes the harness

Two major lessons from late 2026 shaped this revision:

1. **Follow the Trust Pyramid.** Enforce invariants with architecture, strict types, linters, hooks, and CI first. Keep `AGENTS.md` (with `CLAUDE.md` symlinked to it) minimal and hand-owned. Organize durable repo knowledge using the domain-driven `docs/` layout inspired by [T3 Code](https://github.com/pingdotgg/t3code): `docs/README.md`, `docs/internals/00-glossary.md`, `docs/operations/`, and `docs/archive/`.
2. **Disable built-in agent auto-memory and retire heavy plugins.** Hidden per-machine agent memory goes stale across harnesses. Turn it off (`autoMemoryEnabled: false` in Claude Code, `memories = false` in Codex) and keep truth in versioned repo files. GitNexus and speculative MCPs are retired from the Day-1 and default stack; see [`modules/global-policy/`](../global-policy/index.md) and [`modules/skills-guide/`](../skills-guide/useful-skills.md).

Ceremony remains tiered: direct edits for trivial work, inline frontier models for normal features, and the `docs/superpowers/` spec-to-plan-to-execute loop only for multi-day changes that exceed one session.

## Read order

1. [`DAY-0-CHECKLIST.md`](DAY-0-CHECKLIST.md): 10 minutes of human prerequisites before launching the install.
2. [`BOOTSTRAP.md`](BOOTSTRAP.md): the self-contained setup prompt you paste into your agent at the repo root.
3. [`agentic-harness-tutorial.md`](agentic-harness-tutorial.md): daily operation field manual from Day 2 onward.

[`KNOWLEDGE_MGMT_SETUP_SPEC.md`](KNOWLEDGE_MGMT_SETUP_SPEC.md) is the authoritative spec the agent reads during setup. Reference it whenever the tutorial and your repo disagree.

## What gets installed

- **`AGENTS.md` + `CLAUDE.md -> AGENTS.md`**: concise, hand-owned repo instructions shared across Claude Code, Codex, and Gemini with zero drift.
- **`docs/` domain structure**: `docs/README.md`, `docs/internals/00-glossary.md`, `docs/operations/`, `docs/archive/`, plus `docs/agent-memory/` (`PROGRESS.md`, `DECISIONS.md`, `BLOCKERS.md`, `STACK.md`, `VERSIONS.md`) for heavy multi-session tracking.
- **`docs/superpowers/`**: `specs/`, `plans/`, `executed/` scaffold reserved for multi-day heavy-tier work.
- **`.claude/hooks/` + `.claude/settings.json`**: five shell hooks (`block_dangerous_bash.sh`, `log_commit_to_progress.sh`, `remind_tests_on_stop.sh`, `session_start_rehydrate.sh`, `precompact_save.sh`) plus `.env` read denials.

## Quick drop-in

1. Copy this folder into your target repo (for example `docs/agentic-harness/`).
2. `cd` into the target repo and start `claude --permission-mode manual` so every edit and hook script requires your explicit approval ([permission modes](https://code.claude.com/docs/en/permission-modes)).
3. Paste the prompt inside `BOOTSTRAP.md`, replacing `<PATH-TO-SPEC>` with the path to `KNOWLEDGE_MGMT_SETUP_SPEC.md`.
4. Read every hook script aloud before approving it, verify the synthetic commit test, and move to `agentic-harness-tutorial.md` on Day 2.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
