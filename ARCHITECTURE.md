# TravelAgent – Vacation Planning App: Architecture Plan

## 1. Overview

TravelAgent is an AI-powered vacation planning application that collects traveler preferences (travel dates, duration, budget, and interests) and uses an AI model to recommend the best destinations and itineraries.

The system is built as a set of loosely-coupled **microservices** backed by **Java 21 + Spring Boot 3**, exposed through an **API Gateway**, and consumed by a **React** single-page application. AI capabilities are delegated to a dedicated service that communicates with an LLM provider (e.g. OpenAI GPT-4o or Google Gemini).

---

## 2. High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        React SPA (Frontend)                      │
│  - Preference form   - Destination cards   - Itinerary viewer    │
└───────────────────────────────┬──────────────────────────────────┘
                                │ HTTPS / REST + WebSocket
┌───────────────────────────────▼──────────────────────────────────┐
│                         API Gateway                              │
│   Spring Cloud Gateway  •  JWT auth  •  Rate limiting            │
└──┬─────────────┬────────────────┬──────────────┬─────────────────┘
   │             │                │              │
   ▼             ▼                ▼              ▼
┌──────┐  ┌───────────┐  ┌────────────┐  ┌──────────────┐
│ User │  │  Planning │  │    AI      │  │  Notification│
│Service│  │  Service  │  │  Service  │  │   Service    │
└──────┘  └───────────┘  └────────────┘  └──────────────┘
   │             │                │
   ▼             ▼                ▼
┌──────┐  ┌───────────┐  ┌────────────┐
│Users │  │  Plans DB │  │ Cache/     │
│  DB  │  │(PostgreSQL)│  │ Vector DB  │
│(PG)  │  └───────────┘  │(Redis +    │
└──────┘                  │ Pinecone)  │
                          └────────────┘

          ┌─────────────────────────────┐
          │   Service Discovery         │
          │   (Spring Cloud Eureka)     │
          └─────────────────────────────┘

          ┌─────────────────────────────┐
          │   Config Server             │
          │   (Spring Cloud Config)     │
          └─────────────────────────────┘

          ┌─────────────────────────────┐
          │   Message Broker            │
          │   (Apache Kafka)            │
          └─────────────────────────────┘
```

---

## 3. Microservices Breakdown

### 3.1 API Gateway (`gateway-service`)
| Concern | Detail |
|---------|--------|
| Technology | Spring Cloud Gateway |
| Responsibilities | Route incoming requests, enforce JWT authentication, apply rate limiting, handle CORS |
| Port | 8080 |

All external traffic enters through the gateway. Internal service-to-service calls use Eureka-resolved hostnames over HTTP/gRPC.

---

### 3.2 User Service (`user-service`)
| Concern | Detail |
|---------|--------|
| Technology | Spring Boot 3, Spring Security, JWT |
| Responsibilities | Registration, login, profile management, JWT issuance & refresh |
| Database | PostgreSQL (`users_db`) |
| Port | 8081 |

**Key endpoints:**
```
POST /api/users/register
POST /api/users/login
GET  /api/users/profile
PUT  /api/users/profile
```

---

### 3.3 Planning Service (`planning-service`)
| Concern | Detail |
|---------|--------|
| Technology | Spring Boot 3, Spring Data JPA |
| Responsibilities | Accept and store user travel preferences; orchestrate an AI recommendation request; store and serve saved trip plans |
| Database | PostgreSQL (`plans_db`) |
| Async | Publishes `plan.requested` event to Kafka; consumes `plan.ready` event from AI Service |
| Port | 8082 |

**Key endpoints:**
```
POST /api/plans                  – Submit travel preferences → triggers AI
GET  /api/plans/{planId}         – Fetch a saved plan
GET  /api/plans/user/{userId}    – List all plans for a user
PUT  /api/plans/{planId}/save    – Bookmark a recommended plan
DELETE /api/plans/{planId}       – Delete a plan
```

**Travel Preference payload:**
```json
{
  "userId": "uuid",
  "startDate": "2024-12-20",
  "endDate": "2024-12-30",
  "durationDays": 10,
  "budget": { "amount": 3000, "currency": "USD" },
  "preferences": {
    "climate": "tropical",
    "activities": ["beach", "hiking", "local food"],
    "travelStyle": "budget",
    "groupSize": 2,
    "originCity": "New York"
  }
}
```

---

### 3.4 AI Service (`ai-service`)
| Concern | Detail |
|---------|--------|
| Technology | Spring Boot 3, Spring AI (or REST client to OpenAI / Gemini API) |
| Responsibilities | Consume `plan.requested` Kafka event; build a structured prompt; call the LLM; parse and validate the response; publish `plan.ready` event |
| Cache | Redis (cache recent similar queries); Pinecone / pgvector (store embeddings of past recommendations for similarity search) |
| Port | 8083 |

**Flow inside AI Service:**
1. Receive Kafka message with user preferences.
2. Check Redis cache for a semantically similar recent response.
3. If cache miss, build a prompt using a template (see §6).
4. Call LLM API (streaming preferred for UX).
5. Parse JSON response into `RecommendationResult`.
6. Store embedding in vector DB for future similarity lookups.
7. Publish `plan.ready` to Kafka.

---

### 3.5 Notification Service (`notification-service`)
| Concern | Detail |
|---------|--------|
| Technology | Spring Boot 3, Spring Mail / Twilio |
| Responsibilities | Consume `plan.ready` events; send email or push notification to the user with their itinerary link |
| Port | 8084 |

---

### 3.6 Config Server (`config-server`)
Centralised configuration for all services using Spring Cloud Config backed by a private Git repository.

### 3.7 Discovery Server (`discovery-server`)
Netflix Eureka for service registration and discovery.

---

## 4. Frontend (React)

### Technology Stack
| Layer | Choice |
|-------|--------|
| Framework | React 18 with Vite |
| State management | Redux Toolkit + RTK Query |
| UI components | TailwindCSS + shadcn/ui |
| Routing | React Router v6 |
| Real-time updates | WebSocket (STOMP over SockJS) for streaming AI response |

### Key Pages / Flows
```
/ (Home)
  └─ /login          User Authentication
  └─ /register
  └─ /dashboard      List of saved plans
  └─ /plan/new       Preference Form (Step-by-step wizard)
        Step 1: Travel Dates & Duration
        Step 2: Budget
        Step 3: Preferences (climate, activities, group size, origin city)
        Step 4: Confirm & Generate
  └─ /plan/:planId   Recommendation View
        - Destination cards with photos, rating, highlights
        - Day-by-day itinerary
        - Estimated cost breakdown
        - Map embed
        - Save / Share buttons
