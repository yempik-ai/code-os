---
description: >-
  Scaffold a synced multi-harness global policy repo (GLOBAL.md + thin adapters
  + sync.sh), disable built-in auto-memory, and wire shared engineering workflow
  skills.
---

# /code-os:policy

Set up one version-controlled global policy rendered identically to Claude Code, OpenAI Codex, and Gemini/Antigravity, turn off competing built-in auto-memory stores, and link composable engineering workflows across harnesses.

**Canonical guide:** [modules/global-policy/sync-policy-architecture.md](https://github.com/yempik-ai/code-os/blob/main/modules/global-policy/sync-policy-architecture.md) (if running inside a local checkout of `yempik-ai/code-os`, read `modules/global-policy/sync-policy-architecture.md` directly).

## Steps

1. **Inspect existing global configs.** Check `~/.claude/CLAUDE.md`, `~/.claude/settings.json`, `~/.codex/AGENTS.md`, `~/.codex/config.toml`, `~/.gemini/GEMINI.md`, `~/.claude/skills/`, and `~/.agents/skills/`. Flag existing symlinks or conflicts before writing anything.
2. **Confirm target repo location.** Ask the operator where to initialize their private `agent-policy` repository (default: `~/dev/agent-policy` or `~/Documents/GitHub/agent-policy`, avoiding iCloud-synced paths when possible).
3. **Create the policy source files.** Write:
   - `GLOBAL.md`: tailored to the operator's stack, verification bar, model lineup, scope exclusions, and delivery rules.
   - `adapter-claude.md`, `adapter-codex.md`, `adapter-gemini.md`: minimal harness-specific preambles only.
   - `sync.sh`: idempotent renderer supporting `--pull` and `--check` with symlink preflight, temp-file exit trap, automatic timestamped backups before overwrite, and safe `nullglob` skill linking.
4. **Disable built-in auto-memory (with approval).** Show the exact diff to set `autoMemoryEnabled: false` and `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` in `~/.claude/settings.json`, and `[features] memories = false` plus `[memories] use_memories = false, generate_memories = false` in `~/.codex/config.toml`. Apply only after operator confirmation.
5. **Scaffold shared workflow skills.** Offer to scaffold local adaptations of Theo Browne's `tstack` (MIT) workflows (`file-pr`, `full-stop`, `full-send`, `council`, `sol-loop`, `leaving-pr-comments`, `catch-up`, `modernize`, `takeover`) under `skills/` with proper MIT attribution.
6. **Verify zero drift.** Run `bash sync.sh` and `bash sync.sh --check`, then verify in a fresh session of each installed harness that it can quote one real invariant from `GLOBAL.md` and name the file that owns it.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
