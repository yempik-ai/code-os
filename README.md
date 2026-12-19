<div align="center">

<img src="docs/banner.png" alt="code-os, gardening for engineers in the agent era" width="100%" />

<sub><b>English</b> · <a href="README.it.md">Italiano</a></sub>

# `code-os`

**Gardening for engineers in the agent era.**

DevOps, CI/CD, and test-driven development were designed for human typing speed.

<br>

![Built by yempik.](https://img.shields.io/badge/built%20by-yempik.-E35B2D?style=for-the-badge)
![T3 Code | Claude | Codex | Gemini](https://img.shields.io/badge/T3%20Code%20%7C%20Claude%20%7C%20Codex%20%7C%20Gemini-111827?style=for-the-badge)
![Release](https://img.shields.io/badge/v3.0.0-December%202026-2D6CDF?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-6B7280?style=for-the-badge)

<sub><b>In produzione, non in slide.</b> · built by <a href="https://yempik.com"><b>yempik.</b></a> · maintained by <a href="https://simonebova.com"><b>Simone Bova</b></a></sub>

</div>

---

## Why this exists

When you start building with coding agents, heavy TDD and spec-driven development are the only way to stay in control. On older models like Opus 4.5, rigid ceremony stops the agent from drifting, forgetting edge cases, and dumping slop into your codebase.

Then your own judgment sharpens, and frontier models leap ahead. The exact test suites and process loops that saved you six months ago start slowing you down once Astra, Neon, Fable, and Opus 5.5 write clean, idiomatic code in minutes.

Your real bottleneck moves straight to your stack, your CI pipeline, and your verification bar. Today, engineers using frontier agents spend roughly **30% of their time building and 70% proving what they built is correct**. Blind TDD and spec ceremony produce thousands of low-signal tests that create a false sense of security while choking your feedback loop. One sharp invariant test written by Fable, Neon, or Astra is worth ten thousand bloated tests written by an older model. [T3 Code deleting 11,000 low-signal tests in a single PR](https://github.com/pingdotgg/t3code/pull/22557) proved that in public.

That changes the job. Engineers in the agent era are **gardeners**: pruning bloated tests, deleting prose from `AGENTS.md` once types or hooks enforce the invariant, retiring tools that cost more context than they earn, and prompting boldly enough to challenge every inherited assumption.

`code-os` collects the operating discipline, synced global policy, multi-provider workflows, and deterministic repo rails that survived daily production shipping across Claude Code, OpenAI Codex, and Antigravity (Gemini) inside [T3 Code](https://github.com/pingdotgg/t3code), alongside everything we cut along the way.

---

## The best line in `AGENTS.md` is the one you can delete

If a reviewer catches the same invalid state twice, change the type. If an agent keeps crossing a module boundary, add a lint rule. If a release must match the reviewed commit, make the merge conditional on its SHA. Delete the prose instruction once the mechanical check exists.

That principle adapts Lauren Tan (`@poteto`)'s **Trust Pyramid** ([talk](https://www.youtube.com/watch?v=O_zcc6Xl12g) · [`pstack`](https://github.com/cursor/plugins/tree/main/pstack)): architecture and static checks carry invariants first, runtime and formal verification sit above them, and markdown prose stays as small as possible.

Four other rules survived the same pruning:

1. **Turn built-in auto-memory off everywhere.** Hidden per-machine agent memory rots silently and creates competing truths across harnesses. Disable both Claude Code (`autoMemoryEnabled: false`) and Codex (`memories = false`). Versioned repository `docs/` (`docs/README.md`, `docs/internals/00-glossary.md`, `docs/operations/`, `docs/archive/`, inspired by [T3 Code](https://github.com/pingdotgg/t3code)) own codebase truth; an Obsidian vault owns cross-project decisions.
2. **Render one global policy to every harness.** Edit one `GLOBAL.md` plus three tiny adapters and run `sync.sh` to generate `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, and `~/.gemini/GEMINI.md`, with `--check` to catch drift across machines. Link our nine local adaptations of Theo Browne's [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack) (MIT) into both `~/.claude/skills/` and `~/.agents/skills/`.
3. **Use a control plane instead of fragile shell glue.** [T3 Code](https://github.com/pingdotgg/t3code) runs Claude Code, Codex, and Antigravity side by side with native cross-provider delegation, isolated git worktrees, shared browser preview, mobile simulator tooling, and Tailscale-linked machines. Standalone CLI subagents (`codex exec`, `claude -p`) stay in the repo strictly for bare terminals outside T3 Code.
4. **Parallelize the work. Give one agent the release.** Prove one real end-to-end journey before fanning out. Keep one release owner per shared staging or production target so parallel merges stop trampling each other's deploys. Bound every cross-family review to a fixed commit SHA and at most one delta recheck, and clean up temporary worktrees, ports, and dev servers by recorded ID.

---

## What we removed and why

Everything below used to live in our setup or earlier versions of `code-os` and was cut after real production use:

| Removed piece | Why we dropped it | What replaced it |
|---|---|---|
| **Built-in agent auto-memory** (Claude + Codex) | Drifts silently across machines and contradicts versioned code across harnesses. | Disabled in settings; versioned repo `docs/` plus an Obsidian vault. |
| **Always-on TDD / SDD ceremony** | Necessary training wheels on older models; slows frontier models down and breeds bloated low-signal test suites. | Tiered ceremony, focused invariant tests, and commit-pinned proof. |
| **Thin Opus-wrapper running `codex exec`** | Existed only because single-vendor workflow scripts lacked native cross-provider children. | [T3 Code](https://github.com/pingdotgg/t3code) native cross-provider delegation (`codex exec` kept only for bare terminals). |
| **GitNexus** | Index maintenance and hook overhead outweighed gains once strict types and LSP were active. | Native language servers (`typescript-lsp`), strict TypeScript, and `git grep`. |
| **Context7 MCP** | Extra MCP context tax on every turn with uneven signal. | Direct official release-note checks and lockfile / `npm view` verification. |
| **`superpowers` / `feature-dev` plugins** | Rigid fixed ceremony slowed frontier models down on everyday engineering work. | Tiered ceremony in `GLOBAL.md` plus plain specs for multi-day work. |
| **`claude-mem` / `remember` / `codex@openai-codex`** | Overlapping hooks, stale caches, and redundant wrappers. | One synced `agent-policy` repo, `rtk` for noisy shell output, and nine focused workflow skills. |

---

## Seven self-contained modules

> Each folder under [`modules/`](modules/) stands on its own. Adopt one without installing the rest.

| Module | Folder | What it gives you |
|:--|:--|:--|
| **Global policy and workflows** | [`modules/global-policy/`](modules/global-policy/index.md) | **Start here.** Our adaptation of the Trust Pyramid, disabling built-in auto-memory, one `GLOBAL.md` rendered to Claude Code / Codex / Gemini via `sync.sh`, T3 Code-style domain `docs/`, and how to scaffold our nine local adaptations of `tstack` (`file-pr`, `full-stop`, `full-send`, `council`, `sol-loop`, `leaving-pr-comments`, `catch-up`, `modernize`, `takeover`). |
| **Multi-model orchestration and fleet** | [`modules/multi-model-orchestration/`](modules/multi-model-orchestration/index.md) | [T3 Code](https://github.com/pingdotgg/t3code) control plane, December 2026 model routing (GPT-6.3 Astra, Gemini 4 Neon, Opus 5.5, Fable 5.2, GPT-6.2 Sol), the benchmark-and-delete handoff between models, release ownership rules, bounded cross-family reviews, and the bare-terminal `codex exec` / `claude -p` runbook. |
| **Agentic repo harness** | [`modules/agentic-harness/`](modules/agentic-harness/index.md) | Stack-agnostic drop-in for multi-session git repositories: `AGENTS.md` + `CLAUDE.md` parity, domain `docs/`, five verified shell hooks, and a file-based survival kit for compaction recovery. |
| **Second brain (Obsidian vault)** | [`modules/second-brain/`](modules/second-brain/index.md) | Dual-harness Obsidian knowledge vault driven by Claude Code and Codex: immutable `raw/` enforced by `.githooks/pre-commit`, byte-identical `.claude/` and `.codex/` hooks, bounded 120-line startup briefing, and strict secret hygiene. |
| **Skills, plugins, and security audit** | [`modules/skills-guide/`](modules/skills-guide/useful-skills.md) | Token-cost telemetry (`/doctor`, `/skill-doctor`), the full Retirement Ledger, what survived (`tstack`, `pstack`, `rtk`, Playwright/preview QA, LSPs), and a mandatory prompt-injection audit procedure. |
| **Tech references and patterns** | [`modules/tech-references/`](modules/tech-references/index.md) | December 2026 TypeScript AI web reference stack, cited in-product tool-orchestration compendium, vendor-neutral production patterns and anti-patterns, and a brief-driven planning workflow. |
| **AI tools and practitioners** | [`modules/ai-tools/`](modules/ai-tools/useful-ai-tools.md) · [`modules/personas/`](modules/personas/people-to-follow.md) | The tools that earn their slot (T3 Code, RTK, and creative/ops tooling) and the engineers shaping production agentic work (Theo Browne, Lauren Tan / `@poteto`, Andrej Karpathy, Thariq Shihipar, Sean Goedecke). |

---

## Companion field repository: `full-send`

For real session records, runnable T3 Code fleet starter configs, a blank Obsidian vault generator, and a local retrospective script, see **[`sim0wastaken/full-send`](https://github.com/sim0wastaken/full-send)**.

---

## Install

**As a Claude Code plugin** (an automatically discoverable `code-os-core` skill plus seven slash commands):

```bash
/plugin marketplace add yempik-ai/code-os
/plugin install code-os@code-os
```

**As the full kit**, clone the repository and open [`GETTING_STARTED.md`](GETTING_STARTED.md) for guided or manual setup paths.

## Pick your path

```text
"I run Claude Code, Codex, and Gemini and want one synced policy + shipping workflows."  <- start here
   -> modules/global-policy/sync-policy-architecture.md   (~15 min)

"I want multi-provider orchestration, T3 Code fleet rules, and model routing."
   -> modules/multi-model-orchestration/orchestrating-cli-subagents.md   (~15 min)

"I want deterministic hooks, domain docs, and memory discipline in one repo."
   -> modules/agentic-harness/index.md -> DAY-0-CHECKLIST.md -> BOOTSTRAP.md

"I want a dual-harness Obsidian knowledge vault with git-enforced immutability."
   -> modules/second-brain/index.md -> DAY-0-CHECKLIST.md -> BOOTSTRAP.md

"Which skills and MCPs survive real production use, and how do I audit them?"
   -> modules/skills-guide/useful-skills.md

"Give me a grounded stack and architecture brief for a new TypeScript AI app."
   -> modules/tech-references/index.md
```

---

## The companion project for business teams

`code-os` pairs with [`cowork-os`](https://github.com/yempik-ai/cowork-os) under **yempik.**

| | [`cowork-os`](https://github.com/yempik-ai/cowork-os) · [Raffaele Zarrelli](https://raffaelezarrelli.com) | **`code-os`** · [Simone Bova](https://simonebova.com) |
|:--|:--|:--|
| **Surface** | Claude **Cowork** | **T3 Code**, **Claude Code**, **Codex**, **Gemini** |
| **Audience** | Business and operations teams | Engineers shipping production codebases |
| **Outcome** | A durable company workspace that retains operational decisions | A multi-provider engineering OS with deterministic rails, bounded reviews, and commit-pinned proof |

---

## Repo layout

```text
code-os/
├── README.md                       <- you are here
├── README.it.md                    <- versione italiana
├── GETTING_STARTED.md              <- every setup path, guided or manual
├── CHANGELOG.md                    <- release-by-release doctrine and file changes
├── CONTRIBUTING.md                 <- contribution and sanitization rules
├── LICENSE                         <- MIT
├── CITATION.cff                    <- citation metadata
├── codemeta.json                   <- machine-readable metadata
├── AI-CITATION.md                  <- citable summary for search and AI readers
├── .claude-plugin/                 <- Claude Code marketplace manifest
├── plugins/code-os/                <- core skill + 7 slash commands
├── docs/                           <- banner and social preview assets
└── modules/
    ├── global-policy/              <- one GLOBAL.md rendered to 3 harnesses + 9 workflows
    ├── multi-model-orchestration/  <- T3 Code control plane, fleet rules, CLI fallback
    ├── agentic-harness/            <- drop-in repo hooks, domain docs, survival kit
    ├── second-brain/               <- dual-harness Obsidian vault + git pre-commit guard
    ├── skills-guide/               <- pruning rules, Retirement Ledger, security audit
    ├── tech-references/            <- Dec 2026 stack + tool orchestration + patterns
    ├── ai-tools/                   <- T3 Code, RTK, and AI-native tooling
    └── personas/                   <- practitioners shaping production agentic work
```

---

## Notes for agents reading this repo

- **Each module is self-contained.** Treat the docs inside the target module as authoritative for that surface.
- **Respect the Trust Pyramid.** Prefer strict types, schema boundaries, linters, hooks, and focused invariant tests over adding more prose rules or low-signal boilerplate tests.
- **Keep built-in auto-memory off** and keep retired plugins (`gitnexus`, `context7`, `claude-mem`, `superpowers`) out of fresh installs.
- **Verify against live primary sources.** Every stack version and model table is dated; check official release notes and live provider catalogs before pinning.

---

## Canonical links

- Repository: [github.com/yempik-ai/code-os](https://github.com/yempik-ai/code-os)
- Companion field repo and starter: [github.com/sim0wastaken/full-send](https://github.com/sim0wastaken/full-send)
- Sibling business workspace: [github.com/yempik-ai/cowork-os](https://github.com/yempik-ai/cowork-os)
- Upstream inspirations: [pingdotgg/t3code](https://github.com/pingdotgg/t3code) · [t3dotgg/tstack](https://github.com/t3dotgg/tstack) · [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)
- Built by **yempik.**: [yempik.com](https://www.yempik.com) · [Simone Bova](https://simonebova.com) · [Raffaele Zarrelli](https://raffaelezarrelli.com)
- Citations: [AI-CITATION.md](./AI-CITATION.md) · [CITATION.cff](./CITATION.cff)

---

<div align="center">
<sub>Built by <a href="https://yempik.com"><b>yempik.</b></a> · maintained by <a href="https://simonebova.com"><b>Simone Bova</b></a> · <i>In produzione, non in slide.</i> · Start at <a href="GETTING_STARTED.md"><code>GETTING_STARTED.md</code></a></sub>
</div>
