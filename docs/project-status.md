# Well Apps — Project Status

A living tracker of what's built and what's left to build. Organized into
three sections: Frontend, Backend, Infrastructure.

**Last reviewed:** 2026-05-29

Mark items with `[x]` when completed. Move items between Completed and TODO
as state changes. Add new items as scope evolves.

---

## Legend

- **P0** — Blocker / critical for launch
- **P1** — Required for production-grade
- **P2** — Nice-to-have / future
- **TD** — Tech debt

---

# Frontend

React 19 + TypeScript + Vite + TanStack Router + TanStack Query + Tailwind 4 + shadcn/ui

## Completed

### Architecture
- [x] File-based routing with TanStack Router v1.163
- [x] Protected routes via `beforeLoad` auth check (`/_layout`)
- [x] Auto-generated API client from OpenAPI (`sdk.gen.ts`, `types.gen.ts`)
- [x] Axios client with automatic JWT injection
- [x] TanStack Query for server state + mutations
- [x] Theme provider with localStorage persistence
- [x] Vite auto code-splitting via TanStack Router plugin

### Authentication
- [x] Login page (email + password)
- [x] Signup page (email, full_name, password validation)
- [x] Forgot password flow (`/recover-password`)
- [x] Reset password flow with token validation (`/reset-password`)
- [x] JWT stored in localStorage with auto-injection
- [x] 401/403 handler triggers logout + redirect
- [x] `useAuth` hook (login/signup/logout/currentUser)

### Pages & Features
- [x] Dashboard with user greeting
- [x] Items CRUD (list, add, edit, delete with modals)
- [x] Admin user management (list, add, edit, delete) — superuser-gated
- [x] Settings: profile edit (name + email)
- [x] Settings: password change
- [x] Settings: account deletion with confirmation
- [x] Sidebar with collapsible icon mode + theme switcher

### UI/UX
- [x] Dark/light/system theme switching
- [x] Toast notifications (Sonner)
- [x] Loading states on async ops (`LoadingButton`)
- [x] Form validation (Zod + React Hook Form)
- [x] Inline error messages
- [x] Empty states
- [x] Responsive sidebar with mobile trigger
- [x] 404 NotFound + ErrorBoundary

### Testing
- [x] Playwright E2E: login, signup, reset-password, items, admin, user-settings (994 lines, 6 files)

### Code Quality
- [x] Biome linter with strict rules
- [x] TypeScript strict mode
- [x] No outstanding TODO/FIXME comments

### Branding
- [x] Renamed to "Well Apps" across page titles, footer, index.html

## TODO

### Auth (P0/P1)
- [ ] **P0** Token refresh / expiration handling — no current refresh flow
- [ ] **P1** Email verification step after signup
- [ ] **P1** Server-side session invalidation on logout
- [ ] **P2** 2FA (TOTP)
- [ ] **P2** Social auth (Google, GitHub OAuth)

### Features (P1/P2)
- [ ] **P1** Search on items + users tables
- [ ] **P1** Bulk actions (multi-select delete/update)
- [ ] **P1** Advanced filtering UI on tables
- [ ] **P1** File uploads (avatar, attachments)
- [ ] **P1** In-app notifications center
- [ ] **P2** CSV / JSON export of data
- [ ] **P2** API key management UI
- [ ] **P2** Audit log viewer
- [ ] **P2** Billing / subscription UI
- [ ] **P2** Fine-grained RBAC UI (beyond superuser flag)
- [ ] **P2** Onboarding wizard / welcome tour
- [ ] **P2** Timezone + locale settings

### UX Polish (P2)
- [ ] **P2** Breadcrumb navigation on nested pages
- [ ] **P2** Skeleton loader animations (currently basic placeholders)
- [ ] **P2** Mobile nav active route highlight
- [ ] **P2** Toast on successful logout
- [ ] **P2** Better API error formatting for end users

### Testing (P1)
- [ ] **P1** Unit tests for custom hooks (`useAuth`, `useCustomToast`)
- [ ] **P1** Integration tests for API error scenarios
- [ ] **P1** Recovery password Playwright coverage
- [ ] **P2** Accessibility (WCAG) testing
- [ ] **P2** Visual regression / snapshot tests

