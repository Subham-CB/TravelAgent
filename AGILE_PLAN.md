# TravelAgent – Agile Sprint Plan

## 1. Agile Framework

| Setting | Value |
|---------|-------|
| Methodology | Scrum |
| Sprint length | 2 weeks |
| Story point scale | Fibonacci (1 · 2 · 3 · 5 · 8 · 13) |
| Team velocity (target) | 35–40 points per sprint |
| Total sprints | 10 (Sprint 0 → Sprint 9) |
| Total project duration | ~20 weeks (~5 months) |

### Story Point Reference

| Points | Effort | Example |
|--------|--------|---------|
| 1 | Trivial – < 1 h | Add a field to a DTO |
| 2 | Very small – a few hours | Write a README section |
| 3 | Small – half a day | Create a DB migration, scaffold a Spring Boot service |
| 5 | Medium – ~1 day | Implement a REST endpoint with validation and unit tests |
| 8 | Large – 2–3 days | Kafka producer + consumer wiring, JWT auth flow |
| 13 | Extra large – most of a sprint | Spring AI integration end-to-end, Kubernetes deployment |

---

## 2. Epics

| Epic ID | Name | Service(s) | Total Points |
|---------|------|-----------|-------------|
| E1 | Foundation & Infrastructure | All | 38 |
| E2 | User Authentication & Profile | user-service, gateway | 37 |
| E3 | Travel Preference & Plan API | planning-service | 24 |
| E4 | Kafka Messaging Layer | planning-service, ai-service | 21 |
| E5 | AI Recommendation Engine | ai-service | 34 |
| E6 | Caching & Semantic Search | ai-service | 26 |
| E7 | Frontend – Auth & Shell | frontend | 34 |
| E8 | Frontend – Preference Wizard | frontend | 32 |
| E9 | Frontend – Itinerary & Streaming | frontend | 45 |
| E10 | Notification System | notification-service | 16 |
| E11 | Security Hardening | gateway, all services | 21 |
| E12 | Testing & Quality Assurance | all | 41 |
| E13 | Production Deployment & CI/CD | infra | 37 |
| **Total** | | | **406** |

---

## 3. Product Backlog (User Stories)

Stories are listed per Epic. Each story follows the format:  
> **As a** [role] **I want** [feature] **so that** [benefit].

---

### Epic E1 – Foundation & Infrastructure

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E1-S1 | As a developer, I want a monorepo directory structure scaffolded (gateway, user, planning, ai, notification, config, discovery, frontend) so that all services have a consistent home. | 3 | S0 |
| E1-S2 | As a developer, I want a `discovery-server` (Netflix Eureka) scaffolded and running so that all microservices can register and discover each other. | 3 | S0 |
| E1-S3 | As a developer, I want a `config-server` (Spring Cloud Config) scaffolded, pointing to a Git-backed config repo, so that all services read their configuration centrally. | 3 | S0 |
| E1-S4 | As a developer, I want a `gateway-service` skeleton scaffolded (Spring Cloud Gateway + dependencies) so that routing rules can be added incrementally. | 3 | S0 |
| E1-S5 | As a developer, I want `user-service`, `planning-service`, `ai-service`, and `notification-service` skeleton Spring Boot projects scaffolded (with health endpoints) so that development can start immediately. | 5 | S0 |
| E1-S6 | As a developer, I want a `docker-compose.yml` at the repo root that starts PostgreSQL (two databases), Redis, Kafka + Zookeeper, and all Spring Boot services so that the full stack runs locally with one command. | 8 | S0 |
| E1-S7 | As a developer, I want a GitHub Actions CI workflow that compiles every service and runs unit tests on each pull request so that broken code is caught early. | 5 | S0 |
| E1-S8 | As a developer, I want a `README.md` with local setup instructions (prerequisites, `docker compose up`, port map) so that any new team member can be productive in under 30 minutes. | 3 | S0 |
| E1-S9 | As a developer, I want Flyway migration support added to `user-service` and `planning-service` so that DB schema changes are versioned and reproducible. | 5 | S0 |

