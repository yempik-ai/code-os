# Second Brain (Obsidian Knowledge Vault)

An Obsidian markdown vault driven by Claude Code and Codex side by side. Product repositories own live code and operational docs; this vault owns cross-project decisions, lessons, and syntheses worth keeping after code changes.

## Key upgrades in v3

- **Dual-harness parity.** `CLAUDE.md` owns the vault operating schema and `AGENTS.md` points directly to it. Hook scripts live in byte-identical `.claude/hooks/` and `.codex/hooks/` directories, and vault skills mirror across `.claude/skills/` and `.agents/skills/`.
- **Git-level raw immutability.** In addition to PreToolUse write guards (which parse both Claude tool payloads and Codex `apply_patch` headers), a `.githooks/pre-commit` hook refuses any commit that modifies, deletes, or renames existing files under `raw/` (unchanged moves into `raw/_archive/` excepted), backed by an automated fixture test.
- **Bounded startup context.** `agent-memory/OPEN-THREADS.md` is capped at 120 lines and 8 KB. Startup reads only the schema, `wiki/hot.md`, `OPEN-THREADS.md`, and `PREFERENCES.md`. Whole catalogs (`wiki/index.md`, domain `_moc.md`) and archives load on demand only.
- **Strict secret hygiene.** `inbox/`, Obsidian plugin `data.json`, and local MCP tokens stay out of git. Credentials live in a password manager; Obsidian Git auto-commit stays off.

For a minimal blank vault starter with working write-guard tests and nine concise skills, see [`sim0wastaken/full-send/guides/03-vault.md`](https://github.com/sim0wastaken/full-send/blob/main/guides/03-vault.md).

## Read order

1. [`DAY-0-CHECKLIST.md`](DAY-0-CHECKLIST.md): human prerequisites (accounts, Obsidian, plugins, private git repo, sync).
2. [`BOOTSTRAP.md`](BOOTSTRAP.md): the self-contained prompt you paste into your agent to scaffold the vault.
3. [`second-brain-tutorial.md`](second-brain-tutorial.md): daily field manual covering the vault slash commands (`/today`, `/ingest`, `/query`, `/crystallize`, `/weekly-review`, `/tech-digest`, `/new-domain`, `/lint`) and weekly rhythm.

## Files in this folder

- **`DAY-0-CHECKLIST.md`**: operator prerequisites (~45 to 60 minutes) before handing off to the agent.
- **`BOOTSTRAP.md`**: paste-in setup prompt inside `===== BEGIN PROMPT =====` fences that builds the survival kit first, then executes `second-brain-spec.md` §10.
- **`second-brain-tutorial.md`**: daily and weekly operating guide for all vault slash commands and enforcement hooks.
- **`export-for-second-brain-prompt.md`**: platform-agnostic prompt for exporting conversations from Claude.ai, ChatGPT, Gemini, or NotebookLM into clean `/ingest`-ready markdown.
- **`second-brain-spec.md`**: authoritative vault specification (layers, non-negotiables, frontmatter contract, templates, reconstruction test, hooks, sync, deferred tools).
- **`KNOWLEDGE_MGMT_SETUP_SPEC.md`**: supporting generic agent-memory specification referenced during bootstrap.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
