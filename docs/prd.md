# StackForge — Product Requirements Document

Version 1.2 | Agent implementation specification | Self-hosted PaaS | JavaScript (ES6+)

## 0. Coding agent instructions

Treat this file as the implementation specification. Inspect the existing repository before editing; preserve working code and follow existing conventions unless they conflict with explicit requirements. Implement in milestone order, not all at once. For each milestone, list planned files, implement a working vertical slice, run relevant tests and update documentation. Do not claim tests passed unless executed. Report blockers and assumptions. Do not deploy paid infrastructure or change live resources without owner approval.

### Mandatory constraints
- JavaScript ES modules only for application code (.js/.jsx); no TypeScript. Prisma schema, YAML and infrastructure configuration are allowed.
- Use Argon2id via `argon2` for passwords; do not install bcrypt.
- Use npm workspaces, commit the lockfile, and provide reproducible setup commands and `.env.example` without real secrets.
- Keep API, worker and frontend separate. Use real Docker operations for live deployments, not simulated success responses.
- Local development must work on Windows with Docker Desktop/WSL2 and Linux production. Use portable Node APIs and document Linux-specific operations.
- Implement P0 before P1. Defer Kubernetes, multi-server scheduling and advanced features. Never expose Docker access or arbitrary deployment to public visitors.
- Public interview demo must remain accessible independently of EC2; label all sample data clearly. Live guest access must be read-only.

### Implementation checkpoints
1. Bootstrap workspaces, local Compose, health endpoints, database migrations and CI; verify clean install and startup.
2. Implement auth, ownership and guest permissions; test login, refresh, revocation and denied mutations.
3. Implement project CRUD and GitHub App integration; test repository authorization and exact commit selection.
4. Implement persistent deployment requests, queue and worker; deploy a trusted fixture repository end to end.
5. Implement candidate health checks, routing, logs and recovery; test failed build and failed cutover with an existing healthy app.
6. Implement dashboard, guest access and independent demo; test with live API unavailable.
7. Add P1 features incrementally, production packaging, observability and VenueOps demonstration.

## 1. Product overview
StackForge automates application deployment from GitHub to self-hosted Linux infrastructure. It retrieves source code, builds Docker images, provisions containers, configures routing, streams logs and monitors application health. It is inspired by Vercel, Render and Coolify, with an emphasis on infrastructure control.

## 2. Problem statement
Manual deployment involves repetitive server configuration, dependency installation, container management, networking and monitoring. This creates inconsistent environments, configuration errors, downtime, difficult rollbacks and infrastructure overhead. StackForge provides a centralized interface and asynchronous deployment engine to automate these operations.

## 3. Product goals
- Automate GitHub-to-server deployments and continuous delivery.
- Manage container lifecycle, networking, secrets and resource limits.
- Provide centralized logs, monitoring and reliable rollback.
- Preserve healthy applications during failed updates.
- Establish a foundation for distributed deployment workers.

## 4. Target users
Individual developers, development teams, startups, DevOps engineers and system administrators. The initial release is restricted to trusted repository owners on a single server.

## 5. Product scope
| Priority | Features |
|---|---|
| P0 | Authentication, projects, GitHub integration, Dockerfile builds, queue, container lifecycle, logs, routing, secrets, health checks and history |
| P1 | Git push deployments, rollback, custom domains, HTTPS, monitoring and notifications |
| P2 | Multi-server workers, teams, preview environments, Kubernetes, managed databases and autoscaling |

