# StackForge - Roadmap

## Milestones

### Phase 0: Documentation and governance
- [x] Initialize AGENTS.md, PROGRESS.md and all docs
- [x] Create PRD.md, ARCHITECTURE.md, DECISIONS.md, API.md, DATABASE.md, SECURITY.md, SETUP.md, ROADMAP.md, HANDOFF.md
- [x] Establish agent guardrails and development workflow

### Phase 1: Project foundation
- [ ] Set up npm workspaces and JavaScript ES modules
- [ ] Initialize PostgreSQL with Prisma schema (User, Project, Deployment, EnvironmentVariable, Domain, RefreshToken, GitHubConnection, Server)
- [ ] Initialize Redis with BullMQ for job queue
- [ ] Implement Argon2id authentication (register/login/logout, JWT access/refresh tokens, RBAC)
- [ ] Set up Express API with Zod validation, ESLint/Prettier, and basic health endpoints
- [ ] Configure docker-compose.local.dev with API, web, database, Redis, and Nginx ingress
- [ ] Implement CI pipeline (GitHub Actions: install -> lint -> unit tests)
- **Deliverables**: Reproducible local dev environment, auth flow working, health check endpoint, linting passing
- **Dependencies**: None (Phase 0 complete)
- **Acceptance criteria**: `npm run dev` starts all services; `/api/v1/health` returns 200; auth registration/login with Argon2id works; ESLint/Prettier pass

### Phase 2: Authentication and authorization
- [ ] Implement refresh token rotation/revocation secure HTTP-only cookies
- [ ] Add rate limiting on auth endpoints
- [ ] Implement RBAC roles (guest, developer, administrator) with ownership/privilege checks
- [ ] Add password rehash policy on auth policy change
- [ ] Implement GitHub App installation flow (OAuth, installation tokens, webhook handling)
- **Deliverables**: Refresh token flow, rate-limited auth, RBAC-protected routes, GitHub App connect callback
- **Dependencies**: Phase 1 (database, auth base flow)
- **Acceptance criteria**: Refresh tokens stored HttpOnly cookie rotate on login; revocation invalidates active tokens; RBAC blocks unauthorized route access; GitHub App OAuth flow completes and stores connection

### Phase 3: GitHub integration
- [ ] List authorized repositories and branches per project
- [ ] Clone exact commit SHA from GitHub
- [ ] Verify webhook signatures and deduplicate delivery IDs
- [ ] Implement GitHub App webhook endpoint for push events
- **Deliverables**: Repo/branch selection UI, webhook receives push, commit SHA verified and stored
- **Dependencies**: Phase 2 (GitHub App install, auth)
- **Acceptance criteria**: Project can select a GitHub repo/branch; webhook processes push event; commit SHA cloned and stored in deployment request

### Phase 4: Project management
- [ ] Create, list, update and delete projects
- [ ] Configure repository, branch, root directory, Dockerfile path, port, health path
- [ ] Configure auto-deploy, CPU/memory resource limits
- [ ] Implement project ownership checks and RBAC
- **Deliverables**: Project CRUD API, project creation form in dashboard, resource limit configuration
- **Dependencies**: Phase 3 (GitHub integration), Phase 1 (auth, database)
- **Acceptance criteria**: Owner can create project with GitHub repo/branch/branch selection; project appears in dashboard with correct config; update/delete respects ownership

### Phase 5: Core deployment engine
- [ ] Queue builds with Redis/BullMQ, configurable concurrency, exponential backoff
- [ ] Clone into temporary workspace, validate paths
- [ ] Build and tag Docker images, stream output, enforce timeout
- [ ] Cancel builds, clean temporary files
- [ ] Failed builds leave active applications unchanged
- **Deliverables**: Build queue working, Docker image built and tagged, build output streamed, cancellation works
- **Dependencies**: Phase 4 (project config), Phase 1 (Redis, queue)
- **Acceptance criteria**: `POST /deployments` returns 202 QUEUED; build processes clone/build/timeout; failed build does not affect running app