```

### Real-Time AI Streaming
When the user submits preferences, the frontend opens a WebSocket connection to the API Gateway. The AI Service streams token-by-token output, and the React app renders the itinerary progressively—similar to how ChatGPT renders responses.

---

## 5. Data Flow – End to End

```
1.  User fills preference form → React
2.  React  POST /api/plans  → API Gateway
3.  Gateway validates JWT → Planning Service
4.  Planning Service saves preference to DB
5.  Planning Service publishes `plan.requested` event → Kafka
6.  AI Service consumes event
7.  AI Service checks Redis cache  ──► cache hit → skip to step 10
8.  AI Service builds prompt and calls LLM API
9.  AI Service saves embedding to vector DB & result to cache
10. AI Service publishes `plan.ready` event → Kafka
11. Planning Service consumes event, updates plan record with recommendations
12. Notification Service consumes event, emails user
13. React (via WebSocket / polling) receives plan ready signal
14. React fetches GET /api/plans/{planId} → renders itinerary
```

---

## 6. AI Prompt Strategy

### Prompt Template (Planning Service → AI Service)

```
You are an expert travel planner. A user wants to plan a vacation with the following details:

- Travel Dates: {startDate} to {endDate} ({durationDays} days)
- Budget: {budget.amount} {budget.currency} (total for {preferences.groupSize} people)
- Origin City: {preferences.originCity}
- Climate Preference: {preferences.climate}
- Preferred Activities: {preferences.activities}
- Travel Style: {preferences.travelStyle}

Suggest 3 best destination options. For each destination provide:
1. Destination name and country
2. Why it matches the user's preferences
3. A day-by-day itinerary
4. Estimated cost breakdown (flights, accommodation, food, activities)
5. Best time to visit notes
6. Top 3 must-see attractions

Respond strictly in the following JSON format:
{
  "recommendations": [
    {
      "rank": 1,
      "destination": "...",
      "country": "...",
      "matchReason": "...",
      "itinerary": [ { "day": 1, "title": "...", "activities": [...] } ],
      "estimatedCost": { "flights": 0, "accommodation": 0, "food": 0, "activities": 0, "total": 0 },
      "mustSeeAttractions": [...],
      "bestTimeToVisit": "..."
    }
  ]
}
```

### LLM Provider Options
| Option | Pros | Cons |
|--------|------|------|
| OpenAI GPT-4o | Best quality, streaming support, function calling | Cost, vendor lock-in |
| Google Gemini 1.5 Pro | Competitive quality, free tier | Slightly less mature ecosystem |
| Ollama (local) | Free, data privacy | Needs GPU server |

**Recommendation:** Start with OpenAI GPT-4o via Spring AI's `OpenAiChatModel`. Abstract behind an interface so the provider can be swapped.

---

## 7. Database Design (Key Tables)

### `users_db` (User Service)
```sql
users (id UUID PK, email, password_hash, full_name, created_at)
```

### `plans_db` (Planning Service)
```sql
travel_preferences (
  id UUID PK,
  user_id UUID,
  start_date DATE,
  end_date DATE,
  duration_days INT,
  budget_amount DECIMAL,
  budget_currency VARCHAR(3),
  preferences JSONB,   -- climate, activities, travel style, group size, origin city
  status VARCHAR(20),  -- PENDING | PROCESSING | READY | FAILED
  created_at TIMESTAMP
)

