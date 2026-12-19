# Reference Stack for Production AI Web Apps (December 2026)

> **Grounded default, open to ADRs.** Version lines below reflect the November 2026 `npm view` verification pass with December 2026 architecture updates (TanStack Start, Convex, ArkType, React Aria, GPU-safe UI craft). Re-verify exact package versions against official release notes before pinning.

## The stack at a glance

| Layer | Choice | Line | Rationale |
|---|---|---|---|
| App framework | **Next.js App Router** or **TanStack Start** | Next 16.4.x / TanStack Start | Next.js uses `proxy.ts` (Node runtime default) and opt-in React Compiler (`reactCompiler: true`). TanStack Start gives full-stack TypeScript routing with tighter Vite/React ergonomics. |
| UI runtime | **React + React DOM** | 19.3.x | Server/client components, `useActionState`, `use()`. |
| Package manager | **pnpm** | 12.x | `minimumReleaseAge` defaults to 1440 min (24h supply-chain guard). Keep it enabled. |
| Node runtime | **Node 26 LTS** | 26.x (Active LTS) | Node 24 is in maintenance (EOL 2028-04-30); Node 20 is EOL. Pin local and CI to the same major. |
| Language | **TypeScript (strict)** | 6.0.x / 7.x | Strict mode everywhere; `any` banned; let inferred types flow from parsed boundaries. Move to TS 7 (native Go port) once lint, test, and framework plugins support it. |
| Lint | **ESLint** + `eslint-config-next` | 10.x | Flat config default. ESLint 9 reached EOL 2026-08-06. |
| Validation | **Zod** or **ArkType** | Zod 4.x | Parse untrusted boundaries once at the edges and trust internally. Reach for ArkType on hot paths where validation latency shows up in profiles. |
| Styling | **Tailwind CSS** | 4.3.x | CSS-first config (`@theme inline`, `@source`), closed design tokens enforced by construction rather than regex lint scripts. |
| UI and motion | **React Aria + shadcn/ui + Motion** | Motion 14.x | Package closed component exports (`cva` + `tailwind-merge`). Avoid continuously repainting CSS animations (pulse, shimmer, blur, infinite spinners) that peg the GPU on high-refresh displays. |
| Server cache | **TanStack Query** | 5.x | Sole authoritative client cache for server state. |
| Client store | **Zustand** | 5.x | Transient UI state only. Never duplicate server state into Zustand. |
| Forms | **react-hook-form** + Standard Schema resolvers | RHF 7.x | Integrates Zod 4 and ArkType identically. |
| Multi-provider AI SDK | **Vercel AI SDK** (`ai`) | 7.x | Node 22+, ESM-only. v7 uses `instructions`, `onEnd`, `toolApproval`, `isStepCount`, and explicit `stopWhen` ([v7 migration guide](https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0)). |
| Direct provider | **OpenAI Responses API** + Structured Outputs | `openai-node` 7.x | Schema-first strict mode; strip unsupported JSON-Schema keywords. |
| Database | **Supabase Postgres** or **Convex** | Postgres 17.x | Supabase Postgres gives SQL + RLS backstop + Auth + Storage. Convex gives reactive end-to-end TypeScript queries and mutations without hand-rolled cache invalidation. |
| ORM and migrations | **Drizzle** + hand-authored SQL | Drizzle 0.45.x | Repository-contained data access; hand-authored expand-migrate-contract SQL with a committed journal. |
| Background work | **Inngest** (or platform durable runner) | Inngest 4.x | Durable, bounded, resumable, tenant-fair (`concurrency.key`) with explicit ledger-backed repair paths. |
| Auth | **Better Auth** or managed auth | Better Auth 1.x | Check authorization inside every route handler and Server Function, never solely in `proxy.ts` ([Next.js proxy docs](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#execution-order)). |
| Hosting | **Vercel** + container runtime for long-lived services | current | Preview-per-PR for web; keep standing paid compute off until real traffic earns it. |
| Observability | **OpenTelemetry** (`@vercel/otel` + `@ai-sdk/otel`) | current | Structured, correlated spans across consequential flows, incapable of leaking secrets. |
| Media and web data | **fal.ai** / **Tavily** | current | Keep provider model IDs in config rather than hardcoded strings; redact and bound retention of provider evidence. |
| Testing | **Vitest** + Playwright | Vitest 5.x | Focused tests guarding real invariants and tricky failure modes; real browser QA at desktop and 390px mobile widths. |
| CI | **GitHub Actions** | current | Enforce types, lint, schema boundaries, and focused tests in CI. |

## Agent SDK selection

| SDK | Pick it for | Trade-off |
|---|---|---|
| **Vercel AI SDK** | Provider-agnostic web apps, streaming UIs, multi-provider routing | Best default for web products. |
| **Claude Agent SDK** (`@anthropic-ai/claude-agent-sdk`) | Long-running agents built directly on Claude Code's tool/permission/hook runtime ([overview](https://code.claude.com/docs/en/agent-sdk/overview)) | Single-vendor (Claude). |
| **Google ADK** | Products standardized on Google Cloud deployment and managed services | Tied closely to GCP ecosystem. |

## Standing watch-list

- **Node 24 to 26 LTS:** use 26 LTS for new work; migrate 24 services before EOL (2028-04-30). Anything on 20 or 25 is past EOL.
- **ESLint 9 to 10:** ESLint 9 is past EOL (2026-08-06).
- **TypeScript 6.0 to 7:** adopt TS 7 once your full lint and framework toolchain supports the native compiler.
- **AI SDK 6 to 7:** migrate renamed options (`system` to `instructions`, `onFinish` to `onEnd`) while diffs are small.
- **Re-verify before pinning:** run `npm view <pkg> version` and check official changelogs before locking any new project.

---

*In produzione, non in slide. · by yempik. · maintained by Simone Bova*
