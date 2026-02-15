# SaaS Boilerplate Application Specification (Next.js Frontend)

## 1. Document Purpose
This specification defines the functional, architectural, data, security, observability, and testing requirements for building a reusable SaaS boilerplate application using:
- Frontend: Next.js (App Router) + React + TypeScript + Tailwind + shadcn/ui
- Backend: Go + Gin (BFF API)
- Auth: Supabase Auth (backend-mediated only)
- Billing: Paddle (backend API + webhook, Paddle.js in frontend)
- AI: Genkit + Google Gemini models
- Analytics: PostHog
- Feature controls: Auth, Billing, and PostHog toggleable via environment flags

This spec is intentionally UX-functional (behavior, flows, states) and does not prescribe a strict visual design system beyond layout/functionality requirements.

## 2. High-Level Product Description
Build a production-ready SaaS boilerplate app that can be copied and used as the baseline for future products. The template must provide a complete vertical slice of common SaaS needs:
- Public marketing pages
- Authentication and protected account area
- Subscription billing
- AI capability hooks
- Analytics and observability
- Security baseline (cookie auth + CSRF + BFF boundary)

The deliverable is not a one-off product; it is a repeatable starter foundation intended to accelerate new project creation.

## 3. Product Scope
### In Scope
- Public marketing shell (`/`, `/pricing`)
- Authentication flows (`/login`, `/signup`, `/api/v1/auth/*`)
- Authenticated account page
- Billing plans + checkout trigger
- AI generation API (sync + SSE streaming) with entitlement gating
- Paddle webhook ingestion and subscription sync
- CSRF + cookie-based session model
- Request-level observability and frontend analytics

### Authenticated Route Requirement
- The canonical authenticated user page is `/profile`.
- Navigation and post-auth redirects must target `/profile`.
- `/secure` is not a canonical route in this specification.
- Optional backward-compatibility strategy: add a permanent redirect from `/secure` to `/profile`.

### Feature Toggle Requirement
- Auth, Billing, and PostHog must each be independently enableable/disableable via environment configuration.
- Default mode: enabled (`true`) for all three features.
- Backend is the source of truth when frontend and backend flags diverge.
- Frontend must handle `feature_disabled` API responses gracefully (no crashes, clear fallback UX).

## 4. Core Architecture
### BFF Boundary (Non-Negotiable)
- Frontend can call only same-origin backend API endpoints under `/api/v1/...`.
- Frontend must not call Supabase REST/Auth endpoints directly.
- Frontend must not call Paddle Billing APIs directly.
- Backend is the only layer allowed to call Supabase, Paddle API, Genkit providers, and database.

### Runtime Components
- `frontend` service (Next.js App Router)
- `backend` service (Go Gin API, migrations on startup)
- Postgres (via `DATABASE_URL`; Supabase local/cloud)
- Optional Supabase local stack (compose profile)

### Toolchain Standardization
- Backend Go toolchain is standardized on **Go 1.26.x**.
- `go.mod` must declare `go 1.26` (or `1.26.x` patch-level equivalent).
- CI, local development, and container builds must all use Go 1.26 to avoid version drift.

### Frontend-to-Backend Transport
- Next.js rewrite must proxy `/api/:path*` -> `${BACKEND_API_URL}/api/:path*`.
- Requests use `credentials: include` to transmit auth cookies.

### Containerization and Compose Requirements
- The project specification must include container definitions as first-class deliverables.
- Required container files:
- `backend/Dockerfile` (production image build)
- `backend/Dockerfile.dev` (developer workflow, including Genkit tooling if used)
- `frontend/Dockerfile` (frontend runtime image)
- Required orchestration file:
- `docker-compose.yaml` at repository root
- `docker-compose.yaml` minimum services:
- `backend`
- `frontend`
- Compose contract:
- frontend depends on backend
- ports exposed for local use
- service-level env configuration via env files or explicit variables
- feature flags for Auth/Billing/PostHog must be passable through compose configuration
- Backend production Dockerfile requirement:
- multi-stage build
- build stage pinned to Go 1.26 image family
- minimal runtime image (distroless/alpine acceptable) with non-root runtime

