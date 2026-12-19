# Getting Started

`code-os` v3 ships seven self-contained modules. Pick the single module that solves the bottleneck in front of you and skip the rest until you need them.

---

## Fastest entry: the Claude Code plugin

In Claude Code:

```bash
/plugin marketplace add yempik-ai/code-os
/plugin install code-os@code-os
```

Run `/code-os:install` for a four-question guided router, or jump straight to a specific command:

| Command | Module it drives |
|:--|:--|
| `/code-os:install` | Guided router across all seven modules. |
| `/code-os:policy` | Synced `agent-policy` SSoT repo (`GLOBAL.md` + 3 adapters + `sync.sh`), auto-memory off, and nine shared workflow skills. |
| `/code-os:subagents` | T3 Code multi-provider routing, fleet release rules, and bare-terminal CLI subagent fallback (`codex exec` / `claude -p`). |
| `/code-os:harness` | Drop-in repository harness: `AGENTS.md` + `CLAUDE.md` parity, domain `docs/`, five verified hooks, and optional survival kit. |
| `/code-os:second-brain` | Dual-harness Obsidian knowledge vault with `.githooks/pre-commit` immutability guards. |
| `/code-os:skills` | Token-cost check, Retirement Ledger audit, and plugin security audit. |
| `/code-os:stack` | Brief-driven architecture and stack plan grounded in `modules/tech-references/`. |

---

## Manual paths (by goal)

### 1. One global policy across Claude Code, Codex, and Gemini (~15 min)

**Start here** if you use more than one AI coding harness or more than one machine.

1. Read [`modules/global-policy/sync-policy-architecture.md`](./modules/global-policy/sync-policy-architecture.md).
2. Create a private `agent-policy` repo with `GLOBAL.md`, thin harness adapters, and `sync.sh`.
3. Disable built-in auto-memory in `~/.claude/settings.json` and `~/.codex/config.toml`.
4. Link shared `tstack`-inspired workflow skills (`file-pr`, `full-stop`, `full-send`, `council`, `sol-loop`, `leaving-pr-comments`, `catch-up`, `modernize`, `takeover`) and verify zero drift with `bash sync.sh --check`.

### 2. Multi-provider orchestration and fleet rules (~15 min)

1. Read [`modules/multi-model-orchestration/orchestrating-cli-subagents.md`](./modules/multi-model-orchestration/orchestrating-cli-subagents.md).
2. Install [T3 Code](https://github.com/pingdotgg/t3code) if you want native cross-provider delegation, worktrees, shared preview, and Tailscale-linked remote machines (see [`sim0wastaken/full-send`](https://github.com/sim0wastaken/full-send) for runnable fleet configs).
3. Copy the dated model table, effort caps (`high` max for routine work), one-release-owner rule, and bounded review rules into your `GLOBAL.md`.
4. Use §7 of that guide only when operating in bare terminals outside T3 Code.

### 3. Deterministic repo harness (~10 min prep + supervised setup)

1. Read [`modules/agentic-harness/index.md`](./modules/agentic-harness/index.md) and complete [`modules/agentic-harness/DAY-0-CHECKLIST.md`](./modules/agentic-harness/DAY-0-CHECKLIST.md).
2. Copy `modules/agentic-harness/` into your target repo and launch `claude --permission-mode manual`.
3. Paste the prompt inside [`modules/agentic-harness/BOOTSTRAP.md`](./modules/agentic-harness/BOOTSTRAP.md), read every hook aloud before approving `.claude/settings.json`, and verify with `/hooks`, `/context all`, and a synthetic commit.
4. Operate day to day using [`modules/agentic-harness/agentic-harness-tutorial.md`](./modules/agentic-harness/agentic-harness-tutorial.md).

### 4. Dual-harness Obsidian second brain (~45 min prep + supervised setup)

1. Read [`modules/second-brain/index.md`](./modules/second-brain/index.md) and complete [`modules/second-brain/DAY-0-CHECKLIST.md`](./modules/second-brain/DAY-0-CHECKLIST.md).
2. Paste [`modules/second-brain/BOOTSTRAP.md`](./modules/second-brain/BOOTSTRAP.md) into a supervised session in your private vault repo, install `.githooks/pre-commit` with its fixture test, and register local MCP keys privately outside chat and git.
3. For a minimal blank starter with verified guard tests, check [`sim0wastaken/full-send/guides/03-vault.md`](https://github.com/sim0wastaken/full-send/blob/main/guides/03-vault.md).

### 5. Prune tools and vet third-party plugins (reference)

Open [`modules/skills-guide/useful-skills.md`](./modules/skills-guide/useful-skills.md) to measure skill context costs, apply the Retirement Ledger, and run the five-step security audit before installing any third-party plugin.

### 6. Grounded tech stack and orchestration brief (reference)

Open [`modules/tech-references/index.md`](./modules/tech-references/index.md) and run the prompt template against `reference-stack.md`, `tool-orchestration-best-practices-and-resources.md`, and `patterns/` to produce `brief-<feature>.md`.

### 7. Tools and practitioners (reference)

Read [`modules/ai-tools/useful-ai-tools.md`](./modules/ai-tools/useful-ai-tools.md) and [`modules/personas/people-to-follow.md`](./modules/personas/people-to-follow.md).

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