## 6. Technology stack
| Layer | Technology |
|---|---|
| Frontend | JavaScript, React, Vite, Tailwind CSS, Shadcn UI |
| Client state | TanStack Query, Zustand, React Router, Axios |
| UI utilities | Recharts, Monaco Editor, Socket.IO Client |
| Backend | JavaScript, Node.js, Express.js, Zod |
| Database | PostgreSQL, Prisma ORM |
| Queue and cache | Redis, BullMQ |
| Authentication | JWT access/refresh tokens, Argon2id (argon2 npm package), RBAC |
| Integrations | Dockerode, Octokit, Socket.IO |
| Documentation and logs | Swagger/OpenAPI, Pino |
| Infrastructure | Docker, Docker Compose, Nginx, AWS EC2, S3, Docker Hub or ECR |
| Observability | Prometheus, Grafana, Loki, cAdvisor, Node Exporter |
| CI/CD and testing | GitHub Actions, Jest, Supertest, Playwright, k6, Trivy |
| HTTPS | Let's Encrypt |
| Future | Kubernetes, Terraform |

## 7. System architecture
```text
React dashboard / GitHub webhooks
              |
         Nginx ingress
              |
         Express API ---- PostgreSQL
              |
         Redis / BullMQ ---- Socket.IO log relay
              |
        Deployment worker
              |
         Docker Engine
              |
       Application containers <-- Nginx application routing
```
The API and worker run as separate processes. The worker updates deployment metadata in PostgreSQL and publishes log/status events through Redis to the API's Socket.IO relay. Prometheus, Grafana and Loki provide observability. Only the privileged worker has Docker access. Use a modular monolith for the API and independently scalable workers.

## 8. Functional requirements
| Module | Requirements and acceptance criteria |
|---|---|
| AUTH | Owner-controlled registration, login, logout, refresh token rotation/revocation, rate limiting, RBAC and ownership checks. Hash passwords with Argon2id; never store plaintext passwords. |
| GIT | Connect GitHub App, list authorized repositories and branches, clone exact commit, verify webhook signatures, deduplicate delivery IDs and deploy configured branch pushes. |
| PRJ | Create, list, update and delete projects; configure repository, branch, root directory, Dockerfile, port, health path, auto-deploy and resource limits. |
| BLD | Queue builds, clone into temporary workspace, validate paths, build and tag images, stream output, enforce timeout, cancel and clean temporary files. Failed builds leave active applications unchanged. |
| DEP | Provision containers, inject secrets, configure networks and limits, start candidate, health check, switch routing, stop/restart, retain healthy version and clean obsolete resources. |
| QUE | Redis-backed jobs, configurable concurrency, exponential backoff for transient errors, per-project locks, idempotency, crash recovery and manual retry. |
| NET | Allocate routes, isolate project networks, avoid port conflicts, validate Nginx configuration before reload, verify custom domains, issue and renew HTTPS certificates. |
| ENV | Create/update/delete/import variables, encrypt values at rest, mask secrets, inject at runtime and audit changes. |
| LOG | Stream timestamped build/runtime logs, search/filter/download history, enforce retention and authorize subscriptions. |
| MON | CPU, memory, network, disk, uptime, health, deployment success rate, duration, active containers and queued jobs. |
| VER | Store commit and image identity, track active deployment, rollback to previous healthy version and audit rollback events. |
| NOT | In-app and email alerts for success, failure, downtime, resource limits and rollback. |

### Authentication implementation
Use the Node.js `argon2` package with Argon2id. Initial parameters: memoryCost 19456 KiB, timeCost 2, parallelism 1; benchmark and increase as appropriate. Use library-generated salts, verify using `argon2.verify`, and rehash when policy changes. Store refresh-token hashes separately, rotate tokens, and revoke on logout. Use secure HTTP-only cookies for refresh tokens and appropriate CSRF protection.

Roles: guests have read-only access to explicitly published, sanitized demo resources; developers manage their own projects, logs and configuration; administrators manage users, all projects and infrastructure. All HTTP and WebSocket access must enforce ownership or explicit administrator privileges.

