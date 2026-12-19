# Global Policy and Shared Workflows Architecture

> **Snapshot:** December 2026. Field-tested across macOS and Windows machines running Claude Code, OpenAI Codex, and Antigravity (Gemini) inside [T3 Code](https://github.com/pingdotgg/t3code).
>
> **Companion starter:** If you want a ready-to-stage repository with verification scripts and real session logs, see [`sim0wastaken/full-send`](https://github.com/sim0wastaken/full-send).

---

## 1. Our adaptation of Lauren Tan's Trust Pyramid

Longer `AGENTS.md` files do not make agents reliable. Every line of prose competes for attention with the actual diff, drifts out of sync with the codebase, and fails probabilistically.

Lauren Tan (`@poteto`) framed the hierarchy in her talk *"All Code Is Slop (Except Mine)"* ([video](https://www.youtube.com/watch?v=O_zcc6Xl12g)) and [`pstack`](https://github.com/cursor/plugins/tree/main/pstack), including formal verification methods (TLA+, Lean) for high-stakes systems. Below is our day-to-day adaptation for production web and agentic codebases:

```text
  4. Minimal prose        (GLOBAL.md, repo AGENTS.md, workflow skills)
  3. Verification         (focused tests, runtime/formal checks, visual QA, commit-pinned proof)
  2. Static analysis      (strict TypeScript, schema boundaries, linters, pre-commit hooks)
  1. Architecture         (clean module boundaries, explicit state machines, closed tokens)
```

The best line in `AGENTS.md` is the one you can delete:

- If a reviewer catches the same invalid state twice, change the type or schema.
- If an agent keeps crossing a module boundary, add a lint rule or hook.
- Once a mechanical check owns the invariant, delete the prose rule from `GLOBAL.md` and `AGENTS.md`.
- Keep global prose focused on judgment compilers cannot check: scope discipline, verification standards, audience checks, resource cleanup, and review bounds.

---

## 2. Turn built-in auto-memory off

When you run multiple harnesses on the same codebase, hidden per-harness memory stores create competing versions of reality. Claude remembers a deprecated build command, Codex remembers an old branch name, and neither memory is version-controlled or reviewable in a diff.

Disable built-in memory in both harnesses and treat versioned repository files as the sole source of truth for codebases.

### Claude Code (`~/.claude/settings.json`)

```json
{
  "autoMemoryEnabled": false,
  "env": {
    "CLAUDE_CODE_DISABLE_AUTO_MEMORY": "1"
  }
}
```

### OpenAI Codex (`~/.codex/config.toml`)

```toml
[features]
memories = false

[memories]
use_memories = false
generate_memories = false
```

### Where durable knowledge goes instead

| Knowledge type | Authoritative owner |
|---|---|
| Current architecture, invariants, glossary, runbooks | Versioned `docs/` inside the product repository |
| Cross-project judgment, shipping rules, model limits | Your synced `agent-policy` repository (`GLOBAL.md`) |
| Cross-project career, strategy, and post-mortem lessons | Your Obsidian vault ([`modules/second-brain/`](../second-brain/index.md)) |

---

## 3. One policy repo, three rendered targets

Keep your global policy in a private git repository (for example `agent-policy`) cloned on every machine and symlinked at `~/.agent-policy`.

```text
agent-policy/
├── GLOBAL.md              # provider-neutral engineering rules (edit only here)
├── adapter-claude.md      # 5-10 lines of Claude Code harness specifics
├── adapter-codex.md       # 5-10 lines of Codex harness specifics
├── adapter-gemini.md      # 5-10 lines of Gemini / Antigravity specifics
├── CLI-REFERENCE.md       # loaded on demand only (standalone CLI flags, machine quirks)
├── sync.sh                # renders targets, backs up diffs, links skills, checks drift
└── skills/
    ├── LICENSE.tstack     # MIT attribution for tstack-derived skills
    ├── catch-up/SKILL.md
    ├── council/SKILL.md
    ├── file-pr/SKILL.md
    ├── full-send/SKILL.md
    ├── full-stop/SKILL.md
    ├── leaving-pr-comments/SKILL.md
    ├── modernize/SKILL.md
    ├── sol-loop/SKILL.md
    └── takeover/SKILL.md
```

### Target mapping

| Rendered file or link | Destination |
|---|---|
| `adapter-claude.md` + `GLOBAL.md` | `~/.claude/CLAUDE.md` |
| `adapter-codex.md` + `GLOBAL.md` | `~/.codex/AGENTS.md` |
| `adapter-gemini.md` + `GLOBAL.md` | `~/.gemini/GEMINI.md` and symlink `~/.gemini/config/GEMINI.md` |
| `skills/<name>/` | Linked into both `~/.claude/skills/<name>` and `~/.agents/skills/<name>` |
| Checkout root | Linked at `~/.agent-policy` for stable script and doc paths |

### Why adapters stay tiny

Each adapter contains only harness mechanics that genuinely differ:

- **`adapter-claude.md`**: notes that an optional `rtk` PreToolUse hook rewrites supported shell commands transparently (`rtk bypass <cmd>` when exact output matters) and imports `@RTK.md` if installed.
- **`adapter-codex.md`**: notes explicit `rtk` invocation when installed, and reminds Codex to read `CLAUDE.md` whenever a repo's `AGENTS.md` points to it (Codex ignores `CLAUDE.md` by default).
- **`adapter-gemini.md`**: instructs Antigravity/Gemini to read both `AGENTS.md` and `CLAUDE.md` when separate, and to use native tools directly.

### Idempotent `sync.sh`

Every machine updates with two commands:

```bash
bash ~/.agent-policy/sync.sh --pull   # fast-forward pull, back up previous targets, re-render
bash ~/.agent-policy/sync.sh --check  # exit 1 with unified diff if any target or symlink drifted
```

Core script structure (works on macOS, Linux, and Windows under Git Bash using junctions and hard links where symlinks require elevation):

```bash
#!/usr/bin/env bash
set -eu
set -o pipefail

here="$(cd "$(dirname "$0")" && pwd -P)"
mode="${1:-write}"
backup_root="${BACKUP_ROOT:-$HOME/.agent-policy-backups}"
tmp=""
cleanup() { if [ -n "${tmp:-}" ]; then rm -f "$tmp"; fi; }
trap cleanup EXIT

case "$mode" in
  --pull)
    git -C "$here" pull --ff-only
    exec bash "$here/sync.sh" ;;
  --check|write) ;;
  *) echo "Usage: sync.sh [--pull|--check]" >&2; exit 2 ;;
esac

render() {
  local adapter="$1"
  printf '<!-- GENERATED from agent-policy (GLOBAL.md + %s). Edit source repo and run sync.sh. -->\n\n' "$adapter"
  cat "$here/$adapter"
  printf '\n'
  cat "$here/GLOBAL.md"
}

check_or_link() {
  local link_path="$1" expected_target="$2"
  if [ "$link_path" -ef "$expected_target" ]; then
    echo "ok       $link_path -> $expected_target"
  elif [ -e "$link_path" ] || [ -L "$link_path" ]; then
    echo "CONFLICT $link_path (left untouched)" >&2
    status=1
  elif [ "$mode" = "--check" ]; then
    echo "DRIFT    $link_path"
    status=1
  else
    mkdir -p "$(dirname "$link_path")"
    if [ "${OSTYPE:-}" = msys ]; then
      if [ -d "$expected_target" ]; then
        LINK_PATH="$(cygpath -aw "$link_path")" LINK_TARGET="$(cygpath -aw "$expected_target")" \
          powershell.exe -NoProfile -NonInteractive -Command \
          "New-Item -ItemType Junction -Path \$env:LINK_PATH -Target \$env:LINK_TARGET -ErrorAction Stop | Out-Null"
      else
        ln "$expected_target" "$link_path"
      fi
    else
      ln -s "$expected_target" "$link_path"
    fi
    echo "linked   $link_path -> $expected_target"
  fi
}

status=0
stamp="$(date -u +%Y-%m-%dT%H%M%SZ)"
for pair in \
  "adapter-claude.md:$HOME/.claude/CLAUDE.md" \
  "adapter-codex.md:$HOME/.codex/AGENTS.md" \
  "adapter-gemini.md:$HOME/.gemini/GEMINI.md"; do
  adapter="${pair%%:*}"
  target="${pair#*:}"
  # Refuse to follow destination symlinks or overwrite non-regular targets (e.g. dotfile managers)
  if [ -L "$target" ] || { [ -e "$target" ] && [ ! -f "$target" ]; }; then
    echo "CONFLICT $target (symlink or non-regular file; left untouched)" >&2
    status=1
    continue
  fi
  tmp="$(mktemp)"
  render "$adapter" > "$tmp"
  if [ -f "$target" ] && cmp -s "$tmp" "$target"; then
    echo "ok       $target"
  elif [ "$mode" = "--check" ]; then
    echo "DRIFT    $target"
    [ -f "$target" ] && diff -u "$target" "$tmp" || true
    status=1
  else
    if [ -f "$target" ]; then
      mkdir -p "$backup_root/$stamp"
      cp -p "$target" "$backup_root/$stamp/$(basename "$(dirname "$target")")-$(basename "$target")"
    fi
    mkdir -p "$(dirname "$target")"
    cp "$tmp" "$target"
    echo "written  $target"
  fi
  rm -f "$tmp"
  tmp=""
done

check_or_link "$HOME/.gemini/config/GEMINI.md" "$HOME/.gemini/GEMINI.md"
check_or_link "$HOME/.agent-policy" "$here"

shopt -s nullglob
skill_entries=("$here"/skills/*/SKILL.md)
shopt -u nullglob
if [ "${#skill_entries[@]}" -eq 0 ]; then
  echo "WARNING  no shared skills found in $here/skills" >&2
else
  for entry in "${skill_entries[@]}"; do
    source_dir="${entry%/SKILL.md}"
    for root in "$HOME/.agents/skills" "$HOME/.claude/skills"; do
      check_or_link "$root/${source_dir##*/}" "$source_dir"
    done
  done
fi

exit "$status"
```

After running `sync.sh`, verify discovery in a fresh session of each harness by asking it to state one real invariant from your policy and the exact file that owns it.

---

## 4. What belongs in `GLOBAL.md`

Keep `GLOBAL.md` short enough to stay sharp in every session. For every line, ask: **which real failure would come back if you deleted this rule?** If you cannot name one, cut it.

### Core rules that survived real multi-agent work

- **Inspect live state first.** Read `git status`, current code, active docs, and affected callers before planning. Verify product-to-repo ownership before touching sibling repositories.
- **Finish the actual request.** Reconcile against the original prompt before calling done. Every requirement is verified, explicitly waived, or blocked with evidence. Never paper over missing scope with a cosmetic warning.
- **Boring primitives and standard names.** Use industry terms (`outbox`, `lease`, `change notification`). Adding a compensating polling cron is a design smell; fix the absorbed event or idempotency bug first.
- **Single verification boundary.** Run one clean verification pass scoped to the diff at the integration boundary. Never duplicate full test suites across child and parent. Distinguish cached from fresh runs, sampled from exhaustive checks, and verify external side effects with downstream receipts.
- **Tie proof to the shipped commit.** Before merging or releasing, compare live `HEAD` and base against the verified revisions. If either moved, inspect intervening commits and rerun only affected checks. Pin the verified SHA on merge.
- **Measure correctness and performance.** Support claims with real denominators, timings, query counts, and before/after profiles. Audit diffs for over-fetching, hot-path latency, unnecessary renders, and continuously repainting CSS animations.
- **Verify UI changes visually.** Render changed screens in a real browser at desktop and mobile (390px) widths before reporting done. Capture before/after screenshots or a short end-to-end recording for PR proof.
- **Safe shell and explicit cleanup.** Prove variable paths are set and scoped under the expected parent before `cp`, `mv`, or `rm`. Stage explicit paths only (never `git add -A` in a dirty tree). Record IDs for temporary worktrees, dev servers, port forwards, grants, and previews, and clean them up by recorded ID before handback. Recheck a PID's command before terminating it.
- **Check the audience before external shares.** Strip secrets, internal identifiers, unrelated browser tabs, and customer data before publishing any PR, screenshot, or doc.
- **Never schedule standing paid runs unasked.** Completing a task never implies permission to register a recurring cron or spawn extra autonomous follow-ups.
- **Scope exclusion block.** If you consult or maintain multiple orgs, put an explicit top-level `DO NOT TOUCH` block in `GLOBAL.md` naming former clients, retired orgs, and archived cloud projects so fleet-wide sweeps exclude them before acting.

---

## 5. Domain-driven `docs/` inside every repository

Inspired by how [T3 Code](https://github.com/pingdotgg/t3code) organizes its own repository docs, separate live invariants from historical noise:

```text
<repo>/
├── AGENTS.md                 # authoritative repo instructions (hand-owned, concise)
├── CLAUDE.md -> AGENTS.md    # symlink so Claude Code and Codex never drift
└── docs/
    ├── README.md             # short index by audience and domain
    ├── internals/
    │   └── 00-glossary.md    # anchors domain terms to live code symbols
    ├── operations/           # concise dev, deploy, and rollback runbooks
    └── archive/              # closed specs, audits, dated handoffs (excluded from normal reads)
```

Three habits keep this layout healthy:

1. **Rewrite instead of appending.** When a rule changes, replace or delete the old text. Never append PR histories or enumerate file catalogs that agents can inspect directly.
2. **Never read `docs/archive/` during normal work** unless investigating historical rationale.
3. **Prune closed decisions and blockers.** Keep only active decisions and genuinely open blockers in live files; git history holds everything else.

---

## 6. Our nine local adaptations of `tstack`

Nine small, focused skills replace long repetitive prompts for delivery, review, and branch rescue. They start from Theo Browne's [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack) (MIT, which ships ten upstream skills including `babysit-pr`) and are adapted locally in our private `agent-policy` repo: we drop `babysit-pr` in favor of host PR watches, tighten `sol-loop` and `council` into bounded review loops with at most one delta recheck, make `catch-up` a strict 15-second live-state briefing, and require SHA-pinned merges on `full-send`.

This repository documents the contract for each workflow so you can scaffold and customize them in your own `agent-policy` repo (or adapt directly from upstream `tstack`) without an upstream installer mutating your rules during sync.

### Delivery workflows

| Skill | Trigger | What it enforces |
|---|---|---|
| **`file-pr`** | Open or update a PR | Checks existing open/closed PRs for the head and base before creating. Reviews the full three-dot diff. Runs cross-family review for substantial changes. Opens a ready PR with Conventional Commits title, problem statement, verification commands/results, and media proof attached via `gh pr create/edit --attach` (never committing media to git, never driving GitHub UI). Includes REST fallback when GraphQL quota is exhausted. |
| **`full-stop`** | Explicit "full stop" | Runs `file-pr` plus readiness checks (CI, human reviews, threads, clean mergeable state at verified SHA) and hands the open PR back for the operator to merge. |
| **`full-send`** | Explicit "full send" | Runs `file-pr` and readiness checks, reconfirms the verified head SHA immediately before merge, merges with `--match-head-commit "$sha"` (or host `expectedHeadSha`) preserving contributor credit, and reads back the resulting commit on the target base. Never uses admin bypass or unattended auto-merge. |

### Review workflows

| Skill | Trigger | What it enforces |
|---|---|---|
| **`council`** | Explicit "council" | Runs independent cross-family reviewers in parallel against a fixed snapshot (read-only, no edits, no duplicated gate runs). Demands concrete counterexamples, realistic impact, and smallest fixes. A demonstrated blocker outweighs a majority vote. Discloses missing providers or shared harnesses instead of silently swapping models. |
| **`sol-loop`** | Explicit "sol loop" | Bounded adversarial audit with at most one fresh delta recheck after fixes. Verifies every finding against code before acting, declines speculative churn, and stops after the recheck cap instead of chasing scores. |
| **`leaving-pr-comments`** | Authorized PR replies | Replies to review threads only when explicitly authorized, citing exact commits and verified fixes. |

### Continuation workflows

| Skill | Trigger | What it enforces |
|---|---|---|
| **`catch-up`** | Status briefing on prior work | Reconciles the original request against live checkout, uncommitted edits, current base, PR state, and CI. Returns a 15-second briefing leading with **continue** or **drop**, up to three real blockers, and one next decision. Read-only. |
| **`modernize`** | Refresh a stale PR or branch | Evaluates whether the goal still holds on the moved base, separates intentional behavior from obsolete workarounds, and rebases or merges cleanly before re-proving affected paths. |
| **`takeover`** | Rescue a teammate's or agent's branch | Owns the outcome while preserving human authorship and co-author trailers. Audits for competing sources of truth and drive-by churn, trims incidental changes, and proves each affected user path before handback. |

### Why explicit shipping modes matter

Separating `file-pr`, `full-stop`, and `full-send` removes ambiguity around merge authority:

- Opening a PR never grants permission to merge or post review comments.
- A narrower follow-up or a stop instruction immediately overrides `full-send`.
- Reading back the merged commit on the base branch catches queued or rejected merges that a fire-and-forget CLI call hides.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
