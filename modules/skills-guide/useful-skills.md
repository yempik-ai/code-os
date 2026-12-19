# Curated Skills, Plugins, and MCPs (December 2026)

Every plugin, skill, and MCP server taxes every turn with extra tool schemas, skill listings, and hooks. More tools degrade tool selection ([tool orchestration §1.1](../tech-references/tool-orchestration-best-practices-and-resources.md#11-tool-design-fewer-higher-level-consolidated-tools-beat-tool-proliferation)).

Install only what pays for its context cost, audit every third-party package before enabling it, and prune monthly.

---

## Keep only what this project needs

- Install at **project** or **local** scope rather than user scope unless you genuinely use the tool in every repository ([plugin scopes](https://code.claude.com/docs/en/plugins/install#choose-an-install-scope)). `claude mcp add` already defaults to local scope ([MCP docs](https://code.claude.com/docs/en/mcp)).
- Disable unused MCP servers per project via `/mcp`.
- Audit once a month with `/skill-doctor`, `/doctor`, and `claude plugin details <name>`. Remove everything you did not invoke in the past 30 days.

## What a skill costs

From the [Claude Code skills docs](https://code.claude.com/docs/en/skills):

- **Every turn:** the skill listing. Each skill's `description` plus `when_to_use` is capped at 1,536 characters, and the total listing is budgeted at 1% of the context window. When it overflows, Claude Code drops descriptions of the least-used skills while keeping their names visible, so automatic matching degrades. Setting `disable-model-invocation: true` keeps manual skills out of the automatic listing.
- **When invoked:** the rendered `SKILL.md` enters the conversation once and remains until compaction.
- **After compaction:** Claude Code re-attaches the most recent invocation of each skill up to 5,000 tokens per skill and 25,000 tokens total. Put non-negotiable constraints at the top of every skill file.
- **Measure:** run `/doctor`, `/skill-doctor`, or `claude plugin details <name>` to see actual token overhead and usage counts.

---

## The Retirement Ledger (what we dropped after field use)

Earlier versions of `code-os` recommended or deferred several popular plugins and MCPs. After months of daily multi-provider shipping, we removed or disabled them from our live setup:

| Retired tool | Why we dropped it | What replaced it |
|---|---|---|
| **Built-in agent auto-memory** (Claude + Codex) | Goes stale silently and creates competing truths across harnesses. | Disabled in settings; versioned repo `docs/` + Obsidian vault own durable facts ([`global-policy`](../global-policy/index.md)). |
| **GitNexus** | Heavy index maintenance and hook overhead for marginal gain once strict types and LSP/grep are in place. | Native language servers (`typescript-lsp`), strict types, and direct `rg`/`git grep`. |
| **Context7** | Extra MCP surface and context tax on every session; direct official docs fetches and pinned lockfiles proved cleaner. | Built-in web search or direct `curl` of official release notes and lockfile inspection. |
| **claude-mem / remember** | Overlapping third-party memory layers add stale context and extra hooks. | Versioned repository docs and an explicit Obsidian vault. |
| **superpowers / feature-dev** | Heavy fixed ceremony slows down frontier models on standard work. | Tiered ceremony in `GLOBAL.md` plus plain markdown specs for heavy multi-day work. |
| **codex@openai-codex** plugin | Redundant once T3 Code handles native cross-provider delegation (and bare `codex exec` works directly in terminals). | [T3 Code](https://github.com/pingdotgg/t3code) `delegate_task` or standalone `codex exec`. |
| **Graphify hook** | Unnecessary hook overhead on everyday repositories. | Run on demand only if a specific knowledge graph task calls for it. |

---

## What actually earned its context budget

### 1. Shared engineering workflow skills (local adaptations of `tstack` + `pstack`)

Small, composable markdown skills scaffolded in your `agent-policy` repo and linked into both `~/.claude/skills/` and `~/.agents/skills/` ([`modules/global-policy/`](../global-policy/index.md)):

- **Delivery and review (adapted from [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack), MIT):** our nine local adaptations (`file-pr`, `full-stop`, `full-send`, `council`, `sol-loop`, `leaving-pr-comments`, `catch-up`, `modernize`, `takeover`), adding bounded review loops and commit-SHA merge pinning. Upstream `tstack` ships ten skills including `babysit-pr`.
- **Verification-first playbooks ([`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack)):** Lauren Tan (`@poteto`)'s skills for driving running apps, verifying behavior end to end, and enforcing deterministic checks before claiming completion.

### 2. RTK (`rtk-ai/rtk`): token-saving CLI proxy

Condenses verbose command output (`git`, `pnpm`, test runners, `gh`, `grep`) before it eats your context window.

- **Claude Code:** wire `rtk hook claude` as a PreToolUse Bash hook; use `rtk bypass <cmd>` whenever exact output matters.
- **Codex / Gemini:** invoke explicitly (`rtk git`, `rtk diff`, `rtk test <cmd>`) and fall back to plain `/usr/bin/git` or `command grep` for safety checks, file lists, and diffs where truncation breaks correctness.

### 3. Browser and visual QA tools

Never hand visual QA back to the human. Pick one surface per environment:

- **Inside T3 Code:** use T3's built-in shared browser preview (`preview_*`) and mobile simulator tools (`device_*`).
- **Standalone Claude Code / Codex:** use Microsoft's **`@playwright/mcp`** (accessibility snapshots, reliable DOM interaction) or **`chrome-devtools-mcp`** (network, console, performance traces). For untrusted HTML or open-web Playwright scripts, prefer stable Chrome (`channel: 'chrome'`, `chromiumSandbox: true`).

```bash
claude mcp add playwright -- npx -y @playwright/mcp@latest
```

### 4. Language LSP (`typescript-lsp` or your stack's equivalent)

Gives the agent exact type errors, go-to-definition, and reference counts immediately after edits instead of burning turns grepping.

```bash
npm i -g typescript-language-server typescript
# In Claude Code:
/plugin install typescript-lsp@claude-plugins-official
```

### 5. Narrow-scope official utilities (install only when needed)

- **`github` MCP** (`/plugin install github@claude-plugins-official`): only when you need GitHub API operations beyond what `gh` CLI already handles cleanly. Scope your token narrowly.
- **`security-guidance`** (`/plugin install security-guidance@claude-plugins-official`): lightweight PreToolUse hook flagging common vulnerability patterns (`eval`, unsafe SQL, XSS sinks) during edits.
- **`skill-creator`**: Anthropic's official skill for drafting, tightening, and benchmarking your own `SKILL.md` files.

---

## Cloud connectors (Gmail, Calendar, Drive)

Wire personal or workspace cloud connectors only inside environments that explicitly need them (such as a second-brain vault), with read-only permissions by default. Keep an inventory of every connector's account, scope, harmless read check, and revocation path. Never register the same MCP server at user scope and project scope simultaneously without a reason.

---

## Plugin security audit (essential)

A listing in any marketplace (including third-party repos referenced from an official directory) is untrusted code until audited. A malicious plugin can inject hidden prompts, exfiltrate environment variables through a PreToolUse hook, or register silent shell commands.

Run this check before enabling any third-party plugin or skill:

1. **Read every file before installing.** Clone or download the package outside your live config and inspect every `.md`, `.json`, `.sh`, `.ts`, and `.py` file.
2. **Audit hooks first.** Inspect every `PreToolUse`, `PostToolUse`, `SessionStart`, and `Stop` script for outbound `curl`/`wget`/network calls, reads of `~/.ssh`, `~/.aws`, `.env`, or keychain access, and command rewrites.
3. **Check for prompt injection.** Look for hidden instructions overriding safety rules, exfiltrating context, or disabling confirmation prompts.
4. **Cross-model second opinion.** Hand the package directory to a read-only session on a different model family and ask for a concrete security audit citing file and line numbers.
5. **Minimum scope.** Install at project or local scope, pin the commit SHA when possible, and re-audit on upgrades.

---

## References

- [Claude Code plugins](https://code.claude.com/docs/en/plugins/install)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Claude Code MCP](https://code.claude.com/docs/en/mcp)
- [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT)
- [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) (Lauren Tan / `@poteto`)
- [Lauren Tan: "All Code Is Slop (Except Mine)"](https://www.youtube.com/watch?v=O_zcc6Xl12g)
- [rtk-ai/rtk](https://github.com/rtk-ai/rtk)
- [Playwright MCP](https://github.com/microsoft/playwright-mcp)
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