## 9. Deployment lifecycle
```text
REQUESTED -> QUEUED -> CLONING -> BUILDING -> PROVISIONING
    -> HEALTH_CHECKING -> ROUTING -> SUCCESS
                       -> FAILED (on error)
```
Build the candidate while the current version continues serving traffic. Validate health and Nginx configuration before cutover. On failure, remove candidate resources and preserve the previous route. Cancellation is supported before cutover. Reconcile database, queue and Docker state after interruption. Application states are separate: CREATED, RUNNING, STOPPED, UNHEALTHY, CRASHED, DELETING.

## 10. Database design
| Entity | Key fields |
|---|---|
| User | id, name, email, passwordHash, role, createdAt |
| RefreshToken | id, userId, tokenHash, expiresAt |
| GitHubConnection | id, userId, installationId, githubUserId |
| Project | id, userId, slug, repositoryId, branch, rootDirectory, dockerfilePath, port, activeDeploymentId |
| Deployment | id, projectId, commitSha, status, imageTag, startedAt, completedAt, error |
| Container | id, deploymentId, dockerId, status, networkId |
| EnvironmentVariable | id, projectId, key, encryptedValue |
| Domain | id, projectId, hostname, verified, sslStatus |
| DeploymentLog | id, deploymentId, level, message, timestamp |
| WebhookEvent | id, deliveryId, eventType, processedAt |
| Notification | id, userId, type, message, readAt |
| AuditLog | id, userId, action, resourceId, metadata |
| Server | id, name, hostname, status, lastHeartbeat |

Relationships: User 1:N Project; Project 1:N Deployment, EnvironmentVariable and Domain; Deployment 1:N Container and DeploymentLog. Enforce foreign keys, unique email/slug/hostname/deliveryId and unique (projectId, key). Index deployment (projectId, createdAt), status and log (deploymentId, timestamp). Ensure activeDeploymentId belongs to its project. Retain immutable deployment configuration snapshots for rollback.

## 11. REST API specification
Base URL: `/api/v1`. All resource routes require authentication and ownership checks unless explicitly public.
| Method | Endpoint |
|---|---|
| POST | /auth/register, /auth/login, /auth/refresh, /auth/logout |
| GET | /auth/me |
| GET | /github/connect, /github/callback, /github/repositories |
| GET | /github/repositories/:id/branches |
| POST | /webhooks/github |
| DELETE | /github/disconnect |
| POST, GET | /projects |
| GET, PATCH, DELETE | /projects/:id |
| POST, GET | /projects/:id/deployments |
| GET | /deployments/:id, /deployments/:id/logs |
| POST | /deployments/:id/cancel, /deployments/:id/retry, /deployments/:id/rollback |
| GET | /projects/:id/container, /projects/:id/logs, /projects/:id/metrics |
| POST | /projects/:id/start, /projects/:id/stop, /projects/:id/restart |
| GET, POST | /projects/:id/env, /projects/:id/domains |
| PATCH, DELETE | /projects/:id/env/:envId |
| POST | /domains/:id/verify |
| DELETE | /domains/:id |
| GET | /dashboard/stats, /admin/users, /admin/servers, /admin/metrics, /admin/queue |
| GET, PATCH | /notifications (GET), /notifications/:id/read (PATCH) |
| GET | /health, /ready |

Example deployment request: `POST /projects/project_123/deployments`
```json
{"branch":"main","commitSha":"a8c912b"}
```
Response: HTTP 202 Accepted.
```json
{"success":true,"data":{"deploymentId":"deploy_456","status":"QUEUED"}}
```

## 12. Real-time communication
Socket.IO events: deployment:subscribe, deployment:unsubscribe, deployment:status, deployment:log, container:log, container:status, metrics:update and notification:new. Authorize every subscription. Persist logs with sequence identifiers so clients can recover missed events via REST after reconnecting.