**Epic E1 Total: 38 points**

---

### Epic E2 – User Authentication & Profile

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E2-S1 | As a new user, I want to register with email and password so that I can create an account. | 5 | S1 |
| E2-S2 | As a registered user, I want to log in and receive a JWT access token (15 min) and refresh token (7 days) so that I can make authenticated API calls. | 8 | S1 |
| E2-S3 | As an authenticated user, I want to refresh my access token using my refresh token so that my session does not expire unexpectedly. | 5 | S1 |
| E2-S4 | As an authenticated user, I want to fetch my profile (name, email) so that I can see my account details. | 3 | S1 |
| E2-S5 | As an authenticated user, I want to update my profile (name, password) so that I can keep my details current. | 3 | S1 |
| E2-S6 | As a developer, I want Spring Security configured in `user-service` (BCrypt password hashing, stateless session) so that credentials are stored securely. | 5 | S1 |
| E2-S7 | As a developer, I want the `gateway-service` to validate the JWT on every inbound request and forward the user identity header to downstream services so that services do not need individual auth logic. | 8 | S1 |

**Epic E2 Total: 37 points**

---

### Epic E3 – Travel Preference & Plan API

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E3-S1 | As an authenticated user, I want to submit travel preferences (dates, duration, budget, climate, activities, group size, origin city) so that the system can generate recommendations for me. | 5 | S2 |
| E3-S2 | As a developer, I want the `travel_preferences` and `plan_recommendations` tables created via Flyway migration in `plans_db` so that data is persisted correctly. | 3 | S2 |
| E3-S3 | As an authenticated user, I want to retrieve a specific plan by ID (`GET /api/plans/{planId}`) so that I can view its recommendations. | 3 | S2 |
| E3-S4 | As an authenticated user, I want to list all my plans (`GET /api/plans/user/{userId}`) so that I have a history of my travel ideas. | 3 | S2 |
| E3-S5 | As an authenticated user, I want to bookmark/save a recommended plan (`PUT /api/plans/{planId}/save`) so that I can revisit it later. | 3 | S2 |
| E3-S6 | As an authenticated user, I want to delete a plan (`DELETE /api/plans/{planId}`) so that I can remove plans I no longer need. | 2 | S2 |
| E3-S7 | As a developer, I want request validation (`@Valid` annotations, custom constraint for date range) on the preference submission endpoint so that invalid data is rejected with meaningful error messages. | 5 | S2 |

**Epic E3 Total: 24 points**

---

### Epic E4 – Kafka Messaging Layer

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E4-S1 | As a developer, I want Kafka topics (`plan.requested`, `plan.ready`) created with appropriate replication and partition settings so that the system is ready for async messaging. | 3 | S2 |
| E4-S2 | As a developer, I want `planning-service` to publish a `plan.requested` Kafka event (containing the full preference payload) after a plan is saved so that `ai-service` is triggered. | 5 | S2 |
| E4-S3 | As a developer, I want `planning-service` to consume the `plan.ready` Kafka event and update the plan record status to READY with the AI recommendations so that the frontend can display results. | 5 | S3 |
| E4-S4 | As a developer, I want dead-letter-queue (DLQ) handling configured for both Kafka consumers so that failed messages are captured and not silently lost. | 5 | S3 |
| E4-S5 | As a developer, I want Kafka producer and consumer configurations externalised to the Config Server so that they can be tuned per environment without code changes. | 3 | S3 |

**Epic E4 Total: 21 points**

---

