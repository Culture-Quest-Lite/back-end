<img width="2762" height="3211" alt="ERD-Physical_v2 drawio" src="https://github.com/user-attachments/assets/f9423133-87a6-457e-880c-132e929eae0f" /># Culture Quest Lite — Back-End

REST API for a gamified cultural exploration platform. Users follow curated routes around cultural hotspots, check in at real locations to earn points and level up, share stories and posts, and redeem rewards from partner businesses. Partners run vouchers and subscriptions; curators moderate submitted content.

**My role:** Backend developer — identity and access management, API design, database schema, third-party integrations, and the deployment pipeline.

---

## Highlights

- **Location-based check-in** on PostGIS: each hotspot stores a point, a boundary polygon and its own check-in radius, bounded by a global min/max radius policy.
- **Payment-safe billing**: PayOS checkout with webhook signature verification and idempotent processing, so a repeated callback never activates a subscription twice.
- **Fine-grained authorization**: Keycloak (OAuth2/OIDC, Google and Facebook login) plus per-role default permissions and per-user grants with expiry.
- **Redis caching with graceful fallback**: hot reads (leaderboard, dashboards, map distances) are cached; if Redis is unavailable, requests fall back to the database instead of failing. In a JMeter test with 100,000 simulated users, leaderboard response time dropped from about 90 ms to 8 ms.
- **AI-assisted moderation**: Spring AI scores submitted content for cultural relevance before it reaches a curator.
- **Automated delivery**: GitHub Actions builds a Docker image, pushes it to GitHub Container Registry and deploys it to the production server over SSH.

---

## Features

- **Identity & access management** — Keycloak with OAuth2/OIDC, social login, and fine-grained role/permission administration
- **Exploration & check-in** — location-based check-in at cultural hotspots with a configurable radius policy, progress tracking per route
- **Custom routes** — users build their own routes; travel time and distance calculated through the Goong Maps Distance Matrix API
- **Gamification** — points and XP, levels, reward transactions, and a weekly leaderboard on a scheduled job
- **Group quests** — participants join a route together and progress as a group
- **Social** — posts, stories, reviews, tags, follows and notifications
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
| Identity | Keycloak 25 (OAuth2 / OIDC), Keycloak Admin Client |
| Database | PostgreSQL 16 + PostGIS, Hibernate Spatial |
| Cache | Redis 7 (Spring Cache, Lettuce + commons-pool2) |
| AI | Spring AI, OpenAI models (content moderation) |
| Integrations | PayOS, Goong Maps, Firebase Admin (push notifications), AWS S3, Spring Mail |
| Mapping & boilerplate | MapStruct, Lombok |
| Docs & Ops | springdoc-openapi (Swagger), Spring Actuator |
| Testing | JUnit 5, Mockito |
| DevOps | Docker, Docker Compose, GitHub Actions, GitHub Container Registry, AWS |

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
    ├── user/             # profiles, premium subscription
    ├── content/          # hotspots, routes, stories, media, tags
    ├── exploration/      # check-ins, route progress, saved routes
    ├── groupquest/       # group routes and participants
    ├── planner/          # custom route planning
    ├── gamification/     # points, XP, levels, leaderboard, rewards
    ├── social/           # posts, reviews
    ├── partner/          # partner dashboard, vouchers, subscriptions
    ├── curator/          # content moderation workflow
    ├── notification/     # in-app and push notifications
    └── admin/            # admin dashboard, audit log