## 5. Functional Requirements (User Journeys)
### Anonymous User
1. Can open `/` and `/pricing`.
2. Can open `/login` and `/signup`.
3. Can view billing plans.
4. Cannot access `/profile`; must be redirected to login with a `next` parameter.

### Signup and Login
1. User submits email/password.
2. Backend sets `aa_access` and `aa_refresh` HttpOnly cookies and rotates CSRF token.
3. Frontend refreshes auth state via `/api/v1/me`.
4. User is redirected to `next` route or `/profile` by default.
5. User-visible errors must show backend-provided message text.

### Authenticated Session
1. Header/user menu reflects authenticated state.
2. `/profile` displays:
- User email
- User ID
- Entitlement plan and status
- Security/BFF notes
- Refresh action for entitlement reload
3. Logout clears auth cookies and returns user to public state.

### Pricing + Checkout
1. Pricing page fetches plan catalog from backend.
2. Free plan CTA routes to signup.
3. Paid plan CTA calls `/api/v1/billing/checkout`.
4. Backend returns `transactionId`.
5. Frontend opens Paddle.js checkout using that `transactionId`.

### AI API
- API supports:
- Blocking generation (`POST /api/v1/flows/generate`)
- Streaming generation (`POST /api/v1/flows/generate/stream`, SSE)
- `thinking` tier is only allowed for active `pro`/`team` subscriptions.

### Feature-Flagged Runtime Modes
1. Auth disabled mode:
- Auth UI (login/signup/profile account actions) is hidden or replaced with neutral messaging.
- Frontend auth bootstrap should be skipped.
- Backend auth endpoints and `/api/v1/me` return `501` with error code `feature_disabled`.
2. Billing disabled mode:
- Pricing page remains accessible.
- Paid checkout actions are hidden/disabled.
- Backend returns free/non-billable plan set from `/api/v1/billing/plans`.
- `/api/v1/billing/checkout` and `/api/v1/webhooks/paddle` return `501` with `feature_disabled`.
3. PostHog disabled mode:
- No analytics SDK initialization, identify, or capture calls.
- Missing PostHog env vars must not fail app startup when PostHog is disabled.

## 6. UX Specification (Functionality-First)
### Global Layout
- Persistent header and footer on all pages.
- Header includes:
- Brand/home link
- Primary nav links (`Home`, `Pricing`, `Profile`)
- Theme toggle
- User card/menu
- Main content container is responsive with desktop max width.

### User Card Behavior
- `loading`: avatar skeleton
- `unauthenticated`: show `Log in` + `Sign up`
- `authenticated`: avatar dropdown with account actions
- Dropdown must not include dead links. If `/settings` is not implemented, remove link or add placeholder page.

### Required Pages
- `/`: marketing overview, stack highlights, health card calling `/api/v1/healthz`
- `/pricing`: plans, checkout actions, error/retry states
- `/login`: form + error states
- `/signup`: form + password strength indicator + error states
- `/profile`: replaces `/secure`; includes account + entitlement/security sections

### Loading/Error UX
- Each async page must define:
- Loading placeholders/skeletons
- Recoverable error messaging
- Retry action where feasible

## 7. Next.js Frontend Technical Specification
### Required Structure
- `src/app/layout.tsx` root layout with providers and metadata
- `src/app/page.tsx` home
- `src/app/pricing/page.tsx`
- `src/app/login/page.tsx`
- `src/app/signup/page.tsx`
- `src/app/profile/page.tsx` (new canonical page)
- Optional: `src/app/secure/page.tsx` redirect-only compatibility route