### Epic E5 – AI Recommendation Engine

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E5-S1 | As a developer, I want `ai-service` to consume the `plan.requested` Kafka event and extract the preference payload so that AI processing can begin. | 5 | S3 |
| E5-S2 | As a developer, I want a `PromptBuilder` component that produces the structured travel-planner prompt from the preference object so that prompts are consistent and testable. | 5 | S3 |
| E5-S3 | As a developer, I want Spring AI's `OpenAiChatModel` integrated in `ai-service` (API key from Config Server, never hard-coded) so that the LLM can be called with minimal boilerplate. | 8 | S3 |
| E5-S4 | As a developer, I want an `LlmClient` interface with an `OpenAiLlmClient` implementation so that the LLM provider can be swapped without changing business logic. | 3 | S3 |
| E5-S5 | As a developer, I want the raw LLM JSON response parsed into a typed `RecommendationResult` Java object (with validation) so that downstream services consume structured data. | 5 | S4 |
| E5-S6 | As a developer, I want `ai-service` to publish a `plan.ready` Kafka event containing the `RecommendationResult` after a successful LLM call so that planning-service and notification-service are notified. | 3 | S4 |
| E5-S7 | As a developer, I want configurable retry logic (3 retries with exponential backoff) for LLM API calls so that transient failures do not cause plan failures. | 5 | S4 |

**Epic E5 Total: 34 points**

---

### Epic E6 – Caching & Semantic Search

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E6-S1 | As a developer, I want `ai-service` to check Redis for a cached recommendation before calling the LLM so that identical or near-identical requests are served instantly and cheaply. | 5 | S4 |
| E6-S2 | As a developer, I want a deterministic cache key generated from the normalised preference payload so that cache hits work reliably. | 3 | S4 |
| E6-S3 | As a developer, I want pgvector (or Pinecone) integrated in `ai-service` to store text embeddings of preference payloads so that semantic similarity lookups are possible. | 8 | S4 |
| E6-S4 | As a developer, I want a cosine-similarity threshold check against stored embeddings so that semantically similar (but not identical) requests reuse existing recommendations, reducing LLM cost. | 8 | S5 |
| E6-S5 | As a developer, I want cache TTL and similarity threshold values externalised to the Config Server so that they can be adjusted without redeployment. | 2 | S5 |

**Epic E6 Total: 26 points**

---

### Epic E7 – Frontend – Auth & Shell

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E7-S1 | As a developer, I want the React 18 + Vite project scaffolded with TailwindCSS, shadcn/ui, Redux Toolkit, RTK Query, and React Router v6 so that the frontend stack is ready. | 5 | S5 |
| E7-S2 | As a new user, I want a registration page (email, full name, password, confirm password with validation) so that I can create an account from the browser. | 5 | S5 |
| E7-S3 | As a registered user, I want a login page (email, password) that stores the JWT in memory (and refresh token in an `httpOnly` cookie) so that I can authenticate securely. | 5 | S5 |
| E7-S4 | As an authenticated user, I want protected routes that redirect unauthenticated users to `/login` so that private pages are inaccessible without a valid session. | 3 | S5 |
| E7-S5 | As a developer, I want an RTK Query API slice that handles JWT attachment and automatic token refresh on 401 responses so that auth is transparent to feature code. | 5 | S5 |
| E7-S6 | As an authenticated user, I want a top navigation bar with my name, a link to the dashboard, and a logout button so that I can navigate the app easily. | 3 | S5 |
| E7-S7 | As an authenticated user, I want a dashboard page listing my saved plans (name, status badge, created date) with an empty-state illustration so that I can manage my trips. | 5 | S6 |
| E7-S8 | As a developer, I want the frontend deployed via a Docker container (Nginx) and included in `docker-compose.yml` so that it runs alongside the backend services locally. | 3 | S6 |

**Epic E7 Total: 34 points** *(split S5–S6)*

---

### Epic E8 – Frontend – Preference Wizard

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E8-S1 | As a user, I want a multi-step wizard container with a progress indicator (4 steps) so that submitting preferences feels guided and not overwhelming. | 5 | S6 |
| E8-S2 | As a user, I want Step 1 (Travel Dates & Duration) with a date-range picker and auto-calculated duration so that I can specify when I want to travel. | 5 | S6 |
| E8-S3 | As a user, I want Step 2 (Budget) with currency selector, amount input, and a visual budget slider so that I can define my spending limit clearly. | 3 | S6 |
| E8-S4 | As a user, I want Step 3 (Preferences) with multi-select chips for activities, a climate dropdown, a travel style toggle, group size stepper, and origin city autocomplete so that I can describe my ideal vacation. | 8 | S6 |
| E8-S5 | As a user, I want Step 4 (Confirm & Generate) showing a summary card of all selected preferences and a prominent "Generate Plan" button so that I can review before submitting. | 3 | S6 |
| E8-S6 | As a developer, I want the wizard to submit to `POST /api/plans` via RTK Query and transition to the loading/itinerary page on success so that the data reaches the backend. | 5 | S6 |
| E8-S7 | As a user, I want per-step client-side validation with inline error messages and disabled Next button when the step is incomplete so that I cannot submit invalid data. | 3 | S6 |

