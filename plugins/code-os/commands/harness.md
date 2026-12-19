---
description: >-
  Install the code-os v3 agentic harness into the current git repository with
  AGENTS.md and CLAUDE.md parity, domain docs, survival kit, and five verified
  enforcement hooks.
---

# /code-os:harness

Install the drop-in safety, documentation, and memory harness into the current repository.

**Canonical spec:** [modules/agentic-harness/KNOWLEDGE_MGMT_SETUP_SPEC.md](https://github.com/yempik-ai/code-os/blob/main/modules/agentic-harness/KNOWLEDGE_MGMT_SETUP_SPEC.md) (if running inside a local checkout of `yempik-ai/code-os`, read `modules/agentic-harness/KNOWLEDGE_MGMT_SETUP_SPEC.md` directly).

## Non-negotiables

1. **Read before writing.** Inspect `git log`, manifests, existing docs, and `.claude/` config and summarize the repo back in <=15 lines before creating files.
2. **Follow the Trust Pyramid.** Push invariants into strict types, linters, hooks, and CI first. Author `AGENTS.md` once and symlink `CLAUDE.md -> AGENTS.md` (or use an import-only `CLAUDE.md` containing `@AGENTS.md`).
3. **Read every hook script aloud and wait for approval** before committing `.claude/settings.json`. Never emit `"allow"` from the PreToolUse safety gate; stay silent on safe commands so normal permission flow decides.
4. **Verify every step with live output.** Run `/hooks`, `/context all`, pipe sample JSON into `block_dangerous_bash.sh` and `remind_tests_on_stop.sh`, and verify a synthetic commit appends to `PROGRESS.md`.
5. **Keep retired and speculative tools out.** Do not install GitNexus, Context7, `claude-mem`, `superpowers`, or unasked MCPs. Remind the operator to disable built-in auto-memory (`autoMemoryEnabled: false`).

## Sequence

1. Confirm prerequisites (`git rev-parse --is-inside-work-tree`, at least one commit, `bash`, `jq`).
2. Read the spec, summarize the install plan in <=10 lines, wait for `proceed`.
3. Inspect the repo and propose which optional domain files apply.
4. Seed `docs/agent-memory/` (`PROGRESS.md`, `DECISIONS.md`, `BLOCKERS.md`, `STACK.md`, `VERSIONS.md`) and commit.
5. Seed domain docs (`docs/README.md`, `docs/internals/00-glossary.md`, `docs/operations/`, `docs/archive/`) and `docs/superpowers/` scaffold for heavy-tier work, then commit.
6. Write the five `.claude/hooks/*.sh` scripts and `.claude/settings.json` using `${CLAUDE_PROJECT_DIR}/`, read each hook aloud for approval, commit, and verify with synthetic tests.
7. Interview the operator for non-inferable invariants, write concise `AGENTS.md` + `CLAUDE.md` parity, commit, and report the verification summary.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
