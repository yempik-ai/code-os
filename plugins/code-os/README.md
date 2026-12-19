# code-os (Claude Code plugin)

The installable core of [`code-os`](https://github.com/yempik-ai/code-os) v3: an automatically discoverable engineering discipline skill plus seven slash commands covering global policy sync, multi-model orchestration, repo harness setup, dual-harness second brain, skills auditing, and tech-stack planning.

`code-os` pairs with [`cowork-os`](https://github.com/yempik-ai/cowork-os), [Raffaele Zarrelli](https://raffaelezarrelli.com)'s workspace for business and operations teams. Built by **yempik.** · MIT.

## Install

In Claude Code:

```bash
/plugin marketplace add yempik-ai/code-os
/plugin install code-os@code-os
```

## What you get

| Name | What it does |
|---|---|
| `code-os-core` *(discoverable skill)* | Enforces the Trust Pyramid, tiered ceremony, single verification boundary tied to the shipped SHA, bounded cross-family review, and tool pruning. |
| `/code-os:install` | Guided router that picks the one module matching your immediate problem. |
| `/code-os:policy` | Scaffolds a synced `agent-policy` SSoT repo (`GLOBAL.md` + 3 adapters + `sync.sh`), disables auto-memory, and links shared workflows. |
| `/code-os:subagents` | Configures T3 Code multi-provider routing, fleet release rules, and the standalone bare-terminal CLI runbook (`codex exec` / `claude -p`). |
| `/code-os:harness` | Installs the drop-in repo harness: `AGENTS.md` + `CLAUDE.md` parity, domain `docs/`, five enforcement hooks, and survival kit. |
| `/code-os:second-brain` | Drives the dual-harness Obsidian knowledge vault setup with `.githooks/pre-commit` immutability guards. |
| `/code-os:skills` | Audits installed skills/MCPs, checks token costs, surfaces the Retirement Ledger, and walks the plugin security audit. |
| `/code-os:stack` | Turns a short project brief into a grounded stack and architecture plan. |

## Plugin vs full repository

This plugin ships the runnable core skill and seven self-contained commands. Clone the [full repository](https://github.com/yempik-ai/code-os) when you want the complete module docs, `DAY-0-CHECKLIST.md` and `BOOTSTRAP.md` setup prompts, authoritative specs, and architecture references offline.

---

<sub>In produzione, non in slide. · built by <a href="https://yempik.com"><b>yempik.</b></a> · maintained by <a href="https://simonebova.com"><b>Simone Bova</b></a></sub>