### Tech Debt (TD)
- [ ] **TD** Replace placeholder dashboard greeting ("nice to see you again!!!")
- [ ] **TD** Narrow `queryClient.invalidateQueries()` calls — currently too broad
- [ ] **TD** `useAuth` queries all users on every page — inefficient
- [ ] **TD** Extract inline Zod schemas to shared validation module
- [ ] **TD** Keep React Query/Router DevTools out of prod bundle
- [ ] **TD** Remove or replace `Items` demo model UI (template leftover)

---

# Backend

FastAPI + SQLModel + Alembic + PostgreSQL 18 + Argon2/BCrypt + JWT

## Completed

### API Surface
- [x] `POST /api/v1/login/access-token` (OAuth2)
- [x] Password recovery flow with email verification
- [x] Users router: list, create (admin), get/update/delete me, signup, get/update/delete by ID
- [x] Items router: CRUD, owner-scoped, superuser sees all
- [x] Utils: test email, health check

### Database
- [x] User model: email (unique, indexed), full_name, is_active, is_superuser, hashed_password, created_at, UUID PK
- [x] Item model: title, description, owner_id (FK→User, cascade delete), created_at, UUID PK
- [x] Timezone-aware UTC timestamps

### Auth & Security
- [x] JWT HS256, 8-day default expiry
- [x] Argon2 + BCrypt dual hasher with auto-upgrade
- [x] OAuth2 PasswordBearer DI
- [x] Timing-attack prevention on login (DUMMY_HASH)
- [x] Email enumeration protection on recovery
- [x] Superuser RBAC via `get_current_active_superuser`
- [x] CORS configured
- [x] Sentry SDK integration
- [x] Password validation (8-128 chars)

### Migrations
- [x] Alembic with autogenerate
- [x] 5 migrations: initial schema, timestamps, UUID conversion, varchar constraints, cascade delete

### Email
- [x] 3 templates: signup welcome, password reset, test
- [x] Jinja2 + HTML
- [x] SMTP with TLS/SSL config
- [x] 48-hour password reset token expiry

### Testing
- [x] Pytest with fixtures (session-scoped db, module-scoped client)
- [x] Coverage for users, login, password recovery, items, admin user create
- [x] 90% coverage threshold enforced in CI

### Code Quality
- [x] Ruff (E, W, F, I, B, C4, UP rules)
- [x] MyPy strict mode
- [x] High type hint coverage

## TODO

### Auth & Security (P0/P1)
- [ ] **P0** Rate limiting on login, signup, password recovery endpoints
- [ ] **P1** Refresh token endpoint with rotation
- [ ] **P1** Server-side logout / token revocation list
- [ ] **P1** Security headers middleware (HSTS, X-Content-Type-Options, CSP)
- [ ] **P1** Request ID middleware for traceability
- [ ] **P2** API key / service account auth
- [ ] **P2** Role/permission system beyond `is_superuser` boolean
- [ ] **P2** 2FA backend support
- [ ] **P2** IP allowlisting for admin endpoints

### Data Model (P1/P2)
- [ ] **P1** `updated_at` columns
- [ ] **P1** Soft deletes (`deleted_at`)
- [ ] **P2** Audit columns (`created_by`, `updated_by`)
- [ ] **P2** Additional indexes (review query patterns)
- [ ] **P2** Multi-tenancy foundation (if planned)

### API (P1/P2)
- [ ] **P1** Pagination cursors (currently skip/limit only)
- [ ] **P1** Search/filter on list endpoints
- [ ] **P1** Bulk operations
- [ ] **P1** OpenAPI tag descriptions + endpoint summaries
- [ ] **P2** API versioning strategy (v1 exists; v2 plan needed)
- [ ] **P2** Cache headers (ETags, Last-Modified)

