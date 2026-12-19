# Useful AI Tools

A short, opinionated list of AI-native tools worth tracking in December 2026.

## Engineering and agent infrastructure

### T3 Code ([github.com/pingdotgg/t3code](https://github.com/pingdotgg/t3code))

Multi-provider desktop and remote control plane for running Claude Code, OpenAI Codex, and Antigravity (Gemini) side by side. Provides native cross-provider child delegation, isolated git worktrees, shared browser preview, mobile simulator tooling, and Tailscale-linked remote machines. This is the daily driver behind `code-os` v3 and [`sim0wastaken/full-send`](https://github.com/sim0wastaken/full-send).

### RTK ([github.com/rtk-ai/rtk](https://github.com/rtk-ai/rtk))

A token-saving CLI proxy that condenses noisy shell output (`git`, `pnpm`, test runners, `gh`, `grep`) before it floods an agent's context window. Wire it via a Claude Code PreToolUse hook or invoke it explicitly in Codex. Always fall back to `rtk bypass` or plain `/usr/bin/git` and `command grep` when exact, untruncated output is required for safety checks or diffs.

### Claude Cloud Routines

Scheduled and event-driven cloud agent runs wired across repositories and tools. Useful for repeatable, bounded maintenance passes where you explicitly authorize the schedule and review the resulting PRs.

## Creative, video, and data connectors

### Palmier.io

AI-native video generation, editing, and export inside a single timeline. Built for teams shipping production video without bouncing between five disconnected tools.

### Higgsfield.ai

Multi-model image and video generation platform with MCP, CLI, and plugin hooks. Lowers the barrier for engineering and brand teams that need repeatable visual assets from scripts and workflows.

### Vibiz

Brand-identity extraction and bulk branded creative generation backed by a product knowledge base. Worth watching for product-marketing workflows.

### Supermetrics MCP

Single MCP bridge connecting marketing and analytics data sources directly into agent sessions. Apply narrow, read-only scopes when wiring it into any workspace.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