plan_recommendations (
  id UUID PK,
  preference_id UUID FK → travel_preferences.id,
  recommendations JSONB,  -- full AI response
  created_at TIMESTAMP
)
```

---

## 8. Security

| Concern | Approach |
|---------|----------|
| Authentication | JWT (access token 15 min, refresh token 7 days) issued by User Service |
| Authorisation | Spring Security with method-level `@PreAuthorize` |
| API Keys | AI provider keys stored in Spring Cloud Config / Vault, never in source code |
| HTTPS | TLS termination at API Gateway / load balancer |
| Input validation | `javax.validation` annotations + custom validators in Planning Service |
| Rate limiting | Spring Cloud Gateway `RequestRateLimiter` filter (Redis-backed) |

---

## 9. Infrastructure & Deployment

```
┌─────────────────────────────────────┐
│            Kubernetes Cluster       │
│  ┌────────┐  ┌────────┐  ┌───────┐ │
│  │Gateway │  │User Svc│  │Plan   │ │
│  │Pod     │  │Pod     │  │Svc Pod│ │
│  └────────┘  └────────┘  └───────┘ │
│  ┌────────┐  ┌────────┐  ┌───────┐ │
│  │AI Svc  │  │Notif.  │  │Config │ │
│  │Pod     │  │Svc Pod │  │Server │ │
│  └────────┘  └────────┘  └───────┘ │
│                                     │
│  Managed services (outside cluster):│
│  PostgreSQL (RDS / Cloud SQL)       │
│  Redis (ElastiCache / Memorystore)  │
│  Kafka (MSK / Confluent Cloud)      │
│  Pinecone (vector DB, SaaS)         │
└─────────────────────────────────────┘

CI/CD: GitHub Actions → Docker build → push to ECR/GCR → Helm deploy to K8s
```

### Docker Compose (Local Development)
Each microservice has a `Dockerfile`. A root-level `docker-compose.yml` spins up:
- All 5 Spring Boot services
- PostgreSQL (two databases)
- Redis
- Kafka + Zookeeper
- React dev server (Vite)

---

## 10. Project Repository Structure

```
TravelAgent/
├── gateway-service/          # Spring Cloud Gateway
├── user-service/             # Registration, auth, JWT
├── planning-service/         # Preference collection & plan orchestration
├── ai-service/               # LLM integration & prompt engineering
├── notification-service/     # Email/push notifications
├── config-server/            # Centralised config
├── discovery-server/         # Eureka
├── frontend/                 # React + Vite SPA
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── store/            # Redux slices + RTK Query
│   │   └── api/              # API client
│   └── package.json
├── docker-compose.yml
├── k8s/                      # Kubernetes manifests / Helm charts
└── ARCHITECTURE.md           # This document
```

---

## 11. Implementation Phases

### Phase 1 – Foundation (Weeks 1–2)
- [ ] Set up monorepo structure
- [ ] Scaffold all Spring Boot services with Spring Initializr
- [ ] Configure Eureka discovery server and Config server
- [ ] Scaffold React SPA with Vite + routing
- [ ] Docker Compose for local dev environment
- [ ] CI pipeline (GitHub Actions)

### Phase 2 – Core Features (Weeks 3–5)
- [ ] User Service: registration, login, JWT
- [ ] API Gateway: routing, JWT validation, CORS
- [ ] Planning Service: preference form API, DB schema, Kafka producer
- [ ] React: auth pages, preference wizard

### Phase 3 – AI Integration (Weeks 6–7)
- [ ] AI Service: Kafka consumer, LLM prompt builder, Spring AI integration
- [ ] Streaming WebSocket for real-time AI response to frontend
- [ ] Redis caching of AI responses
- [ ] Vector DB for semantic similarity caching

### Phase 4 – Polish & Notifications (Week 8)
- [ ] Notification Service: email delivery via Spring Mail
- [ ] React: itinerary view, map integration, save/share
- [ ] Rate limiting & security hardening
- [ ] Kubernetes deployment manifests

### Phase 5 – Testing & Launch (Weeks 9–10)
- [ ] Unit tests (JUnit 5, Mockito) for all services
- [ ] Integration tests (Spring Boot Test + Testcontainers)
- [ ] React component tests (Vitest + Testing Library)
- [ ] E2E tests (Playwright)
- [ ] Performance & load testing (Gatling)
- [ ] Production deployment

---

## 12. Technology Summary

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, Redux Toolkit, TailwindCSS, React Router v6 |
| API Gateway | Spring Cloud Gateway |
| Backend services | Java 21, Spring Boot 3, Spring Data JPA |
| AI integration | Spring AI, OpenAI GPT-4o (or Gemini) |
| Messaging | Apache Kafka |
| Databases | PostgreSQL (relational), Redis (cache), Pinecone (vector) |
| Service discovery | Spring Cloud Eureka |
| Config management | Spring Cloud Config |
| Auth | JWT (Spring Security) |
| Containerisation | Docker, Docker Compose |
| Orchestration | Kubernetes + Helm |
| CI/CD | GitHub Actions |
| Testing | JUnit 5, Mockito, Testcontainers, Vitest, Playwright, Gatling |
