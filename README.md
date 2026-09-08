# Culture Quest Lite — Back-End

REST API for a gamified cultural exploration platform. Users follow curated routes around cultural hotspots, check in at real locations to earn points and level up, share stories and posts, and redeem rewards from partner businesses. Partners run vouchers and subscriptions; curators moderate submitted content.

**My role:** Backend developer — identity and access management, API design, database schema, third-party integrations, and the deployment pipeline.

---

## Features

- **Identity & access management** — Keycloak with OAuth2/OIDC, social login, and fine-grained role/permission administration
- **Exploration & check-in** — location-based check-in at cultural hotspots with a configurable radius policy, progress tracking per route
- **Custom routes** — users build their own routes; travel time and distance calculated through the Goong Maps Distance Matrix API
- **Gamification** — points and XP, levels, reward transactions, and a weekly leaderboard on a scheduled job
- **Group quests** — participants join a route together and progress as a group
- **Social** — posts, stories, reviews, tags, and notifications
- **Content moderation** — curator review workflow with an AI moderation assist (Spring AI) and audit logging
- **Partners & monetization** — partner dashboards, voucher issuing, partner subscriptions, and premium user subscriptions
- **Payments** — PayOS integration with a webhook handler for asynchronous payment status
- **Realtime** — WebSocket channel for live location updates

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Language | Java 21 |
| Framework | Spring Boot 3, Spring MVC, Spring Security (OAuth2 Resource Server), Spring Data JPA, AOP, WebSocket |
| Identity | Keycloak (OAuth2 / OIDC), Keycloak Admin Client |
| Database | PostgreSQL with Hibernate Spatial (geospatial queries) |
| Cache | Redis (Spring Cache, Lettuce + commons-pool2) |
| AI | Spring AI, OpenAI models (content moderation) |
| Integrations | PayOS, Goong Maps, Firebase Admin, AWS S3, Spring Mail |
| Docs & Ops | springdoc-openapi (Swagger), Spring Actuator |
| DevOps | Docker, Docker Compose, GitHub Actions |

---

## Architecture

Modular monolith — the codebase is split by business domain, each module self-contained with its own controller, service, repository, entity, DTO, and mapper:

```
org.sep490.backend/
├── config/          # keycloak, security, redis, s3, payos, goong, ai, websocket, firebase
├── common/          # shared exceptions, filters, utilities
└── module/
    ├── authentication/   # login, tokens
    ├── authorization/    # roles and permissions
    ├── user/             # profiles
    ├── content/          # hotspots, routes, media, tags
    ├── exploration/      # check-ins, route progress, saved routes
    ├── groupquest/       # group routes and participants
    ├── planner/          # custom route planning
    ├── gamification/     # points, XP, levels, leaderboard, rewards
    ├── social/           # posts, stories, reviews
    ├── partner/          # partner dashboard, vouchers, subscriptions
    ├── curator/          # content moderation workflow
    ├── notification/     # in-app notifications
    └── admin/            # admin dashboard, audit log
```

Cross-module side effects run through Spring application events and listeners (for example, a completed check-in publishes an event that the gamification module consumes to award points), so modules stay decoupled.

---

## Getting Started

### Prerequisites
- Java 21+
- Docker & Docker Compose

### Run locally

```bash
git clone https://github.com/culture-quest-lite/Back-End.git
cd Back-End

# copy the environment template and fill in your values
cp .env.example .env

# starts PostgreSQL, Keycloak, Redis, and the application
docker compose up -d
```

The API will be available at `http://localhost:8080`.

The Keycloak realm is imported automatically from `keycloak/realm-export.json`. SQL migrations live in `migration/`.

### Environment variables

| Variable | Description |
| :--- | :--- |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | PostgreSQL connection |
| `KEYCLOAK_*` | Realm, client ID/secret, and issuer URI |
| `REDIS_HOST`, `REDIS_PORT` | Redis connection |
| `PAYOS_*` | PayOS client credentials and checksum key |
| `GOONG_API_KEY` | Goong Maps distance matrix |
| `OPENAI_API_KEY` | Model access for content moderation |
| `AWS_*` | S3 bucket credentials and region |
| `MAIL_*` | SMTP settings for transactional email |

---

## API documentation

Swagger UI: `http://localhost:8080/swagger-ui.html`

---

## Deployment

CI/CD runs on GitHub Actions (`.github/workflows/deploy.yml`): the workflow builds the JAR, packages it into a Docker image, and deploys the updated stack.