### Email (P1)
- [ ] **P1** Async email delivery (background queue)
- [ ] **P1** Retry logic on SMTP failure
- [ ] **P2** Plain text multipart fallback
- [ ] **P2** Unsubscribe headers
- [ ] **P2** Bounce handling

### Background Work (P1)
- [ ] **P1** Task queue: ARQ / Celery / dramatiq
- [ ] **P1** Scheduled jobs framework
- [ ] **P2** Webhooks (outbound)
- [ ] **P2** Event streaming (if domain warrants)

### Observability (P1)
- [ ] **P1** Structured logging (JSON, request/response middleware)
- [ ] **P1** Audit logging for sensitive operations
- [ ] **P2** Distributed tracing (OpenTelemetry)
- [ ] **P2** DB query logging in dev / slow query log in prod

### Testing (P1)
- [ ] **P1** Expand error-case coverage (edge cases, validation failures)
- [ ] **P1** API contract tests
- [ ] **P2** Mutation testing
- [ ] **P2** Load / performance tests

### Tech Debt (TD)
- [ ] **TD** Decide fate of `Item` model — template demo, not a real domain feature
- [ ] **TD** Review `/private/users/` router (testing-only endpoint) for safety
- [ ] **TD** Document email template build step (`build/` dir is unexplained)
- [ ] **TD** Audit settings defaults for production safety

---

# Infrastructure

Docker Compose + Coolify (target) + Traefik (legacy) + GitHub Actions

## Completed

### Compose Files
- [x] `compose.yml` — production with Traefik labels
- [x] `compose.override.yml` — local dev with mailcatcher, playwright, debug Traefik
- [x] `compose.traefik.yml` — standalone Traefik 3.6 with Let's Encrypt
- [x] `compose.coolify.yml` — Coolify-ready (no Traefik labels)

### Dockerfiles
- [x] `backend/Dockerfile` — Python 3.10, uv with cache mounts, 4-worker FastAPI
- [x] `frontend/Dockerfile` — Bun build stage + Nginx serve stage
- [x] `frontend/Dockerfile.playwright` — E2E test runner

### CI/CD (.github/workflows/)
- [x] `test-backend.yml` — pytest with 90% coverage gate
- [x] `test-docker-compose.yml` — full stack build + smoke test
- [x] `playwright.yml` — E2E tests, 4 shards, path filter, 30-day reports
- [x] `pre-commit.yml` — prek lint/format auto-fix on PR
- [x] `zizmor.yml` — GitHub Actions security scan
- [x] `guard-dependencies.yml` — restricts dep changes to org members
- [x] `deploy-staging.yml` — self-hosted runner on master push
- [x] `deploy-production.yml` — self-hosted runner on release publish
- [x] `labeler.yml`, `latest-changes.yml`, `smokeshow.yml`, `add-to-project.yml`, `detect-conflicts.yml`, `issue-manager.yml`

### Deployment
- [x] Self-hosted runner workflow (staging + production) — current state
- [x] Coolify deployment guide (`docs/coolify-deployment.md`)
- [x] Coolify-ready compose file

### Secrets
- [x] `.env` template with all required vars
- [x] GitHub environment secrets (staging + production scopes)
- [x] Fixed action versions pinned with commit SHAs

### Domain / SSL
- [x] Traefik 3.6 with Let's Encrypt TLS challenge (auto-renewal)
- [x] HTTP→HTTPS redirect
- [x] Cert persistence via Docker volume

### Observability
- [x] Sentry SDK in backend (optional via env)
- [x] Traefik access logs enabled
- [x] DB + backend healthchecks

### Database Ops
- [x] Alembic migrations
- [x] `prestart` service waits for DB then runs `alembic upgrade head` + seeds superuser

### Security Scanning
- [x] zizmor on every push to master
- [x] Pre-commit hooks via prek
- [x] Dependency change guard

## TODO