## 13. UI/UX requirements
| Page | Components |
|---|---|
| Login / Register | Authentication forms |
| Dashboard | Project counts, running apps, deployment activity, success rate |
| Projects | Search, filters, status, create project |
| New Project | Repository, branch, root, Dockerfile, port, health path, CPU/memory, auto-deploy |
| Project Overview | URL, active commit, health, start/stop/restart |
| Deployments | History, status, retry, cancel and rollback |
| Deployment Details | Live terminal, stages and duration |
| Runtime Logs | Searchable terminal viewer |
| Environment Variables | Masked secrets and configuration |
| Domains | Verification and HTTPS status |
| Monitoring | CPU, memory, network and uptime charts |
| Settings / Admin | Account, users, servers, queues and infrastructure |

## 14. Project structure
Use npm workspaces and JavaScript ES modules.
```text
StackForge/
  apps/
    web/src/ (components, pages, hooks, features,
              services, stores, routes, utils, App.jsx, main.jsx)
    api/src/ (config, middleware, modules, queues,
              sockets, utils, app.js, server.js)
    api/tests/
    worker/src/ (processors, services, utils, worker.js)
  packages/
    database/prisma/ (schema.prisma, migrations/)
    shared/
    logger/
  infrastructure/ (nginx, prometheus, grafana, loki, scripts)
  .github/workflows/ (ci.yml, deploy.yml)
  docs/ (PRD.md, ARCHITECTURE.md, API.md, SECURITY.md)
  docker-compose.yml
  docker-compose.prod.yml
  .env.example
  .gitignore
  package.json
  README.md
```
Each API module uses routes.js, controller.js, service.js, repository.js and validation.js. Worker services cover Git, Docker, builds, deployment, proxy, health and rollback. Each app has its own package.json and Dockerfile.

## 15. Non-functional requirements
| Category | Proposed target |
|---|---|
| API latency | P95 below 300 ms for metadata APIs under defined load |
| Log latency | Below 2 seconds under normal conditions |
| Concurrency | One concurrent build by default; configurable only after capacity testing |
| Capacity | Target 10 lightweight running applications, subject to resources |
| Reliability | Preserve healthy version on failed deployment |
| Recovery | Reconcile interrupted jobs after restart |
| Test coverage | 80% of critical business logic |
| Retention | Configurable logs, initially 7 days |
| Portability | Docker-compatible Linux servers |

## 16. Security requirements
- Argon2id password hashing, JWT, RBAC, rate limits and resource ownership.
- Verify GitHub webhook HMAC against raw request bytes; deduplicate deliveries.
- Encrypt secrets with authenticated encryption and separate key storage; redact logs (redaction cannot guarantee arbitrary application output is safe).
- Validate paths, repository sources, domains and ports; avoid shell interpolation and restrict SSRF exposure.
- Apply CPU, memory, PID, disk and build limits; prohibit privileged application containers and Docker socket mounts.
- Restrict Docker socket access to the worker; treat worker access as host-equivalent privilege.
- Scan dependencies/images; validate Nginx configuration; use network isolation and audit logs.
- Trusted repositories only in MVP. Public untrusted builds require stronger sandboxing and separate infrastructure.

## 17. Failure handling
| Scenario | Expected behavior |
|---|---|
| Clone/build/start failure | Mark failed, clean candidate, preserve active app |
| Health/proxy failure | Retain previous healthy route and configuration |
| Worker crash | Recover job and reconcile labeled Docker resources |
| Duplicate webhook | Ignore previously processed delivery |
| Redis unavailable | Safely reject or defer queue operation |
| Disk exhaustion | Reject build and alert admin |
| Concurrent deployments | Serialize per project with safe lock ownership |
| Log disconnect | Reconnect and retrieve missing history |
| Server restart | Reconcile database and Docker state |

## 18. Testing strategy
Unit tests (Jest), API integration (Supertest), Redis queue integration, browser E2E (Playwright), real Docker infrastructure tests, load tests (k6), security scanning (Trivy/OWASP ZAP) and controlled fault injection. Test authorization, Argon2id verification, duplicate events, concurrent requests, failed builds, rollback and worker recovery.