### Client State
- Auth context/provider owns:
- `status`: `loading|authenticated|unauthenticated|error`
- `user`
- `entitlements`
- `refresh()` and `logout()`
- Initial auth hydration from `/api/v1/me` on app load.

### API Client Rules
- Shared `request()` helper:
- `credentials: include`
- Parse backend envelope `{data,error,requestId}`
- Throw error when `response.ok` is false or `data` missing
- CSRF helper reads `aa_csrf` cookie and injects `X-CSRF-Token` for mutating calls.

### Analytics
- Initialize PostHog only when key exists.
- Capture page views manually on route changes.
- Identify authenticated users with `id`, `email`, `plan`, `plan_status`.
- Capture pricing CTA click event with selected plan.

### Feature Flag Wiring (Frontend)
- `NEXT_PUBLIC_FEATURE_AUTH_ENABLED` gates auth provider bootstrap and auth UI/routes.
- `NEXT_PUBLIC_FEATURE_BILLING_ENABLED` gates paid-plan checkout UI and billing actions.
- `NEXT_PUBLIC_FEATURE_POSTHOG_ENABLED` gates PostHog provider initialization and event capture.
- Frontend should treat unset toggle vars as `true` unless explicitly set to `false`.

## 8. Backend Architecture and API Specification (Go/Gin)
### Backend Architecture Blueprint
- Language/runtime: Go 1.26.x (standardized).
- HTTP framework: Gin.
- Logging: standard library `log/slog` with JSON handler as default logger.
- Data access: Postgres via `pgx/v5` + `sqlc` generated query layer.
- Schema migration: Goose migrations embedded into the binary.
- Pattern: BFF API with clear separation between transport, domain services, and persistence.
- Feature gating: env-driven runtime toggles for auth and billing modules.

### Canonical Backend Package Structure
- `backend/cmd/api/main.go`:
- process entrypoint, dependency wiring, startup/shutdown lifecycle
- `backend/internal/config`:
- environment loading (`godotenv` + env parsing), typed config, validation inputs
- `backend/internal/database`:
- DB pool creation, migration DB connection, goose migration execution
- `backend/internal/http/router`:
- route registration, middleware stack, dependency injection into handlers
- `backend/internal/http/handlers`:
- HTTP transport handlers for auth, me, billing, webhooks, AI flows
- `backend/internal/http/middleware`:
- auth gate, CSRF enforcement, request/context controls
- `backend/internal/http/cookies`:
- cookie creation/rotation/clearing for auth + CSRF
- `backend/internal/http/response`:
- response envelope, request-id/user-id helpers
- `backend/internal/auth`:
- Supabase auth client abstraction and error normalization
- `backend/internal/billing`:
- plan catalog, Paddle integration, checkout service, webhook processor
- `backend/internal/ai`:
- Genkit client, provider registry, flow registry and implementations
- `backend/internal/data`:
- `sqlc` generated query interfaces and models
- `backend/db/migrations`:
- goose migration SQL files
- `backend/db/queries`:
- SQL files used as `sqlc` source of truth
- `backend/db/embed.go`:
- compile-time embedding of migration files

### Startup and Dependency Lifecycle
1. Create JSON `slog` logger and set as default.
2. Load environment configuration.
3. Validate backend config conditionally:
- always-required core config
- Supabase config only when auth feature is enabled
- Paddle/price config only when billing feature is enabled
4. Build billing catalog (`free`, `pro`, `team`) from env.
5. Run DB migrations before serving traffic.
6. Open application DB pool (`pgxpool`).
7. Build dependency graph:
- auth client
- cookie config
- billing service + webhook processor + verifier
- AI client + flow registry
8. Build Gin router with middleware and handlers.
9. Start HTTP server with graceful shutdown on SIGINT/SIGTERM.