### Phase 6: Networking and reverse proxy
- [ ] Allocate routes, isolate project networks, avoid port conflicts
- [ ] Validate Nginx configuration before reload
- [ ] Verify custom domains, issue and renew HTTPS certificates (Let's Encrypt)
- [ ] Network isolation: project networks, ingress network for routed apps
- **Deliverables**: Nginx config generated and validated, routes allocated, HTTPS provisioned
- **Dependencies**: Phase 5 (Docker builds, containers), Phase 1 (Nginx in docker-compose)
- **Acceptance criteria**: Deployment gets routable URL; Nginx config validates before reload; custom domain verified; HTTPS certificate issued/renewed

### Phase 7: Real-time logs and container management
- [ ] Stream timestamped build/runtime logs via Socket.IO
- [ ] Search/filter/download log history, enforce retention
- [ ] Manage containers: start candidate, health check, switch routing, stop/restart
- [ ] Container log relay with sequence identifiers for client recovery
- **Deliverables**: Live terminal viewer, log search, container status events
- **Dependencies**: Phase 6 (networking, Nginx), Phase 5 (container lifecycle)
- **Acceptance criteria**: Live logs stream during build; searchable log history; container status updates via WebSocket; missing logs recoverable via REST after reconnect

### Phase 8: CI/CD and deployment lifecycle
- [ ] Implement deployment state machine: REQUESTED -> QUEUED -> CLONING -> BUILDING -> PROVISIONING -> HEALTH_CHECKING -> ROUTING -> SUCCESS/FAILED/CANCELLED
- [ ] Provision containers, inject secrets, configure networks and resource limits
- [ ] Health check, switch routing (cutover), preserve previous healthy version
- [ ] Rollback to previous healthy version, audit rollback events
- [ ] Cancellation supported before cutover, reconcile DB/queue/Docker state after interruption
- **Deliverables**: Full deployment pipeline end-to-end, rollback working, state reconciliation
- **Dependencies**: Phases 6-7 (networking, logs, containers)
- **Acceptance criteria**: Deployment progresses through state machine; successful deployment routes traffic; failure preserves previous healthy version; rollback restores prior version; cancellation works before cutover

### Phase 9: Monitoring and observability
- [ ] Expose Prometheus metrics: CPU, memory, network, disk, uptime, health, deployment success rate, duration, active containers, queued jobs
- [ ] Grafana dashboards for platform and application metrics
- [ ] Loki for log aggregation and search
- [ ] cAdvisor and Node Exporter integration
- [ ] Alerting for success, failure, downtime, resource limits, rollback
- **Deliverables**: Metrics endpoints, dashboards, log aggregation, alerting rules
- **Dependencies**: Phase 8 (deployment state, containers), Phase 1 (PostgreSQL, Redis for metrics)
- **Acceptance criteria**: `/metrics` endpoint exposes Prometheus metrics; Grafana dashboard shows running apps and deployments; Loki shows app logs; alerts trigger on deployment failure/resource limits

### Phase 10: Frontend dashboard and UI/UX
- [ ] Login/Register pages with auth forms
- [ ] Dashboard: project counts, running apps, deployment activity, success rate
- [ ] Projects page: search, filters, status, create project
- [ ] New Project: repository, branch, root, Dockerfile, port, health path, CPU/memory, auto-deploy
- [ ] Project Overview: URL, active commit, health, start/stop/restart
- [ ] Deployments: history, status, retry, cancel and rollback
- [ ] Deployment Details: live terminal, stages and duration
- [ ] Runtime Logs: searchable terminal viewer
- [ ] Environment Variables: masked secrets and configuration
- [ ] Domains: verification and HTTPS status
- [ ] Settings/Admin: account, users, servers, queues and infrastructure
- **Deliverables**: Full React dashboard, responsive UI, all pages functional, Socket.IO real-time updates
- **Dependencies**: Phase 9 (metrics, observability), Phase 8 (deployment API), Phase 2 (auth, RBAC for UI)
- **Acceptance criteria**: All 15 UI pages accessible after login; real-time deployment status updates via Socket.IO; search/filter works on Projects and Deployments; env vars masked; domain/HTTPS status shown

### Phase 11: Testing and security hardening
- [ ] Unit tests (Jest) for critical business logic
- [ ] API integration tests (Supertest) for auth, projects, deployments, webhooks
- [ ] Redis queue integration tests
- [ ] Browser E2E tests (Playwright) key flows: login -> create project -> deploy -> view logs
- [ ] Security scanning (Trivy/OWASP ZAP) dependencies and containers
- [ ] Controlled fault injection: failed build, health check failure, worker crash, duplicate webhook, disk exhaustion
- [ ] Authorization tests: RBAC, ownership checks, guest permissions
- [ ] Argon2id verification tests
- **Deliverables**: Test suite passing, security scan clean, fault injection verified
- **Dependencies**: Phases 1-10 (full codebase), PRD P0 constraints
- **Acceptance criteria**: 80%+ critical logic test coverage; all auth/deployment/API tests pass; Trivy no critical findings; fault injection scenarios all handled correctly (failed build preserves active app, health check failure retains previous route, duplicate webhook ignored, worker crash recovers, disk exhaustion rejected)

### Phase 12: Production deployment
- [ ] Final production readiness verification
- [ ] Host on single AWS EC2 Linux host with Docker Compose (control plane)
- [ ] Deploy VenueOps application end-to-end through StackForge
- [ ] Independent static demo on Vercel with sanitized fixture data
- [ ] Guest access: read-only, restricted to explicitly published projects, 403 on mutations
- [ ] Budget and operational guardrails verified: billing alerts, teardown checklist, resource monitoring
- [ ] Release gate: trusted app deploys successfully, logs stream, failed updates preserve previous version, unauthorized guest mutations return 403, public demo works with EC2 disconnected
- **Deliverables**: Production-hosted platform, VenueOps deployed, Vercel demo live, guest access configured, teardown checklist complete
- **Dependencies**: All phases 1-11 complete, AWS EC2/credits confirmed, domain confirmed
- **Acceptance criteria**: Real application deploys via StackForge; build logs stream to dashboard; failed deployment preserves previous version; guest UI returns 403 on create project/build; Vercel demo accessible without EC2; billing alerts configured; teardown checklist documented

## Milestones (expanded view)

### Phase 0: Documentation and governance
- ✅ Complete - Agent guardrails, PRD, architecture, security, roadmap, setup and handoff docs initialized

### Phase 1-12: In progress - awaiting approval to begin Phase 1