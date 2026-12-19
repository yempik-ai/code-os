---
description: >-
  Turn a short project brief into a grounded stack, architecture, and
  tool-orchestration brief anchored in modules/tech-references/.
argument-hint: "[short brief: what you are building, constraints, scale, team]"
---

# /code-os:stack

Turn a short project brief into an executable architectural brief grounded in `modules/tech-references/`.

**Canonical references** (if running inside a local checkout of `yempik-ai/code-os`, read these directly; otherwise fetch from GitHub):
- [modules/tech-references/index.md](https://github.com/yempik-ai/code-os/blob/main/modules/tech-references/index.md)
- [modules/tech-references/reference-stack.md](https://github.com/yempik-ai/code-os/blob/main/modules/tech-references/reference-stack.md)
- [modules/tech-references/tool-orchestration-best-practices-and-resources.md](https://github.com/yempik-ai/code-os/blob/main/modules/tech-references/tool-orchestration-best-practices-and-resources.md)
- [modules/tech-references/patterns/README.md](https://github.com/yempik-ai/code-os/blob/main/modules/tech-references/patterns/README.md)

If `$ARGUMENTS` contains a brief, start there. Otherwise collect what is being built, constraints, rough scale, and team size in one concise round.

## Steps

1. **Read the references first** (stack, tool orchestration, production patterns, and anti-patterns).
2. **Verify current versions.** Check official release notes or `npm view <pkg> version` before locking any dependency pin, and explicitly flag any line in `reference-stack.md` that has drifted.
3. **Produce `brief-<feature>.md`** matching the canonical five-section contract from `modules/tech-references/index.md`:
   - **Roadmap:** ordered delivery slices with concrete "done when" verification checks.
   - **Rationale:** justify every technical choice against a specific reference file and section (call out deviations and tool-orchestration choices explicitly).
   - **Stack:** layer-by-layer choice with verified version lines and anti-patterns to avoid (including avoiding compensating polling crons and boolean state soup).
   - **Risks:** concrete failure modes and mitigation steps.
   - **Open Decisions:** genuine product or architectural tradeoffs requiring operator input.
4. **Stop after saving `brief-<feature>.md`** and hand back to the operator unless they explicitly asked you to start implementation in the same request.

## Grounding discipline

- Anchor every non-trivial recommendation to a reference file and primary source.
- Separate peer-reviewed results, preprints, and vendor marketing explicitly.
- Keep speculative layers (custom memory engines, extra MCPs, standing paid compute) out of Day 1.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