### Logging and Observability Contract (`slog`)
- Global logger uses structured JSON output.
- Each request log includes:
- `request_id`
- `method`
- `path`
- `status`
- `latency_ms`
- Include `user_id` when available in context.
- Panic recovery must log structured error context and return a safe 500 envelope.
- AI flow failures and stream write failures must be logged with flow name + request id.

### Database and Migration Architecture
- Migrations are authored as goose SQL files under `backend/db/migrations`.
- Migration files are embedded in the API binary (`go:embed`) to support immutable deploy artifacts.
- On startup, backend runs goose `up` automatically before opening request traffic.
- Migration path uses dedicated SQL connection with statement cache disabled for compatibility.
- A bootstrap guard ensures the goose version table exists and is seeded safely.

### `sqlc` Data Access Layer
- Source inputs:
- schema: `backend/db/migrations/*.sql`
- queries: `backend/db/queries/*.sql`
- Generated package: `backend/internal/data`.
- Generated layer is the canonical typed access path for persistence operations.
- Domain services depend on store interfaces, which are backed by `sqlc` queries.
- When DB schema or query contracts change:
1. update migration SQL and/or query SQL
2. regenerate `sqlc` output
3. update service/handler code
4. update tests for new behavior

### Domain Service Boundaries
- Auth domain:
- wraps Supabase auth-go client; maps provider errors to stable application responses
- Billing domain:
- checkout orchestration, customer upsert, subscription state persistence, webhook idempotency
- propagate request id into Paddle transit/correlation fields when supported
- AI domain:
- provider/tier registry, request validation, streaming + non-streaming flow execution, entitlement gate
- HTTP handlers remain transport adapters and should not contain business logic beyond input validation and response mapping.

### Backend Feature Gates (Auth and Billing)
- `BACKEND_FEATURE_AUTH_ENABLED=false`:
- Skip Supabase client requirement/initialization.
- Auth middleware bypasses access-token enforcement for non-auth features.
- `/api/v1/auth/*` and `/api/v1/me` return `501 feature_disabled`.
- `BACKEND_FEATURE_BILLING_ENABLED=false`:
- Skip Paddle client + webhook verifier requirement/initialization.
- `/api/v1/billing/plans` returns free/non-billable plans only.
- `/api/v1/billing/checkout` and `/api/v1/webhooks/paddle` return `501 feature_disabled`.
- If billing is disabled, entitlement checks for paid AI tiers must fail closed (deny paid tiers unless explicitly overridden by a dedicated policy).

### Middleware Chain
For `/api/v1`:
1. Request ID middleware (`X-Request-Id` propagate/generate)
2. Logging middleware
3. Recovery middleware
4. Ensure CSRF cookie
5. Require auth (allowlist exceptions)
6. Require CSRF on mutating methods

`/api/v1/webhooks/*` is mounted outside auth/CSRF middleware.

### API Envelope
All JSON responses use:
```json
{
  "data": {},
  "error": { "code": "", "message": "", "details": "" },
  "requestId": "..."
}
```

### Endpoint Contracts
| Method | Path | Auth Required | CSRF Required | Description |
|---|---|---:|---:|---|
| GET | `/api/v1/healthz` | No | No | Health check (`{ok:true}`) |
| GET | `/api/v1/version` | No | No | Version payload |
| POST | `/api/v1/auth/signup` | No | Yes | Signup, set auth cookies |
| POST | `/api/v1/auth/login` | No | Yes | Login, set auth cookies |
| POST | `/api/v1/auth/refresh` | No | Yes | Refresh access token |
| POST | `/api/v1/auth/logout` | No | Yes | Clear auth cookies |
| GET | `/api/v1/me` | Yes | No | User + entitlements |
| GET | `/api/v1/billing/plans` | No | No | Plan catalog |
| POST | `/api/v1/billing/checkout` | Yes | Yes | Create Paddle transaction |
| POST | `/api/v1/flows/generate` | Yes | Yes | AI generate (JSON) |
| POST | `/api/v1/flows/generate/stream` | Yes | Yes | AI generate stream (SSE) |
| POST | `/api/v1/webhooks/paddle` | No | No | Paddle webhook receiver |

