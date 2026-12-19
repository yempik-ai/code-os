# Tech References

Grounded engineering references for building production AI and agentic web applications. Every recommendation carries a version line or named source, and every snapshot is dated so you can verify drift before pinning.

## What is in here

| File | What it covers | Use it when |
|---|---|---|
| [`reference-stack.md`](reference-stack.md) | Layer-by-layer default stack for TypeScript AI web apps (framework, runtime, UI/motion, state, AI SDK, database, background jobs, testing, observability) with rationale and dated version lines (December 2026 refresh). | Starting a new product or auditing an existing stack. |
| [`tool-orchestration-best-practices-and-resources.md`](tool-orchestration-best-practices-and-resources.md) | Cited compendium on in-product agent tool design, provider tool-calling behavior, MCP patterns, failure modes, and evaluation (compiled June 2026, re-verified November 2026). For orchestrating your own dev workflow across coding harnesses, see [`../multi-model-orchestration/`](../multi-model-orchestration/index.md). | Designing how your application's agents call tools and coordinate work. |
| [`patterns/`](patterns/README.md) | Vendor-neutral production patterns and anti-patterns distilled from real production codebases. | Choosing durable architectural primitives and catching structural traps early. |

## The brief-driven planning loop

Point your coding agent at this folder to generate an executable architectural brief instead of reading every reference file manually:

```text
1. Open this folder alongside your product repository.
2. Ask the agent for a grounded roadmap using the prompt template below.
3. Require the agent to verify current docs and flag any outdated version pin.
4. Save the output as brief-<feature>.md inside the product repo.
5. Implement directly against the brief (or feed it to the heavy-tier harness loop).
```

### Copy-paste prompt template

```text
I need to build: <feature or goal, constraints, deadline>.

Ground your plan in modules/tech-references/ (reference-stack.md,
tool-orchestration-best-practices-and-resources.md, and patterns/):

1. Propose the recommended roadmap and justify every technical choice against a
   specific file and section here.
2. Propose a better or newer alternative explicitly whenever one fits better.
3. Verify current official docs and flag any outdated version pins, EOL runtimes,
   or deprecated patterns with the exact delta and source URL.
4. List key risks and open product or architectural decisions needing my input.

Output: a Markdown brief ready to save as brief-<feature>.md with sections
Roadmap, Rationale, Stack, Risks, and Open Decisions.
```

## Grounding rules for agents

- **Cite, do not install.** These are reference baselines, not setup specs.
- **Separate evidence tiers.** Keep peer-reviewed results, preprints, and vendor marketing labeled explicitly.
- **Re-verify before pinning.** Check official release notes and `npm view <pkg> version` before writing lockfile pins.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
