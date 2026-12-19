# Multi-Model Orchestration and Fleet Operations

> **Snapshot:** December 2026. Updated from v2's shell-out CLI pattern to the [T3 Code](https://github.com/pingdotgg/t3code) multi-provider control plane, multi-machine fleet lessons from [`sim0wastaken/full-send`](https://github.com/sim0wastaken/full-send), and `codex-cli 0.174.0` as the bare-terminal fallback.

## What is in here

| File | What it covers |
|---|---|
| [`orchestrating-cli-subagents.md`](orchestrating-cli-subagents.md) | The complete December 2026 orchestration doctrine: T3 Code as control plane, December 2026 model lineup and routing, the "prove it fast, trim it small" handoff, multi-machine fleet and release physics, bounded review loops, why the thin Opus-wrapper pattern is retired, and the standalone bare-terminal CLI runbook (`codex exec` + `claude -p`). |

## Core principles in six lines

1. **Use a real control plane when you can.** [T3 Code](https://github.com/pingdotgg/t3code) runs Claude Code, Codex, and Antigravity (Gemini) side by side with native cross-provider delegation, git worktrees, shared browser preview, and Tailscale-linked remote machines. Keep shell-out CLI subagents only for bare terminals without T3 Code.
2. **Route by real work, verify against usage.** In December 2026, GPT-6.3 Astra and Gemini 4 Neon handle most daily execution (Neon leads profiling, speed, and copywriting), while Opus 5.5 and Fable 5.2 handle implementation, architecture arguments, diff trimming, and second opinions. Cap routine effort at `high`, and never burn frontier high-effort models on web research.
3. **Prove one real journey before fanning out.** Validate real auth, quota, publish path, and measurement harness on one end-to-end slice before spawning parallel lanes.
4. **One release owner per shared target.** Parallel lanes deliver reviewed branches or PRs. One coordinator owns staging merges, the final verification gate, publishing, and production read-back.
5. **Bound every review loop.** Cross-family review is the cheapest quality lever when constrained: fixed commit SHA, concrete counterexamples, at most one delta recheck. If every round surfaces a new failure sequence, stop patching and write the explicit state machine.
6. **Own the harness and acceptance bar; swap the model.** Models turn over every quarter. Your verification discipline, worktree hygiene, and explicit contracts compound.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