### Endpoint Feature Gating Rules
- `/api/v1/auth/*` and `/api/v1/me` require `BACKEND_FEATURE_AUTH_ENABLED=true`.
- `/api/v1/billing/checkout` and `/api/v1/webhooks/paddle` require `BACKEND_FEATURE_BILLING_ENABLED=true`.
- `/api/v1/billing/plans` must remain available even when billing is disabled, returning non-billable plan data.
- Disabled gated endpoints must respond with:
```json
{
  "error": {
    "code": "feature_disabled",
    "message": "feature disabled"
  }
}
```
with HTTP `501`.

### Auth Cookies
- `aa_access` (HttpOnly)
- `aa_refresh` (HttpOnly)
- `aa_csrf` (readable by client JS)
- Default cookie policy:
- `SameSite=Lax`
- `Path=/`
- `Secure=true` in production

### CSRF/Origin Validation
For `POST|PUT|PATCH|DELETE`:
- Require valid `Origin` or `Referer` against:
- explicit `ALLOWED_ORIGINS`, or
- same-origin fallback
- Require `X-Csrf-Token` header matching `aa_csrf` cookie value.

## 9. Billing Domain and Data Model
### Plans
- Catalog plan IDs:
- `free` (no checkout)
- `pro`
- `team`
- `pro` and `team` map to Paddle price IDs from env vars.

### Database Tables
- `billing_customers`
- `supabase_user_id` (PK)
- `paddle_customer_id` (unique)
- `billing_subscriptions`
- `supabase_user_id` (unique)
- `plan_id`
- `status`
- `current_period_end`
- `paddle_subscription_id` (unique)
- `billing_webhook_events`
- `paddle_event_id` (PK) for idempotency

### Webhook Processing Rules
- Verify Paddle signature.
- Parse event metadata.
- Insert event ID into `billing_webhook_events`; if duplicate, skip processing.
- On subscription lifecycle events, upsert `billing_subscriptions` by mapped customer.

## 10. AI Domain Specification
### Supported Request Shape
```json
{
  "provider": "google",
  "tier": "fast|default|thinking",
  "prompt": "...",
  "system": "optional",
  "temperature": 0.0,
  "maxTokens": 1024,
  "topP": 0.95
}
```

### Validation Rules
- Required: `provider`, `tier`, `prompt`
- `temperature`: 0..2
- `topP`: 0..1
- `maxTokens`: >0

### Entitlement Rule
- `thinking` tier requires user subscription:
- `status = active`
- `planId in {pro, team}`

## 11. Security Requirements
- No secrets in repo; `.env.example` placeholders only.
- Never expose backend/provider secrets to client bundle.
- Access and refresh tokens remain HttpOnly cookies.
- Validate all request payloads.
- Enforce signature verification for Paddle webhooks.
- Maintain strict same-origin + CSRF protections.
- Do not log passwords, access tokens, refresh tokens, or API keys.

## 12. Performance Budgets
- Frontend initial route render (`/`, `/pricing`) p95 < 2.0s on local broadband.
- API health endpoint p95 < 150ms.
- `/api/v1/me` p95 < 300ms under normal load.
- Checkout API p95 < 800ms excluding Paddle popup completion.
- AI non-streaming timeout: 60s; streaming timeout: 120s.
- Avoid unnecessary client bundle growth; keep heavy logic server-side.

## 13. Observability Requirements
- Backend structured request logs include:
- `request_id`, method, path, status, latency_ms
- include `user_id` when available
- Error logs for panics and AI flow failures.
- Frontend analytics:
- pageview events
- identity after auth
- pricing CTA events
- User-visible request IDs for support/debug where available.