```

Cross-module side effects run through Spring application events and listeners (for example, a completed check-in publishes an event that the gamification module consumes to award points), so modules stay decoupled.

Time-based work runs on scheduled jobs: weekly leaderboard reset, voucher, partner and premium expiry, clean-up of temporary content, and notification lifecycle.

---

## Database

PostgreSQL with the PostGIS extension, **39 tables** grouped by domain.

[![Physical ERD](docs/erd.png)
](https://app.diagrams.net/#G17i2JYB1rzHuXSxJSVlbu26fRJLC2Lqxe#%7B%22pageId%22%3A%22u6paaT1F_XTcOeAZGZjl%22%7D)

![Uploading ERD-Physical_v2.drawio.png…]()

### Tables by domain

| Domain | Tables | Purpose |
| :--- | :--- | :--- |
| Users & access | `users`, `permissions`, `role_permissions`, `user_permissions`, `user_follows` | Accounts linked to Keycloak (`keycloak_user_id`), roles (Explorer, Curator, Partner, Admin), default permissions per role and per-user grants with expiry |
| Content | `hotspots`, `routes`, `stories`, `tags`, `medias` | Cultural places, curated or custom routes, ordered stops with narrative and audio script, tags and media files |
| Exploration | `user_hotspot_progress`, `route_participants`, `saved_routes`, `check_in_radius_config` | Check-ins with the user's location and points/XP earned, progress on each route, bookmarks, global radius policy |
| Planning & groups | `user_plan`, `plan_hotspot`, `groups`, `group_participants` | Personal trip plans with ordered stops; group quests with leader/member roles and join approval |
| Social | `posts`, `post_actions`, `post_hotspot`, `post_route`, `post_tags`, `reviews`, `review_actions`, `notifications` | Posts (with shares), likes/comments/reports, ratings and reviews, in-app notifications |
| Gamification | `levels`, `level_progress`, `reward_transactions` | Level thresholds by XP, unlock history, ledger of every point and XP change |
| Partners & vouchers | `partner_info`, `partner_approval`, `vouchers`, `voucher_usages` | Partner shops with location and documents, approval workflow, vouchers redeemed with points |
| Billing | `subscription_plan`, `plan_rules`, `invoices`, `subscription_usages`, `system_transactions` | Partner and premium plans, PayOS invoices, usage quotas per billing cycle, payment and refund log |
| Audit | `audit_logs` | Who changed what (old and new value, endpoint, IP address) |

### Core relationships

```mermaid
erDiagram
    users ||--o{ routes : creates
    users ||--o{ user_hotspot_progress : "checks in"
    users ||--o{ route_participants : joins
    users ||--o{ reviews : writes
    users ||--o{ posts : writes
    users ||--o{ reward_transactions : earns
    users }o--|| levels : "current level"
    routes ||--o{ stories : "ordered stops"
    hotspots ||--o{ stories : "featured in"
    hotspots ||--o{ user_hotspot_progress : "checked in at"
    routes ||--o{ route_participants : "tracked by"
    groups ||--o{ group_participants : has
    users ||--o{ partner_info : owns
    partner_info ||--o{ vouchers : issues
    vouchers ||--o{ voucher_usages : "redeemed as"
    subscription_plan ||--o{ invoices : "billed as"
    partner_info ||--o{ invoices : pays
    invoices ||--o{ subscription_usages : "quota of"
```

### Design decisions

- **Geospatial data** — `hotspots.location` (POINT) and `hotspots.boundary` (POLYGON) power distance and in-area queries; partners and vouchers also carry a location for nearby search.
- **A route is an ordered list of stories** — each story links a route to a hotspot with `order_index` and `distance_to_next`, so the same hotspot can appear in many routes with different narratives.
- **One moderation pattern everywhere** — posts, reviews, stories and tags share `status` (PENDING / APPROVED / REJECTED), `moderate_by`, `moderate_at` and `reject_reason`; stories and tags also store the AI `culture_score` and its reason.
- **Temporary content** — hotspots and stories have `content_type` (TEMP / PERMANENT) with `valid_from` / `valid_to` for events and festivals; a scheduled job retires them when they expire.
- **Ledger, not counters** — `reward_transactions` records every point and XP change with the balance after it, so totals on `users` can be checked and rebuilt.
- **Shared media table** — `medias` links to a story, post, review, hotspot or partner through nullable foreign keys instead of one media table per owner.
- **Plan limits as data** — `subscription_plan.config_limit` (JSONB) and `plan_rules` define what each plan allows; `subscription_usages` counts usage against `max_allowed` and resets each cycle.
- **Soft delete** — most entities use a `DELETED` status rather than removing rows, which keeps history and foreign keys intact.

The schema is managed by Hibernate (`ddl-auto: update`); one-off SQL changes live in `migration/`.

---

## Getting Started

### Prerequisites

- Java 21+
- Docker & Docker Compose

### Run locally

```bash
git clone https://github.com/Culture-Quest-Lite/back-end.git
cd back-end

# create a .env file with the variables listed below

# starts PostgreSQL (PostGIS), Keycloak, Redis, and the application
docker compose up -d
```

The API will be available at `http://localhost:${PORT}`.

The Keycloak realm is imported automatically from `keycloak/realm-export.json`.

### Run the tests

```bash
./mvnw test
```

### Environment variables

| Variable | Description |
| :--- | :--- |
| `PORT`, `CORS_ALLOWED_ORIGINS` | Application port and allowed front-end origins |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | PostgreSQL connection |
| `KC_ADMIN`, `KC_ADMIN_PASSWORD`, `KC_HOSTNAME`, `KC_PORT` | Keycloak container |
| `REALM`, `ISSUER_URI`, `IDP_URL`, `CLIENT_ID`, `CLIENT_SECRET`, `ADMIN_REALM`, `ADMIN_CLIENT_ID`, `ADMIN_CLIENT_SECRET` | Keycloak realm, token validation and admin client |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `CACHE_ENABLED` | Redis connection and cache switch |
| `PAYOS_CLIENT_ID`, `PAYOS_API_KEY`, `PAYOS_CHECKSUM_KEY`, `PAYOS_RETURN_URL`, `PAYOS_CANCEL_URL`, `PAYOS_WEBHOOK_URL`, `PAYOS_AUTO_REGISTER_WEBHOOK` | PayOS payments |
| `GOONG_API_KEY`, `GOONG_BASE_URL` | Goong Maps distance matrix |
| `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL` | AI content moderation |
| `CULTURE_GUARD_ENABLED`, `CULTURE_GUARD_PASS_THRESHOLD`, `CULTURE_GUARD_REJECT_THRESHOLD` | Culture-relevance scoring thresholds |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_S3_BUCKET_NAME` | S3 media storage |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` | Transactional email |
| `FIREBASE_SERVICE_ACCOUNT_PATH` | Firebase push notifications |
| `MOBILE_DEEP_LINK_SCHEME`, `MOBILE_RESET_PASSWORD_LINK` | Links back into the mobile app |
| `PERMISSION_SEED_ENABLED` | Seed default permissions on start-up |

---

## API documentation

Swagger UI: `http://localhost:${PORT}/swagger-ui.html`

---

## Deployment

CI/CD runs on GitHub Actions (`.github/workflows/deploy.yml`):

1. Build the application and package it into a Docker image.
2. Push the image to GitHub Container Registry.
3. Temporarily allow the runner's IP in the AWS security group, deploy the new image to the production server over SSH, then close SSH access again.
