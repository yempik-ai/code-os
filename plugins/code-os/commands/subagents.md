---
description: >-
  Configure multi-provider orchestration with T3 Code control plane, December
  2026 model lineup, fleet release rules, and bare-terminal CLI subagent
  fallback (codex exec and claude -p).
---

# /code-os:subagents

Configure multi-model orchestration for your environment.

**Canonical guide:** [modules/multi-model-orchestration/orchestrating-cli-subagents.md](https://github.com/yempik-ai/code-os/blob/main/modules/multi-model-orchestration/orchestrating-cli-subagents.md) (if running inside a local checkout of `yempik-ai/code-os`, read `modules/multi-model-orchestration/orchestrating-cli-subagents.md` directly).

## Steps

1. **Detect the environment.** Check whether the operator runs [T3 Code](https://github.com/pingdotgg/t3code) (recommended control plane) or bare terminals (`which claude`, `which codex`, `codex --version`).
2. **Inspect existing policy.** Read `~/.agent-policy/GLOBAL.md` (if present) or the repo's `AGENTS.md` / `CLAUDE.md` so you extend existing rules rather than creating a second copy.
3. **Configure model routing and effort caps.** Ask which subscriptions the operator pays for and write a dated model table capped at `high` effort for routine work (December 2026 baseline: GPT-6.3 Astra default builder and default copywriter, Gemini 4 Neon orchestration/performance specialist and fallback copywriter, Opus 5.5 + Fable 5.2 for architecture/trimming/second opinions, GPT-6.2 Sol tightly scoped). Add the benchmark-and-delete diff-trimming handoff and bounded cross-family review rules.
4. **Add fleet and release rules.** Include: prove one real journey before fanning out, one release owner per shared target, steer on coordinator / queue on worker, and record temporary resource IDs (worktrees, dev server PIDs, ports) for cleanup.
5. **Add bare-terminal CLI fallback only if needed.** If running outside T3 Code, add the `codex exec` (verified `codex-cli 0.174.0+`) and `claude -p` scratch-path conventions (`<slug>.prompt.md`, `<slug>.final.md`, `<slug>.log`) and verify one read-only test call. Never install the retired thin Opus-wrapper pattern.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