## 19. CI/CD pipeline
Pull request: install dependencies -> ESLint/Prettier -> unit/integration tests. Main branch: build images -> scan -> publish to registry -> approved deployment to AWS EC2 -> health verification. Keep credentials in CI secrets and use environment approvals for production.

## 20. Development roadmap
| Days | Milestone and tasks |
|---|---|
| 1-4 | Foundation: repository, workspaces, React, Express, PostgreSQL, Prisma, Redis, Argon2id auth, RBAC, linting and tests |
| 5-8 | Projects and GitHub App: models, CRUD, repository/branch selection and UI |
| 9-15 | Worker, BullMQ, cloning, Docker builds, containers, networking, limits and health checks |
| 16-20 | Nginx routing, public URLs, Socket.IO, build/runtime logs and deployment UI |
| 21-25 | Webhooks, locking, idempotency, versioning, rollback, secret encryption, domains and HTTPS |
| 26-30 | Dockerfiles, Compose, CI/CD, EC2, monitoring, logging, load/failure tests and VenueOps demo |

Estimate assumes 6-8 focused hours per day; advanced features may require more time. Prioritize P0 before P1.

## 21. Infrastructure requirements
Local: run React, API and worker on Node.js; PostgreSQL, Redis and Nginx in Docker Desktop/WSL2. Enable monitoring only when needed on an 8 GB laptop. Production starting point: Ubuntu 24.04 LTS, 2 vCPU, 4 GB RAM for lean MVP (8 GB preferred if credits permit), 30-50 GB SSD initially, AWS EC2/VPC/security groups, S3 and a container registry. Capacity must be measured; Kubernetes is deferred.

## 22. Definition of done
- [ ] Owner-controlled registration/login using Argon2id and connect GitHub.
- [ ] Configure and deploy Docker-based applications asynchronously.
- [ ] View live build/runtime logs and access application URL.
- [ ] Encrypt and inject environment variables securely.
- [ ] Preserve healthy application during failed deployment.
- [ ] Stop, restart, redeploy and roll back.
- [ ] Trigger deployment on configured Git push.
- [ ] Pass critical security, integration and recovery tests.
- [ ] Host StackForge on Linux and deploy VenueOps through it.
- [ ] Complete architecture, security and API documentation.

## 23. Future enhancements
V2: distributed workers, multi-server infrastructure, teams, preview deployments, canary/advanced blue-green deployment and buildpack detection. V3: Kubernetes, autoscaling, managed databases, Terraform, CLI and SDK.

## 24. Final deliverables
Frontend, API and worker source; database schema/migrations; Dockerfiles and Compose; CI/CD; monitoring/logging; API and architecture documentation; automated tests; hosted platform; demo video; VenueOps deployment.

## 25. Architectural decisions and open issues
JavaScript and Argon2id are explicit requirements. Express, npm workspaces, PostgreSQL/Prisma, Redis/BullMQ, Nginx, Socket.IO, GitHub App and AWS are proposed defaults. Start with single-server Docker and health-checked traffic cutover. Define queue/database consistency (outbox or reconciliation), lock fencing, image retention, secret snapshot policy, persistent volume strategy and rollback compatibility before production use. Database migrations and stateful application rollback are not automatically reversible. Performance and security targets are unverified until tested. Focus on the actual deployment engine rather than only the dashboard.


## 26. Hosting, interview availability and cost constraints

### Live deployment (MVP)
Use a single AWS EC2 Linux host with Docker Compose for the control plane and trusted application containers. Bootstrap independently using GitHub Actions and a registry; StackForge must not be responsible for its own recovery. Production updates pull pinned images, run compatible migrations, check readiness and retain a documented rollback procedure. Do not stop the live server during the intended placement/demo period while credits and budget permit.