**Epic E8 Total: 32 points**

---

### Epic E9 – Frontend – Itinerary View & Streaming

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E9-S1 | As a developer, I want a STOMP-over-SockJS WebSocket client set up in the React app (auto-connecting after plan submission) so that streaming updates can be received from the gateway. | 8 | S7 |
| E9-S2 | As a developer, I want the `gateway-service` to proxy WebSocket connections to `ai-service` so that the frontend has a single connection point. | 5 | S7 |
| E9-S3 | As a user, I want a loading screen with a pulsing animation and status message ("AI is crafting your itinerary…") while waiting for recommendations so that I know the system is working. | 3 | S7 |
| E9-S4 | As a user, I want itinerary content to render progressively as tokens stream in (similar to ChatGPT) so that I get immediate feedback without waiting for the full response. | 8 | S7 |
| E9-S5 | As a user, I want 3 destination cards (with a hero image, country flag, match score badge, and a brief reason) so that I can compare options at a glance. | 5 | S7 |
| E9-S6 | As a user, I want a day-by-day itinerary accordion for each destination so that I can expand the schedule I am interested in. | 5 | S7 |
| E9-S7 | As a user, I want a cost breakdown table (flights, accommodation, food, activities, total) per destination so that I can evaluate affordability. | 3 | S7 |
| E9-S8 | As a user, I want an embedded Google/Mapbox map centred on the recommended destination so that I can visually orient myself. | 5 | S8 |
| E9-S9 | As a user, I want Save and Share buttons on the itinerary page (Save stores the plan, Share copies a deep link) so that I can bookmark or distribute my plan. | 3 | S8 |

**Epic E9 Total: 45 points** *(split S7–S8)*

### Epic E10 – Notification System

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E10-S1 | As a developer, I want `notification-service` to consume the `plan.ready` Kafka event so that it knows when to send a notification. | 3 | S8 |
| E10-S2 | As a user, I want to receive an email when my travel plan is ready, containing a link to view the itinerary, so that I am notified even if I have left the browser. | 5 | S8 |
| E10-S3 | As a developer, I want a Thymeleaf or HTML email template for the plan-ready notification so that the email is visually consistent with the app's branding. | 3 | S8 |
| E10-S4 | As a developer, I want the SMTP credentials stored in the Config Server (not in source code) so that sensitive credentials are not leaked. | 2 | S8 |
| E10-S5 | As a developer, I want notification-service unit-tested with a mocked `JavaMailSender` so that email logic is verified without sending real emails. | 3 | S8 |

**Epic E10 Total: 16 points**

---

### Epic E11 – Security Hardening

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E11-S1 | As a developer, I want Redis-backed request rate limiting configured in the API Gateway (100 req/min per user, 20 req/min per anonymous IP) so that the system is protected against abuse. | 5 | S2 |
| E11-S2 | As a developer, I want `@PreAuthorize("@userSecurity.isOwner(#userId)")` checks on all planning-service endpoints that access user-specific data so that users cannot access each other's plans. | 5 | S5 |
| E11-S3 | As a developer, I want all API keys (OpenAI, SMTP, etc.) loaded exclusively from environment variables / Spring Cloud Config so that secrets are never committed to source code. | 3 | S0 |
| E11-S4 | As a developer, I want a global exception handler (`@ControllerAdvice`) in each service that returns consistent RFC 7807 `ProblemDetail` responses so that error responses never leak stack traces. | 3 | S2 |
| E11-S5 | As a developer, I want HTTPS enforced at the gateway level (TLS termination) and HTTP-to-HTTPS redirect configured so that data in transit is encrypted. | 5 | S9 |