## 14. Configuration and Environment
### Backend Core Required (Always)
- `PORT`
- `APP_ENV`
- `ALLOWED_ORIGINS`
- `DATABASE_URL`
- `GEMINI_API_KEY`

### Backend Feature Flags
- `BACKEND_FEATURE_AUTH_ENABLED` (`true|false`, default `true`)
- `BACKEND_FEATURE_BILLING_ENABLED` (`true|false`, default `true`)

### Backend Conditional Requirements
- If `BACKEND_FEATURE_AUTH_ENABLED=true`:
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- If `BACKEND_FEATURE_BILLING_ENABLED=true`:
- `PADDLE_API_KEY`
- `PADDLE_ENV`
- `PADDLE_WEBHOOK_SECRET_KEY`
- `PADDLE_PRICE_ID_PRO`
- `PADDLE_PRICE_ID_TEAM`

### Frontend Core Required
- `PORT`
- `BACKEND_API_URL`

### Frontend Feature Flags
- `NEXT_PUBLIC_FEATURE_AUTH_ENABLED` (`true|false`, default `true`)
- `NEXT_PUBLIC_FEATURE_BILLING_ENABLED` (`true|false`, default `true`)
- `NEXT_PUBLIC_FEATURE_POSTHOG_ENABLED` (`true|false`, default `true`)

### Frontend Conditional Requirements
- If `NEXT_PUBLIC_FEATURE_POSTHOG_ENABLED=true`:
- `NEXT_PUBLIC_POSTHOG_KEY`
- `NEXT_PUBLIC_POSTHOG_HOST`
- If `NEXT_PUBLIC_FEATURE_BILLING_ENABLED=true`:
- `NEXT_PUBLIC_PADDLE_CLIENT_TOKEN`
- `NEXT_PUBLIC_PADDLE_ENV`

## 15. Testing Strategy (Tests-First)
### Acceptance Tests
- Anonymous user:
- Can open `/`, `/pricing`, `/login`, `/signup`
- Cannot access `/profile`
- Auth flow:
- Signup/login redirects to `/profile`
- Logout returns to unauthenticated state
- Profile:
- Displays user and entitlement data from `/api/v1/me`
- Billing:
- Plans render from API
- Paid plan triggers checkout transaction creation
- Feature-flag modes:
- Auth disabled mode hides/bypasses auth UX and returns `feature_disabled` on auth endpoints
- Billing disabled mode disables checkout and returns non-billable plans
- PostHog disabled mode emits no analytics calls

### Integration Tests
- Backend handler tests for:
- auth cookie behavior and error mapping
- CSRF enforcement
- billing checkout path
- webhook signature + idempotency
- AI flow validation/status mapping + streaming behavior
- Database integration tests for migrations and query correctness.

### Property/Invariant Tests
- CSRF token generation format and uniqueness invariants.
- Auth error parsing invariants (status/body extraction).
- Plan mapping invariants (price ID -> plan ID deterministic mapping).

### Required Quality Gates
- Backend: `go test ./...`
- Backend lint: `golangci-lint run` (using project config path when defined)
- Frontend: `pnpm lint`
- Frontend: `pnpm typecheck`

### Backend Architecture Verification Checklist
- Confirm startup applies migrations before serving requests.
- Confirm `sqlc` generated code is in sync with query/migration source files.
- Confirm request logs emit required `slog` fields and request-id propagation.
- Confirm middleware order matches specification (auth/CSRF behavior).
- Confirm env feature flags correctly gate auth, billing, and analytics behavior.

## 16. Rebuild Delivery Checklist
1. `/profile` implemented and fully replaces `/secure`.
2. All redirects, nav links, and user-menu account links are valid.
3. API contracts and envelope match backend specification.
4. Billing checkout flow works with Paddle sandbox.
5. Webhooks verified and idempotent.
6. AI flow endpoints function with entitlement gating.
7. Security requirements (cookie/CSRF/origin) enforced.
8. Required tests and lint/type checks pass.