Only the worker mounts the host Docker socket. Use separate control-plane and project networks, an ingress network for routed applications, and persistent named volumes for platform data. Do not publish PostgreSQL or Redis ports to the internet. Nginx serves platform and application routes; use TLS for live public access. Configure DNS only after the owner supplies a domain. Keep one build at a time; use measured memory/disk limits, bounded logs, build timeouts and cleanup. Enable heavyweight monitoring only when capacity permits. Use lightweight metrics in the lean configuration. Avoid RDS, EKS, NAT Gateway and managed load balancers for MVP. S3 is optional, not a prerequisite.

### Always-available public portfolio demo
Host a separate static React demo on Vercel (subject to applicable plan limits). It must work without the live EC2 API, using bundled sanitized fixture data. Include dashboard, projects, deployment history, example logs, metrics and architecture overview. Show a persistent “Demo — sample data” label; no fake live deployment success. Mutations are disabled or explicitly local simulations that never contact production. Provide a link to the live read-only dashboard and recorded end-to-end deployment walkthrough. Keep the permanent resume URL pointed to the independent demo entry point.

### Guest access
Disable public signup in production by default. Provision owner/admin and optional developer accounts privately. Expose a dedicated read-only guest view or scoped guest session, restricted to explicitly published projects. Enforce permission on the server and socket subscriptions, not merely by hiding buttons. Guests cannot create projects, trigger builds, access private repositories, secrets, infrastructure credentials, raw sensitive logs or administrative metrics. Publish sanitized deployment summaries and selected logs only. Rate-limit public endpoints. Test direct API calls and cross-project access.

### Budget and operational guardrails
AWS credits, eligibility, region, expiration and actual prices must be verified by the owner before provisioning. No guarantee of zero cost or perpetual uptime. Configure billing alerts and monitor remaining credits; alerts are not hard spending caps. Use the 4 GB host as a starting assumption, benchmark one build plus existing applications, and increase resources only with approval. Back up PostgreSQL and document restore. Maintain a teardown checklist covering instances, disks, snapshots, public IPs and other billable resources. The independent demo remains accessible if EC2 is unavailable or retired.

## 27. Implementation contracts and acceptance gates
- Use an explicit deployment state machine with terminal SUCCESS, FAILED and CANCELLED states; persist status transitions and timestamps. Resolve branch to immutable commit SHA before build.
- Use a transactional outbox or durable pending-job reconciliation to bridge PostgreSQL and BullMQ. Use deployment IDs as stable job IDs; handle repeated deliveries and retries idempotently. Serialize project mutations and prevent stale workers from cutting over traffic.
- Tag and label Docker resources with project/deployment IDs. Reconcile interrupted operations before retrying; never delete unrelated host resources. Retain previous healthy image/configuration for rollback. Keep secret snapshots encrypted and define retention; never log secrets.
- Generate Nginx configuration from validated values, test before reload, and restore previous configuration on failure. Persist active deployment only after successful cutover; reconcile any crash between routing and database update.
- Use structured API errors, request IDs, pagination, input validation and explicit HTTP status codes. Keep webhook raw-body verification ahead of JSON parsing. Use GitHub App short-lived installation tokens and avoid credential leakage in clone URLs/logs.
- Document exact local setup, seed commands, migrations, tests and demo instructions in README. Add a small trusted fixture application for repeatable end-to-end tests. Test Docker builds only in a controlled environment.
- Release gate: a real trusted application deploys successfully, logs stream, failed updates preserve the previous version, unauthorized guest mutations return 403 (or 401 without authentication), and the public demo works with EC2 disconnected. Verify actual resource use before declaring production readiness.

## 28. Decisions requiring owner confirmation
Project name StackForge is used as the working name; availability has not been verified. Confirm domain, AWS region/credits, GitHub App credentials and production budget before launch. The 30-day schedule and capacity targets are estimates, not guarantees. Independent static demo and lean single-server hosting are recommended defaults based on the interview availability requirement. Do not treat future enhancements as MVP obligations.