**Epic E11 Total: 21 points**

---

### Epic E12 – Testing & Quality Assurance

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E12-S1 | As a developer, I want JUnit 5 + Mockito unit tests covering the service layer of `user-service` (register, login, refresh, profile) so that core auth logic is regression-protected. | 5 | S9 |
| E12-S2 | As a developer, I want JUnit 5 + Mockito unit tests covering `planning-service` (preference validation, status transitions, Kafka publish) so that plan orchestration logic is verified. | 5 | S9 |
| E12-S3 | As a developer, I want unit tests for `ai-service` covering `PromptBuilder`, `ResponseParser`, cache key logic, and `LlmClient` contract so that AI plumbing is reliable. | 5 | S9 |
| E12-S4 | As a developer, I want Spring Boot integration tests using Testcontainers (PostgreSQL, Redis, Kafka) for `user-service` and `planning-service` so that the full request lifecycle is covered. | 8 | S9 |
| E12-S5 | As a developer, I want Vitest + React Testing Library component tests for the preference wizard, itinerary view, and auth pages so that frontend logic is regression-protected. | 5 | S9 |
| E12-S6 | As a developer, I want Playwright E2E tests covering the happy path (register → login → submit preferences → view itinerary → save plan) so that the most critical user journey is always verified. | 8 | S9 |
| E12-S7 | As a developer, I want a Gatling load test simulating 100 concurrent users submitting plans so that the system's performance baseline is documented before go-live. | 5 | S9 |

**Epic E12 Total: 41 points**

---

### Epic E13 – Production Deployment & CI/CD

| Story ID | User Story | Points | Sprint |
|----------|-----------|--------|--------|
| E13-S1 | As a developer, I want a `Dockerfile` for each Spring Boot service (multi-stage build, non-root user, JRE 21 slim base) so that images are small and secure. | 5 | S9 |
| E13-S2 | As a developer, I want a `Dockerfile` for the React frontend (Vite build + Nginx serve) so that the frontend is containerised consistently. | 3 | S9 |
| E13-S3 | As a developer, I want Kubernetes `Deployment` + `Service` + `ConfigMap` manifests for every service in the `k8s/` directory so that the system can be deployed to any K8s cluster. | 8 | S9 |
| E13-S4 | As a developer, I want a Helm chart wrapping all K8s manifests with environment-specific value files (`values-dev.yaml`, `values-prod.yaml`) so that deployments are parameterised. | 8 | S9 |
| E13-S5 | As a developer, I want a GitHub Actions CD workflow that builds Docker images on merge to `main`, pushes them to a container registry (ECR/GCR), and triggers a Helm upgrade so that deployments are automated. | 8 | S9 |
| E13-S6 | As a developer, I want Prometheus metrics endpoints (`/actuator/prometheus`) enabled on all services and a Grafana dashboard provisioned so that system health is observable in production. | 5 | S9 |

**Epic E13 Total: 37 points**

---

## 4. Sprint Plan

> Each sprint is 2 weeks. The team targets **35–40 story points** per sprint.  
> Sprints are ordered by dependency: infrastructure first, then backend, then frontend, then testing and deployment.

---

### Sprint 0 – Foundation & Infrastructure
**Goal:** Every service skeleton runs locally via `docker compose up`. CI pipeline is green.  
**Capacity:** 41 points *(slightly above target to account for one-time setup overhead)*

| Story | Title | Points |
|-------|-------|--------|
| E1-S1 | Monorepo directory structure | 3 |
| E1-S2 | Discovery server (Eureka) scaffold | 3 |
| E1-S3 | Config server scaffold | 3 |
| E1-S4 | Gateway service skeleton | 3 |
| E1-S5 | All four domain service skeletons + health endpoints | 5 |
| E1-S6 | docker-compose.yml (all services + infra) | 8 |
| E1-S7 | GitHub Actions CI workflow | 5 |
| E1-S8 | README with local setup guide | 3 |
| E1-S9 | Flyway migration support in user & planning service | 5 |
| E11-S3 | API key management via Config Server | 3 |
| **Sprint 0 Total** | | **41** |

