# Day-0 Checklist: Agentic Harness Setup

Complete these operator steps before pasting `BOOTSTRAP.md` into your coding agent. Expect about 10 minutes of prep, followed by supervised setup inside the target repository.

## Requirements

- A bash-compatible shell (macOS, Linux, WSL, or native Windows with [Git for Windows](https://git-scm.com/downloads/win) so `.sh` hooks run in Git Bash).
- [`jq`](https://jqlang.org/download/) on `PATH` for JSON hook parsing.
- An authenticated coding agent CLI (Claude Code native installer, Codex CLI, or [T3 Code](https://github.com/pingdotgg/t3code)).
- A target git repository with at least one commit.

## Part 1: Toolchain and clean defaults (~5 min)

- [ ] Install Claude Code using the native auto-updating installer ([setup docs](https://code.claude.com/docs/en/setup)):
  ```bash
  # macOS, Linux, WSL
  curl -fsSL https://claude.ai/install.sh | bash
  # Windows PowerShell
  irm https://claude.ai/install.ps1 | iex
  ```
- [ ] Verify the install with `claude --version` and `claude doctor`.
- [ ] Sign in once by running `claude` and exiting (`/exit`) so authentication is cached before setup begins.
- [ ] Disable built-in auto-memory in `~/.claude/settings.json` (`"autoMemoryEnabled": false` and `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`) so repo files remain the sole source of truth ([`modules/global-policy/`](../global-policy/sync-policy-architecture.md#2-turn-built-in-auto-memory-off)).

## Part 2: Target repository state (~2 min)

- [ ] Ensure the target repo has at least one commit:
  ```bash
  cd <target-repo>
  git init && git add . && git commit -m "initial"
  ```
- [ ] Confirm this is a multi-session repository. Skip the harness on disposable one-off scripts.

## Part 3: Place this folder in the repository (~1 min)

- [ ] Copy `modules/agentic-harness/` into the target repo (for example `docs/agentic-harness/`):
  ```bash
  cp -r /path/to/code-os/modules/agentic-harness/ <target-repo>/docs/agentic-harness/
  ```
- [ ] Confirm `KNOWLEDGE_MGMT_SETUP_SPEC.md` is readable at that path and note the exact relative path for `<PATH-TO-SPEC>`.

## Part 4: Hand off to the agent

- [ ] Start an interactive session in manual approval mode so you review every generated file and hook script:
  ```bash
  cd <target-repo>
  claude --permission-mode manual
  ```
- [ ] Copy the prompt block between `===== BEGIN PROMPT =====` and `===== END PROMPT =====` from [`BOOTSTRAP.md`](BOOTSTRAP.md), replace `<PATH-TO-SPEC>` with your path from Part 3, and send it.
- [ ] Read every generated shell hook in `.claude/hooks/` before approving the commit that wires `.claude/settings.json`.
- [ ] Verify the installation with `/hooks`, `/context all`, and a synthetic commit that appends to `PROGRESS.md`.

## When to interrupt setup

- The agent writes `AGENTS.md` or `CLAUDE.md` before reading the repository and interviewing you.
- The agent copies sample shell scripts verbatim without adapting to your shell, test runner, or branch names.
- The agent proposes installing retired or speculative tools (GitNexus, custom memory layers, unasked MCP servers). Point it at §12 of the spec.
- A single step stalls past 30 minutes without progress. Enforce the §8.5 stall rule: stub, log to `BLOCKERS.md`, and move on.

## Recovery recipes

- **Session dies mid-setup:** restart `claude --permission-mode manual` and tell it to follow §8.1 (read `PROGRESS.md`, `BLOCKERS.md`, `DECISIONS.md`, and any active plan) before resuming the last incomplete step.
- **A hook blocks a legitimate command:** narrow the deny rule rather than disabling the hook, commit the change, and retry.
- **Hooks do not fire:** run `/hooks` and `claude doctor`, confirm `.claude/settings.json` is valid JSON, verify `chmod +x` on every script, and verify commands invoke `"${CLAUDE_PROJECT_DIR}/.claude/hooks/..."` so directory changes never break paths.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
