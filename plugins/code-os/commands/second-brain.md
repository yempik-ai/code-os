---
description: >-
  Set up the dual-harness Obsidian second-brain vault with Claude Code and
  Codex parity, git pre-commit raw immutability guard, bounded startup context,
  and strict secret hygiene.
---

# /code-os:second-brain

Drive the setup of a durable Obsidian knowledge vault shared across Claude Code and Codex.

**Canonical spec:** [modules/second-brain/second-brain-spec.md](https://github.com/yempik-ai/code-os/blob/main/modules/second-brain/second-brain-spec.md) and [DAY-0-CHECKLIST.md](https://github.com/yempik-ai/code-os/blob/main/modules/second-brain/DAY-0-CHECKLIST.md) (if running inside a local checkout of `yempik-ai/code-os`, read those files directly).

## Discipline

- **Verify human prerequisites first** (private git repo, Obsidian, local REST plugin if used, sync choice) before running automated setup steps.
- **Enforce dual-harness parity.** `CLAUDE.md` owns the vault schema and `AGENTS.md` points directly to it. Keep `.claude/hooks/` and `.codex/hooks/` byte-identical (with `apply_patch` parsing in the write guard), mirror skills across `.claude/skills/` and `.agents/skills/`, and install executable `.githooks/pre-commit` (linked or configured via `core.hooksPath`) to enforce `raw/` immutability at commit time, backed by an automated fixture test covering edits, deletes, renames, and allowed `raw/_archive/` moves.
- **Keep startup context bounded.** Cap `agent-memory/OPEN-THREADS.md` at 120 lines and 8 KB; load catalogs (`wiki/index.md`, domain `_moc.md`) and archives on demand only.
- **Keep secrets out of git and chat.** Gitignore `inbox/` and plugin `data.json`, disable Obsidian Git auto-commit, keep credentials in a password manager, and give the operator the `claude mcp add` command to run privately in a separate terminal.
- **Keep retired and speculative tools out on Day 1.** Skip GitNexus, `superpowers`, `graphify`, RAG-Anything, and third-party memory layers.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