---

### Sprint 1 – User Authentication
**Goal:** A user can register, log in, refresh their token, and view/edit their profile via the API.  
**Capacity:** 37 points

| Story | Title | Points |
|-------|-------|--------|
| E2-S1 | Register endpoint (`POST /api/users/register`) | 5 |
| E2-S2 | Login endpoint + JWT issuance (`POST /api/users/login`) | 8 |
| E2-S3 | JWT refresh token endpoint | 5 |
| E2-S4 | Get profile endpoint (`GET /api/users/profile`) | 3 |
| E2-S5 | Update profile endpoint (`PUT /api/users/profile`) | 3 |
| E2-S6 | Spring Security config in user-service | 5 |
| E2-S7 | JWT validation filter in gateway-service | 8 |
| **Sprint 1 Total** | | **37** |

---

### Sprint 2 – Plan API, Gateway Hardening & Kafka Topics
**Goal:** A user can submit travel preferences and retrieve plan records. The gateway enforces rate limiting. Kafka topics exist.  
**Capacity:** 38 points

| Story | Title | Points |
|-------|-------|--------|
| E3-S1 | Submit preferences endpoint (`POST /api/plans`) | 5 |
| E3-S2 | DB migration for `travel_preferences` + `plan_recommendations` | 3 |
| E3-S3 | Get plan by ID (`GET /api/plans/{planId}`) | 3 |
| E3-S4 | List user plans (`GET /api/plans/user/{userId}`) | 3 |
| E3-S5 | Save/bookmark plan (`PUT /api/plans/{planId}/save`) | 3 |
| E3-S6 | Delete plan (`DELETE /api/plans/{planId}`) | 2 |
| E3-S7 | Request validation with custom date-range constraint | 5 |
| E4-S1 | Kafka topics provisioned (plan.requested, plan.ready, DLQs) | 3 |
| E4-S2 | Planning service Kafka producer (plan.requested) | 5 |
| E11-S1 | Rate limiting filter in gateway (Redis-backed) | 5 |
| E11-S4 | Global exception handler (RFC 7807 ProblemDetail) | 3 |
| **Sprint 2 Total** | | **40** |

---

### Sprint 3 – AI Service Core (Kafka Consumer + LLM Call)
**Goal:** End-to-end flow: preference submitted → Kafka event → LLM called → plan.ready published (no caching yet).  
**Capacity:** 37 points

| Story | Title | Points |
|-------|-------|--------|
| E4-S3 | Planning service Kafka consumer (plan.ready) | 5 |
| E4-S4 | DLQ handling for both Kafka consumers | 5 |
| E4-S5 | Kafka config externalised to Config Server | 3 |
| E5-S1 | AI service Kafka consumer (plan.requested) | 5 |
| E5-S2 | PromptBuilder component | 5 |
| E5-S3 | Spring AI OpenAiChatModel integration | 8 |
| E5-S4 | LlmClient interface + OpenAiLlmClient implementation | 3 |
| **Sprint 3 Total** | | **34** |

---

### Sprint 4 – AI Response Handling & Redis Cache
**Goal:** AI response is parsed into typed objects, published to Kafka, and Redis caching is active.  
**Capacity:** 37 points

| Story | Title | Points |
|-------|-------|--------|
| E5-S5 | LLM JSON response parser (→ RecommendationResult) | 5 |
| E5-S6 | AI service publishes plan.ready Kafka event | 3 |
| E5-S7 | Retry logic (3 retries, exponential backoff) for LLM calls | 5 |
| E6-S1 | Redis cache check before LLM call | 5 |
| E6-S2 | Deterministic cache key generation | 3 |
| E6-S3 | pgvector / Pinecone embedding storage integration | 8 |
| E11-S2 | @PreAuthorize ownership checks in planning-service | 5 |
| **Sprint 4 Total** | | **34** |

---

