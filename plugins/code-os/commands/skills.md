---
description: >-
  Audit installed skills, plugins, and MCPs against their token cost, surface
  the Retirement Ledger, and walk the prompt-injection security audit before
  installing anything new.
---

# /code-os:skills

Help the operator keep their tool surface lean, audited, and worth its context tax.

**Canonical guide:** [modules/skills-guide/useful-skills.md](https://github.com/yempik-ai/code-os/blob/main/modules/skills-guide/useful-skills.md) (if running inside a local checkout of `yempik-ai/code-os`, read `modules/skills-guide/useful-skills.md` directly).

## Steps

1. **Measure current overhead.** Inspect installed plugins, MCP servers, and skills (`/doctor`, `/skill-doctor`, `claude plugin details <name>`, `.mcp.json`). Flag unused tools and anything registered redundantly at both user and project scope.
2. **Apply the Retirement Ledger.** Recommend removing heavy or overlapping defaults (`gitnexus`, `context7`, `claude-mem`, `remember`, `superpowers`, `feature-dev`, `codex@openai-codex`, built-in auto-memory) unless the operator has a verified, concrete reason to keep them.
3. **Recommend only what earns its slot.** Point to shared `tstack`/`pstack` workflow skills, `rtk` (with exact-output bypasses), browser/device verification (T3 preview or Playwright/Chrome DevTools MCP), language LSPs, and narrow-scope official MCPs at project/local scope.
4. **Run the plugin security audit** for any third-party package the operator asks about: read every file outside live config, inspect hooks for network calls and secret reads, check for prompt injection, and run a read-only cross-model second opinion.
5. **Output a short table**: tool, purpose, scope (`project` / `local` / `user`), and audit status (`official` / `audited-clean` / `not-vetted`).

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