### Coolify Cutover (P0)
- [ ] **P0** Provision VPS (Hetzner CX41 or equivalent)
- [ ] **P0** Install Coolify and complete initial setup
- [ ] **P0** Configure GitHub App integration in Coolify
- [ ] **P0** Set all env vars in Coolify (per guide)
- [ ] **P0** Configure domains: `dashboard.*`, `api.*` (staging + production)
- [ ] **P0** First deploy + smoke test in Coolify
- [ ] **P0** DNS cutover from old host
- [ ] **P1** Decommission self-hosted runner deploy workflows
- [ ] **P1** Remove `deploy-staging.yml`, `deploy-production.yml`, `compose.traefik.yml` after cutover

### Backups (P0)
- [ ] **P0** Automated daily `pg_dump` in Coolify
- [ ] **P0** Offsite backup destination (S3 / B2 / R2)
- [ ] **P0** Documented restore procedure (runbook)
- [ ] **P1** Quarterly restore drill
- [ ] **P2** Cross-region replication / standby

### Container Registry (P1)
- [ ] **P1** Push backend + frontend images to GHCR or registry
- [ ] **P1** Tag by commit SHA + branch
- [ ] **P1** Image vulnerability scanning (Trivy / Grype) before push
- [ ] **P2** Image signing (cosign) + SBOM (CycloneDX/SPDX)

### Monitoring & Alerting (P1)
- [ ] **P1** Enable Sentry DSN in staging + production
- [ ] **P1** Log aggregation (Loki / Dozzle / ELK)
- [ ] **P1** Uptime monitoring (Uptime Kuma deployed as Coolify service)
- [ ] **P1** Alerting (Sentry → Slack/email, deploy failure notifications)
- [ ] **P2** Metrics (Prometheus + Grafana)
- [ ] **P2** Real user monitoring (RUM) on frontend

### Security (P1)
- [ ] **P1** Dependabot for backend + frontend deps (verify enabled)
- [ ] **P1** Container image scanning workflow
- [ ] **P1** Secrets scanning (gitleaks / truffleHog) on PRs
- [ ] **P1** SAST: bandit for Python, fail-on-vuln for npm audit
- [ ] **P2** Rotate `SECRET_KEY`, DB password, superuser password (policy)
- [ ] **P2** Migrate secrets to Vault / managed secret manager

### Deployment Hardening (P1)
- [ ] **P1** Pre-deploy health gate (block deploy if staging unhealthy)
- [ ] **P1** Automated rollback on health check failure
- [ ] **P1** Migration safety: dry-run + lock-time alert in CI
- [ ] **P2** Blue-green or canary deploy strategy
- [ ] **P2** Staging-to-production promotion workflow

### IaC (P2)
- [ ] **P2** Terraform for VPS provisioning + DNS
- [ ] **P2** Ansible / Pulumi for Coolify config
- [ ] **P2** Firewall rules as code

### Runbooks (P1)
- [ ] **P1** Incident response runbook (deploy rollback, DB restore)
- [ ] **P1** On-call rotation + escalation policy (if team grows)
- [ ] **P2** Capacity planning doc

### Tech Debt (TD)
- [ ] **TD** Remove Traefik `HASHED_PASSWORD` from `.env` template — should not be committed
- [ ] **TD** Document Coolify SSL takeover from existing Traefik certs (if migrating live)
- [ ] **TD** Verify `.dockerignore` minimizes build context

---

## Cross-Cutting Themes

These show up in multiple sections — coordinate them across teams:

1. **Auth maturity** — token refresh (FE+BE), 2FA (FE+BE), session revocation (FE+BE), rate limiting (BE+Infra)
2. **Audit logging** — backend instrumentation + frontend viewer + infra log retention
3. **File uploads** — frontend UI + backend storage + infra object storage
4. **Notifications** — frontend center + backend producer + infra queue + email/push transport
5. **Items model** — template leftover. Decide: keep as example, rename to real domain entity, or delete entirely. Touches FE+BE+tests.

---

## How to Use This Doc

- Open a PR for any item moving between TODO ↔ Completed
- Add line items as scope evolves — don't delete completed items, they're history
- Re-review quarterly: update the "Last reviewed" date and audit assumptions
- For major efforts, link to a tracking issue: `- [ ] **P1** Refresh token endpoint ([#42](link))`