### Sprint 5 – Semantic Search & Frontend Shell
**Goal:** Semantic similarity reuse is live. React app scaffolded with auth pages and protected routes.  
**Capacity:** 37 points

| Story | Title | Points |
|-------|-------|--------|
| E6-S4 | Cosine-similarity threshold check for embedding reuse | 8 |
| E6-S5 | Cache TTL and similarity threshold in Config Server | 2 |
| E7-S1 | React + Vite + TailwindCSS + Redux Toolkit scaffold | 5 |
| E7-S2 | Registration page | 5 |
| E7-S3 | Login page + JWT/cookie storage | 5 |
| E7-S4 | Protected routes + redirect to /login | 3 |
| E7-S5 | RTK Query API slice (JWT attach + auto-refresh) | 5 |
| E7-S6 | Top navigation bar | 3 |
| **Sprint 5 Total** | | **36** |

---

### Sprint 6 – Dashboard & Preference Wizard
**Goal:** User can log in, see their dashboard, and submit travel preferences through the wizard.  
**Capacity:** 38 points

| Story | Title | Points |
|-------|-------|--------|
| E7-S7 | Dashboard page (saved plans list + empty state) | 5 |
| E7-S8 | Frontend Dockerfile + docker-compose integration | 3 |
| E8-S1 | Multi-step wizard container + progress indicator | 5 |
| E8-S2 | Step 1 – Travel Dates & Duration (date-range picker) | 5 |
| E8-S3 | Step 2 – Budget (currency selector + slider) | 3 |
| E8-S4 | Step 3 – Preferences (activities, climate, style, group, origin) | 8 |
| E8-S5 | Step 4 – Confirm & Generate summary card | 3 |
| E8-S6 | Wizard submit to POST /api/plans via RTK Query | 5 |
| E8-S7 | Per-step client-side validation + inline errors | 3 |
| **Sprint 6 Total** | | **40** |

---

### Sprint 7 – Itinerary View & Real-Time Streaming
**Goal:** After submitting preferences, the user watches the AI itinerary stream in progressively.  
**Capacity:** 37 points

| Story | Title | Points |
|-------|-------|--------|
| E9-S1 | STOMP/SockJS WebSocket client in React | 8 |
| E9-S2 | Gateway WebSocket proxy to ai-service | 5 |
| E9-S3 | Loading screen with animation and status messages | 3 |
| E9-S4 | Progressive / streaming itinerary render (token-by-token) | 8 |
| E9-S5 | 3 destination cards (hero image, flag, match score, reason) | 5 |
| E9-S6 | Day-by-day itinerary accordion per destination | 5 |
| E9-S7 | Cost breakdown table per destination | 3 |
| **Sprint 7 Total** | | **37** |

---

### Sprint 8 – Map, Share, Save & Notifications
**Goal:** Itinerary view is fully polished. Users receive email notifications when plans are ready.  
**Capacity:** 24 points *(intentionally lighter sprint — buffer for frontend polish, bug fixes from S7, and E2E integration testing)*

| Story | Title | Points |
|-------|-------|--------|
| E9-S8 | Embedded map (Google Maps / Mapbox) on itinerary page | 5 |
| E9-S9 | Save and Share buttons on itinerary page | 3 |
| E10-S1 | Notification service Kafka consumer (plan.ready) | 3 |
| E10-S2 | Email notification with itinerary deep link | 5 |
| E10-S3 | HTML email template (Thymeleaf) | 3 |
| E10-S4 | SMTP credentials in Config Server | 2 |
| E10-S5 | Notification service unit tests | 3 |
| **Sprint 8 Total** | | **24** *(intentionally lighter – buffer for frontend polish and bug fixes from S7)* |

---

### Sprint 9 – Testing, Security, Deployment & CI/CD
**Goal:** Full test coverage across all services. Kubernetes deployment ready. Production CD pipeline live.  
**Capacity:** 83 points *(parallel tracks: one team track on testing, one on infrastructure/deployment)*

