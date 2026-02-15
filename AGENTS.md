# AGENTS.md

## Project Scope
- Primary source of truth: `docs/spec.md`.
- This repository targets a reusable SaaS boilerplate:
- Frontend: Next.js App Router + React + TypeScript + Tailwind + shadcn/ui.
- Backend: Go 1.26.x + Gin BFF API.
- Integrations: Supabase Auth (backend-mediated), Paddle, Genkit/Gemini, PostHog.
- Canonical authenticated route is `/profile` (not `/secure`).

## Pre-Flight Checklist (Mandatory)
- [ ] RAG search complete via MCP Chroma with explicit keywords and follow-up queries.
- [ ] Authority order honored: RAG docs -> repo patterns -> local context -> general knowledge.
- [ ] Existing patterns reviewed (modules, error handling, testing conventions).
- [ ] Impact analysis completed (modules, data, risks, observability).
- [ ] Tests-first plan created (acceptance + integration + property tests).
- [ ] Output templates from this file are used.
- [ ] Security and performance budgets captured.
- [ ] Change record planned (`docs/DEVELOPMENT_STATUS.md`, optional ADR).

## Authority And Tooling
1. Local RAG (Chroma MCP) is primary context.
2. Repo style authority is `CODE_STYLE.md` or `docs/CODE_STYLE.md` when present.
3. Fallback to general knowledge only when local evidence is insufficient.
4. Respect `NO_WEB` when set; prefer local RAG and repository evidence.

## RAG Autopilot (Run First)
1. Discover/access Chroma MCP and select project collection.
2. Generate 2-4 concise queries from task intent, module names, and feature keywords.
3. Query with focused `top_k`; run a second pass if results are weak or conflicting.
4. Build an evidence bundle with citations `[RAG:<doc_id>|<score>]` and short quotes.
5. Map findings into constraints and implementation choices before coding.

### Re-Run Triggers
- New feature area or materially changed scope.
- Significant new diffs/modules.
- Retrieval returns fewer than 3 useful hits.
- Context drift or long-running work sessions.

## Chroma Persistence Rules
- Project collection name: `rag-saas-boilerplate-nextjs`.
- Store only durable, non-sensitive artifacts (decisions, runbooks, API contracts, short summaries).
- Never store secrets, tokens, or PII.
- Include metadata: `source`, `tags`, `date`, `author`, `topic`, `origin`.
- Keep entries concise (target <=2KB).

## Expected Repository Shape (Spec-Driven)
- `frontend/` Next.js app with App Router pages:
- `src/app/layout.tsx`, `page.tsx`, `pricing/page.tsx`, `login/page.tsx`, `signup/page.tsx`, `profile/page.tsx`.
- `backend/` Go API:
- `cmd/api/main.go`, `internal/*`, `db/migrations`, `db/queries`, embedded migrations.
- Root orchestration:
- `docker-compose.yaml`.
- Container files:
- `backend/Dockerfile`, `backend/Dockerfile.dev`, `frontend/Dockerfile`.

## Coding And Testing Conventions
- Scan `CODE_STYLE.md` at task start; if absent, follow existing repo patterns and Go/TypeScript idioms.
- Prefer early returns and explicit error handling.
- Wrap Go errors with `%w`.
- Keep HTTP handlers thin; business logic in domain services.
- Use table-driven tests where appropriate.

### Tests-First Requirement
- Acceptance tests: auth/public routes, profile access, pricing/checkout, feature-flag runtime behavior.
- Integration tests: backend handlers, CSRF/auth cookies, billing webhooks/idempotency, AI flow validation/streaming.
- Property/invariant tests: CSRF token properties, auth error parsing, plan mapping determinism.

### Required Quality Gates
- Backend: `go test ./...`
- Backend lint: `golangci-lint run`
- Frontend: `pnpm lint`
- Frontend: `pnpm typecheck`

## Security, Performance, Observability
- Validate all boundary inputs; never log secrets or credentials.
- Enforce cookie auth + CSRF + same-origin protections.
- Verify Paddle webhook signatures and idempotency.
- Performance budgets from spec:
- `/` and `/pricing` render p95 < 2.0s
- `/api/v1/healthz` p95 < 150ms
- `/api/v1/me` p95 < 300ms
- `/api/v1/billing/checkout` p95 < 800ms (excluding Paddle popup)
- AI timeouts: 60s non-stream, 120s stream
- Required backend logs include `request_id`, method, path, status, latency_ms, and `user_id` when available.

## Dependency Policy
- Do not add dependencies unless explicitly requested or justified with an RFC mini-section:
- Problem
- Options
- Trade-offs
- Risk and rollback

## Output Templates

### Requirements
- Goal
- In scope / out of scope
- Constraints from spec and RAG citations

```json
{ "stage": "requirements", "notes": [], "rag_ids": [] }
```

### Design
- Proposed approach
- Data/API impact
- Risks and mitigations
- Deviations (if any)

```json
{ "stage": "design", "risks": [], "deviations": [] }
```

### Test Plan
- Acceptance tests
- Integration tests
- Property tests
- Verification commands

```json
{ "stage": "test_plan", "commands": [], "coverage_focus": [] }
```

### RAG Findings Hook
- Include a `RAG Findings` subsection with 3-7 bullets.

```json
{ "stage": "rag", "queries": [], "top_ids": [], "notes": [] }
```

### Persistence Hook (when used)
```json
{ "stage": "persist", "collection": "", "ids": [], "tags": [], "topic": "" }
```

## Commit Policy (Conventional Commits)
- Use Conventional Commits v1.0.0 types:
- `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`
- Subject line <= 50 chars, imperative mood.
- Include body sections:
- `[WHY]`, `[WHAT]`, `[HOW]`, `[TEST]`, `[RISK]`, `[RAG]`
- Breaking changes require `!` in header plus `BREAKING CHANGE:` footer.

## Stop/Resume Gates
- For scoped implementation tasks, stop after:
1. Requirements
2. Design
3. Test Plan
- Continue after explicit `CONTINUE`.

## Change Record
- Record meaningful work in `docs/DEVELOPMENT_STATUS.md` with date, summary, validation, and risks.
