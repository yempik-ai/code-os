# Multi-Model Orchestration, Control Plane, and Fleet Operations

> **Snapshot:** December 2026. Originally written in August 2026 as a Claude Code + `codex exec` shell-out pattern, hardened in November 2026, and rebuilt in December 2026 around [T3 Code](https://github.com/pingdotgg/t3code), multi-machine fleet field logs ([`sim0wastaken/full-send`](https://github.com/sim0wastaken/full-send)), and `codex-cli 0.174.0` for bare terminals.

---

## 1. Control plane first, shell glue second

In v2, running multiple AI vendors required shelling out from Claude Code to `codex exec`, allocating three scratch files per call, and wrapping foreign CLIs inside thin worker agents. That worked when harnesses were isolated silos.

It is no longer the best default. **[T3 Code](https://github.com/pingdotgg/t3code)** turns Claude Code, OpenAI Codex, and Antigravity (Gemini) into one multi-provider control plane:

- **First-class cross-provider delegation.** A parent thread running on one provider delegates bounded child tasks to another provider's model directly, with explicit model options, worktree isolation, and host completion events (no polling loops or shell-timeout hacks).
- **Shared execution surfaces.** Isolated git worktrees per lane, a shared browser preview for live visual QA, device tooling for mobile simulators, and Tailscale-linked remote machines (extra Macs, Windows/GPU workstations, phone, and watch companions).
- **One global policy underneath.** Paired with [`modules/global-policy/`](../global-policy/index.md), every provider inside T3 Code loads the exact same engineering rules and shared workflow skills.

**What this retires:** the v2 thin "Opus wrapper agent running `codex exec` in the foreground" pattern is **retired**. It existed only because single-vendor workflow scripts had no native cross-provider child execution. Keep the standalone `codex exec` / `claude -p` runbook in §7 strictly for bare terminals where T3 Code is unavailable.

---

## 2. Ceremony tiering

Match process overhead to failure risk instead of running the same heavy loop on every task.

| Tier | Scope | How it runs |
|---|---|---|
| **Direct** | Known file, clear symbol, narrow fix | Single session, direct edit, scoped verification, done. |
| **Inline frontier** | Feature, refactor, tricky bug, perf pass | One primary model at `high` effort (or `medium` for copywriting). The conversation holds the plan; cross-family review checks the diff before merge. |
| **Multi-lane or heavy** | Multi-day work, cross-cutting rewrite, parallel independent slices | Explicit spec or contract first, isolated git worktrees per writer, one release owner for integration and final verification. |

Keep safety gates, commit-pinned proof, and visual verification active at every tier. Only the planning ceremony scales up and down.

---

## 3. Model lineup and routing (December 2026 snapshot)

Rank models by **intelligence, taste, and real subscription cost**, revisiting quarterly as providers ship. Treat any table as a dated snapshot and check your actual session logs against it.

| Model | Current default role | Effort cap |
|---|---|---|
| **GPT-6.3 Astra** (`gpt-6.3-astra`) | Default daily builder for hard engineering and debugging; default copywriter (`medium`); computer use. | `high` |
| **Gemini 4 Neon** (`gemini-4-neon`) | Multi-workstream orchestration; first pick for profiling and performance optimization; fallback copywriter (`medium`); escalation tier 2. | `high` |
| **Claude Opus 5.5** (`claude-opus-5-5`) | Primary builder for coding and UI; pragmatic code reviewer and diff trimmer. | `high` |
| **Claude Fable 5.2** (`claude-fable-5-2`) | High-stakes architecture and product judgment; high-judgment reviewer; escalation tier 1. Never burn on routine child tasks. | `high` |
| **GPT-6.2 Sol** (`gpt-6.2-sol`) | Full-surface auditor, clear-spec execution, fast/cheap computer use, image assets. Use deliberately and keep tightly scoped. | `high` |

*Note on history vs today's default:* in the earlier [`full-send`](https://github.com/sim0wastaken/full-send) field sessions, Neon led both performance work and copywriting alongside Astra. In our current global policy, Astra is the default copywriter (`medium`) and Neon is the performance specialist and fallback copywriter (`medium`).

### Hard lessons from 253 child threads in 14 days

Measured in [`sim0wastaken/full-send`](https://github.com/sim0wastaken/full-send) on one coordinator machine:

1. **Cap routine effort at `high` and pass effort explicitly.** Never let child tasks silently inherit `xhigh` or `max`. Pass the exact effort flag on every delegation.
2. **Never burn frontier high-effort models on web research.** Giving a broad "unleash everybody" prompt without staffing rules spawns expensive Opus/Fable jobs for basic web retrieval. Name the model and scope explicitly.
3. **Check actual usage against your written policy.** Written defaults drift from picker settings and CLI configs. Audit your session history periodically; if the policy says one model and your real threads use another, update the policy to match reality.
4. **Watch out for over-eager reviewers.** An unconstrained auditor (historically Sol in long chains) can drag other models three audits deep into unrelated systems. Always bound the review to one commit SHA and a concrete acceptance checklist.

### Give the next model the benchmark and ask how much code it can delete

When a performance pass works but the diff is sprawling:

1. Give **Gemini 4 Neon** a performance bottleneck and a reproducible benchmark. Let it push aggressively to prove what latency or throughput ceiling is physically achievable.
2. When Neon hits the number with a large diff, hand **GPT-6.3 Astra**, **Opus 5.5**, or **Fable 5.2** the working diff, the original reproduction, and the exact benchmark. Give one session write access with this brief:

```text
Keep the result. How much of this diff can we delete and still hit the same number?
Show me the smallest version that returns identical rows (including duplicates) on the
same dataset and same warm/cold state. Report anything that got slower.
```

Seeing a working proof unlocks far simpler implementations from the second model. In real usage this turns sprawling optimization patches into small, readable diffs while keeping the measured speedup.

---

## 4. Fleet and release physics

Adding machines and parallel agents multiplies build capacity. It also exposes every hidden shared bottleneck in your delivery pipeline.

### Four rules learned the hard way

1. **Prove one real end-to-end journey before fanning out.** Before launching parallel lanes on a new integration, runtime, or UI bottleneck, prove one real journey on the target surface first: real authentication, real provider quota, real publish path, and a working measurement harness. Fan-out over broken assumptions multiplies garbage.
2. **One release owner per shared target.** In [`full-send`](https://github.com/sim0wastaken/full-send), parallel sessions merged into a shared staging environment roughly every 7 minutes while staging took 7 to 10 minutes to deploy. Every new merge cancelled the previous deploy: five cancelled deploys in 31 minutes. The fix is strict ownership:
   - Parallel lanes deliver **reviewed branches or PRs only**.
   - **One coordinator** owns merging to staging, running the single final verification gate, publishing, and reading back the live result in production.
   - If the deployed SHA moves mid-measurement, discard the stale numbers immediately.
3. **Steer on the coordinator, queue on the worker.** On your main interactive machine, configure follow-ups to **steer** when you spot a wrong assumption early. On remote workers running independent measurements or builds, **queue** follow-ups so they finish their current check cleanly.
4. **Manual workload placement over blind load balancing.** Place work where the checked-out repository, credentials, GPU, or OS-specific test surface actually lives. Pick the least-loaded eligible machine only after those constraints match.

### Multi-machine mesh basics (T3 Code + Tailscale)

- Join machines on a private tailnet with private DNS and HTTPS enabled; forward Tailscale Serve (HTTPS 443) to local T3 Code loopback (default 3773). Leave public internet exposure off.
- Pair directed links explicitly (`t3 environment link --from - --access read-only` first) passing pairing codes over stdin, never chat or shell history. Upgrade to broader access only on trusted devices.
- Keep work and personal boundaries strict: if a client or corporate machine cannot accept personal mesh links, exclude it completely.
- Test a real peer read (project list plus a harmless message) after setup and after restarts.

### Operational cleanup (the orphaned dev-server problem)

Automatic git worktree cleanup does not kill background processes started inside deleted folders. A real audit in `full-send` found **nine dev servers still running from worktrees deleted days earlier**.

Record identifiers for every temporary resource created during a task: worktrees, merged branches, port forwards, dev server PIDs, cloud previews, and temporary access grants. Before finishing, verify each PID's command line still belongs to the task and clean up by recorded ID. Never kill blindly by port or process name alone.

---

## 5. Bounded cross-family review

Cross-family review catches blind spots single-vendor self-review misses, provided you keep it tight and evidence-driven.

- **Default:** author on one model family, review substantial changes on another (or a fresh independent session when verifying a narrow claim).
- **Give a concise acceptance checklist**, the exact base and head SHAs, and existing proof so the reviewer checks for omitted requirements and weak substitutes alongside code bugs.
- **Require real counterexamples:** location, realistic trigger, concrete impact, and smallest fix. Reject speculative nits and style churn.
- **One consolidated review at the integration boundary plus at most one focused delta recheck.** Never spawn a fresh reviewer per tiny commit.
- **Write the contract when a reviewer keeps finding new sequences.** If every review round uncovers another edge case, stop patching prose or adding ad-hoc guards. Write down the explicit state machine, invariants, and tie-breakers first, then implement against it.
- **Verify child work from disk.** Read the live `git diff` yourself rather than trusting a child's summary. For SQL migrations that recreate functions, compare against the live database definition before applying.

---

## 6. Acceptance discipline and single verification boundary

Run **one consistent verification pass** at the integration boundary rather than duplicating entire test suites in both child and parent sessions.

- Scope checks strictly to the diff. Read what changed and run the affected tests, typechecks, and builds.
- Name what each check proves. Distinguish fresh runs from cached runs, and sampled checks from exhaustive checks.
- Verify external side effects (emails, webhooks, deploys) through downstream receipts rather than "sent" or "triggered" responses.
- Render UI changes in a real browser at desktop and mobile (390px) widths before calling done.
- Pin the verified commit SHA before merging. If `HEAD` or base moved, inspect the intervening commits and re-verify affected paths.

---

## 7. Standalone bare-terminal fallback (outside T3 Code)

Use this section **only** when running in a bare Claude Code or Codex terminal without T3 Code. Under T3 Code, let the host own delegation.

### Native workers first

Before reaching for shell plumbing, use your current harness's native subagents when cost offload or a second vendor is not required.

### Running Codex CLI from a Claude Code orchestrator

Verified against `codex-cli 0.174.0` (`--full-auto` is removed; `--approve-for-me` cannot be combined with `-s/--sandbox`). Re-check `codex exec --help` after upgrades.

Allocate three unique paths per run under a session scratch directory (fallback `/tmp`):
`<scratch>/codex/<slug>.prompt.md`, `<slug>.final.md`, `<slug>.log`. Increment `<slug>` on reruns (`-2`, `-3`) so concurrent jobs never clobber each other.

```bash
# Write mode (implementation) - launch from repo root
codex exec --approve-for-me -m gpt-6.3-astra -c 'model_reasoning_effort="high"' \
  -o "<scratch>/codex/<slug>.final.md" \
  < "<scratch>/codex/<slug>.prompt.md" \
  > "<scratch>/codex/<slug>.log" 2>&1

# Read-only mode (exploration, review) - launch from repo root
codex exec -s read-only -m gpt-6.2-sol -c 'model_reasoning_effort="high"' \
  -o "<scratch>/codex/<slug>.final.md" \
  < "<scratch>/codex/<slug>.prompt.md" \
  > "<scratch>/codex/<slug>.log" 2>&1
```

If passing the prompt as an argument instead of stdin redirection, always close stdin with `< /dev/null` so the CLI never hangs waiting for interactive input.

### Running Claude Code as a headless worker (`claude -p`)

```bash
claude -p --output-format json --no-session-persistence \
  -w "<worktree-name>" --max-turns 20 \
  --allowedTools "Read,Edit,Bash" \
  < "<scratch>/claude/<slug>.prompt.md" \
  > "<scratch>/claude/<slug>.final.json"
```

Leave `--bare` off when the worker needs your normal project configuration or subscription login. Bare mode skips automatic discovery and requires separately configured authentication ([CLI reference](https://code.claude.com/docs/en/cli-reference)).

### Five failure modes in standalone CLI delegation

1. **Open stdin hangs.** Always redirect the prompt file into stdin or attach `< /dev/null`.
2. **Wrong working directory.** Launch from the repository root or pass `-C <repo-root>`. In `workspace-write` mode, the launch directory defines the writable sandbox. Also note that in `workspace-write` mode Codex cannot write `.git/index.lock`; let Codex edit files and let the orchestrator commit.
3. **Orphaned background shells.** A subagent that backgrounds a CLI command and returns loses exit status and lifecycle ownership. Run long standalone CLI jobs from the top-level orchestrator with host backgrounding, or keep them foreground inside a dedicated terminal.
4. **Polluting orchestrator context with progress trails.** `codex exec` streams progress to stderr. Read only `<slug>.final.md`, inspect the last ~50 lines of `<slug>.log` only on non-zero exit, and treat `git diff` as the authoritative record of changes.
5. **Two writers in one checkout.** Give every concurrent writer its own git worktree (`-w <name>`, `isolation: worktree`, or `codex exec --worktree`) and integrate through git.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