| Story | Title | Points |
|-------|-------|--------|
| E11-S5 | HTTPS / TLS enforcement at gateway | 5 |
| E12-S1 | Unit tests – user-service | 5 |
| E12-S2 | Unit tests – planning-service | 5 |
| E12-S3 | Unit tests – ai-service | 5 |
| E12-S4 | Integration tests with Testcontainers | 8 |
| E12-S5 | React component tests (Vitest + Testing Library) | 5 |
| E12-S6 | Playwright E2E tests (happy path) | 8 |
| E12-S7 | Gatling load test (100 concurrent users) | 5 |
| E13-S1 | Dockerfiles for all Spring Boot services | 5 |
| E13-S2 | Frontend Dockerfile (Vite build + Nginx) | 3 |
| E13-S3 | Kubernetes manifests (Deployment, Service, ConfigMap) | 8 |
| E13-S4 | Helm chart + values-dev.yaml / values-prod.yaml | 8 |
| E13-S5 | GitHub Actions CD workflow | 8 |
| E13-S6 | Prometheus metrics + Grafana dashboard | 5 |
| **Sprint 9 Total** | | **83** *(split into two parallel tracks: testing and infra/deployment)* |

---

## 5. Sprint Velocity Summary

| Sprint | Focus | Story Points | Cumulative |
|--------|-------|-------------|-----------|
| Sprint 0 | Foundation & Infrastructure | 41 | 41 |
| Sprint 1 | User Authentication | 37 | 78 |
| Sprint 2 | Plan API + Gateway + Kafka | 40 | 118 |
| Sprint 3 | AI Service Core | 34 | 152 |
| Sprint 4 | AI Response Handling + Redis | 34 | 186 |
| Sprint 5 | Semantic Search + Frontend Shell | 36 | 222 |
| Sprint 6 | Dashboard + Preference Wizard | 40 | 262 |
| Sprint 7 | Itinerary + Streaming | 37 | 299 |
| Sprint 8 | Map, Save, Notify | 24 | 323 |
| Sprint 9 | Testing + Deployment (parallel tracks) | 83 | 406 |

\* Sprint 9 covers two parallel work tracks (testing and infrastructure/deployment) and may be split into two separate 2-week sprints for smaller teams.

---

## 6. Definition of Ready (DoR)

A story is ready to be pulled into a sprint only when:
- [ ] Acceptance criteria are written and agreed upon by the team
- [ ] Dependencies (other stories or infrastructure) are complete or scheduled
- [ ] Technical approach is understood (no open architectural blockers)
- [ ] UI designs / wireframes are available (for frontend stories)
- [ ] Story points have been estimated via team consensus (Planning Poker)

---

## 7. Definition of Done (DoD)

A story is done only when **all** of the following are true:
- [ ] Code is peer-reviewed and merged to the feature branch
- [ ] Unit tests written and passing (≥ 80 % line coverage for new code)
- [ ] Integration / component tests updated if applicable
- [ ] No new security vulnerabilities introduced (OWASP checks pass)
- [ ] API changes documented (OpenAPI / Swagger updated)
- [ ] Feature tested locally end-to-end via `docker compose up`
- [ ] CI pipeline is green
- [ ] Acceptance criteria verified by the team or product owner

---

## 8. Key Milestones

| Milestone | Sprint | Description |
|-----------|--------|-------------|
| 🏗️ Local stack running | End of S0 | `docker compose up` starts all services |
| 🔐 Auth complete | End of S1 | Register, login, JWT flow working |
| 📋 Plan API live | End of S2 | Preferences can be submitted and stored |
| 🤖 AI E2E flow | End of S3 | Preference → LLM → plan.ready round trip |
| ⚡ Caching live | End of S4 | Redis + semantic similarity reuse active |
| 🖥️ UI Auth live | End of S5 | Login, register, protected routes in browser |
| 🧙 Wizard live | End of S6 | Full preference wizard submitting to backend |
| 🌊 Streaming itinerary | End of S7 | AI itinerary streams into the browser |
| 📧 Notifications live | End of S8 | Email sent when plan is ready |
| 🚀 Production launch | End of S9 | All tests green, deployed to K8s |
