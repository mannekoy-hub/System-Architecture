# System Architecture

A complete architecture reference for the **Manman E-commerce** platform: what every part of the system is, why it exists, how it helps, and how developers build, run, scale, secure, and operate it.

> **How to read this document.** Each component is marked with a status:
> **Implemented** means it exists in the current codebase. **Recommended** means it is the next step when traffic or requirements grow. **Optional** means it depends on your needs. Start with Sections 1 to 6 for the big picture, then jump to the section you need.

## Table of contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Architecture at a glance](#2-architecture-at-a-glance)
3. [Requirements and constraints](#3-requirements-and-constraints)
4. [System context](#4-system-context)
5. [Container view](#5-container-view)
6. [Component catalog](#6-component-catalog)
7. [Backend internals](#7-backend-internals)
8. [Request lifecycle](#8-request-lifecycle)
9. [Data architecture](#9-data-architecture)
10. [API design standards](#10-api-design-standards)
11. [Key business flows](#11-key-business-flows)
12. [Security architecture](#12-security-architecture)
13. [Scalability](#13-scalability)
14. [Reliability and failure handling](#14-reliability-and-failure-handling)
15. [Observability](#15-observability)
16. [Environments and configuration](#16-environments-and-configuration)
17. [Deployment architecture](#17-deployment-architecture)
18. [CI/CD pipeline](#18-cicd-pipeline)
19. [Developer workflow](#19-developer-workflow)
20. [Testing strategy](#20-testing-strategy)
21. [Technology decisions](#21-technology-decisions)
22. [Performance guidelines](#22-performance-guidelines)
23. [Operations runbook](#23-operations-runbook)
24. [Roadmap](#24-roadmap)
25. [Production readiness checklist](#25-production-readiness-checklist)
26. [Glossary](#26-glossary)

## 1. Purpose and scope

### What this system does

The platform lets customers browse a product catalog, manage a shopping cart, place orders, and track them, while administrators manage products, categories, and order fulfillment.

### What this document is for

An architecture document is the shared map of the system. It exists so that:

- **New developers** understand the system in an hour instead of a week.
- **Teams** make consistent decisions about where code and data belong.
- **Reviewers** can judge whether a change fits the design.
- **Operators** know how to deploy, monitor, and recover the system.
- **Future you** can remember why a decision was made.

### In scope

Client apps, the backend API, the database, supporting services (cache, queue, storage, search, email, payments), infrastructure, security, observability, and delivery pipelines.

### Out of scope

Visual design, marketing content, and business operations such as warehouse logistics.

### Architectural style

A **modular monolith** with a REST API, backed by a relational database.

| Why this style | Benefit |
| --- | --- |
| One deployable backend | Simple to build, test, debug, and deploy |
| Clear internal layers | Code stays organized and can be split later |
| Relational database | Orders, stock, and money need transactions and integrity |
| Stateless API servers | Easy to scale horizontally by adding copies |

Microservices are deliberately **not** used at this stage. They add network failures, distributed transactions, and operational cost that a small team does not need yet. See [Section 24](#24-roadmap) for when to reconsider.

## 2. Architecture at a glance

```mermaid
flowchart TB
  subgraph Clients
    Mobile["Mobile app<br/>Expo + React Native"]
    Web["Web app<br/>React + Vite"]
    Admin["Admin dashboard"]
  end

  subgraph Edge["Edge layer"]
    DNS["DNS"]
    CDN["CDN<br/>static assets + images"]
    WAF["WAF / TLS termination"]
    LB["Load balancer / reverse proxy"]
  end

  subgraph App["Application layer"]
    API1["API instance 1<br/>Express + TypeScript"]
    API2["API instance 2<br/>Express + TypeScript"]
    Worker["Background worker<br/>jobs and emails"]
  end

  subgraph Data["Data layer"]
    PG[("PostgreSQL<br/>primary")]
    PGR[("PostgreSQL<br/>read replica")]
    Redis[("Redis<br/>cache + queue")]
    S3[("Object storage<br/>product images")]
    Search["Search engine"]
  end

  subgraph External["External services"]
    Pay["Payment provider"]
    Mail["Email provider"]
    Push["Push notifications"]
  end

  subgraph Ops["Operations"]
    Logs["Logs"]
    Metrics["Metrics + alerts"]
    Errors["Error tracking"]
    CI["CI/CD"]
  end

  Mobile --> DNS
  Web --> DNS
  Admin --> DNS
  DNS --> CDN
  DNS --> WAF
  WAF --> LB
  LB --> API1
  LB --> API2
  API1 --> PG
  API2 --> PG
  API1 --> PGR
  API1 --> Redis
  API2 --> Redis
  API1 --> S3
  API1 --> Search
  Redis --> Worker
  Worker --> PG
  Worker --> Mail
  Worker --> Push
  API1 --> Pay
  Pay -.->|"webhooks"| LB
  PG -.-> PGR
  API1 -.-> Logs
  API1 -.-> Metrics
  API1 -.-> Errors
  CI -.->|"deploys"| App
```

### Current state versus target state

| Capability | Current | Target |
| --- | --- | --- |
| Client apps | Mobile (Expo) and web (React) | Same, plus admin dashboard |
| Backend | Single Express API (Implemented) | Multiple identical instances behind a load balancer |
| Database | One PostgreSQL via Prisma (Implemented) | Managed PostgreSQL with replicas and backups |
| Authentication | JWT with roles (Implemented) | Add refresh tokens, email verification, optional OAuth |
| Containers | Docker and Compose (Implemented) | Container platform (Render, Fly.io, ECS, Kubernetes) |
| Cache | None | Redis |
| Background jobs | None | Redis-backed queue and workers |
| File storage | Local `public/` folder | S3-compatible object storage + CDN |
| Search | SQL `contains` | PostgreSQL full-text search, then a search engine |
| Payments | None | Payment provider with webhooks |
| Observability | Request logs (morgan) | Structured logs, metrics, tracing, error tracking, alerts |
| CI/CD | Manual | Automated pipeline |

## 3. Requirements and constraints

### Functional requirements

| ID | Requirement |
| --- | --- |
| F1 | Users can register, log in, and view their profile |
| F2 | Anyone can browse and search products and categories |
| F3 | Customers can manage a cart |
| F4 | Customers can check out and view order history |
| F5 | Admins can manage products, categories, and order status |
| F6 | Orders must never oversell stock |
| F7 | Customers receive order confirmation (Recommended) |
| F8 | Customers can pay online (Recommended) |

### Non-functional requirements

| Quality | Target | How the architecture supports it |
| --- | --- | --- |
| Availability | 99.9% (about 8.7 hours of downtime per year) | Stateless instances, health checks, managed database |
| Latency | p95 under 300 ms for reads, under 800 ms for checkout | Indexes, pagination, caching, connection pooling |
| Scalability | 10x traffic growth without redesign | Horizontal scaling, read replicas, cache |
| Data integrity | No lost or duplicated orders, no negative stock | ACID transactions, constraints, idempotency |
| Security | Resist OWASP Top 10 | Validation, hashing, JWT, rate limiting, least privilege |
| Maintainability | New developer productive in days | Layered code, TypeScript, conventions, this document |
| Recoverability | RPO 15 minutes, RTO 1 hour | Point-in-time recovery backups, infrastructure as code |
| Observability | Any incident diagnosable within minutes | Structured logs, metrics, traces, alerts |

> **RPO** (Recovery Point Objective) is how much data you can afford to lose. **RTO** (Recovery Time Objective) is how long you can afford to be down.

### Constraints and assumptions

- Small team, so operational simplicity beats theoretical perfection.
- TypeScript everywhere (clients and backend) to share types and skills.
- PostgreSQL is the single source of truth. Other stores (cache, search) are rebuildable copies.
- Money is stored as exact decimals, never floating point.

## 4. System context

Who and what interacts with the system.

```mermaid
flowchart LR
  Customer(["Customer"])
  AdminUser(["Administrator"])
  Dev(["Developer / DevOps"])

  System["Manman E-commerce Platform"]

  Payment["Payment provider"]
  Email["Email service"]
  PushSvc["Push notification service"]
  Carrier["Shipping carrier<br/>(future)"]

  Customer -->|"browses, buys"| System
  AdminUser -->|"manages catalog + orders"| System
  Dev -->|"deploys, monitors"| System
  System -->|"charges cards"| Payment
  Payment -->|"payment events"| System
  System -->|"sends receipts"| Email
  System -->|"sends alerts"| PushSvc
  System -->|"creates shipments"| Carrier
```

## 5. Container view

The deployable and runnable pieces.

```mermaid
flowchart LR
  subgraph Client devices
    M["Mobile app"]
    W["Browser SPA"]
  end

  subgraph Platform
    P["Reverse proxy<br/>Nginx or Caddy"]
    A["API container<br/>Node.js + Express"]
    J["Worker container<br/>Node.js"]
    D[("PostgreSQL")]
    R[("Redis")]
    O[("Object storage")]
  end

  M -->|"HTTPS JSON"| P
  W -->|"HTTPS JSON"| P
  P --> A
  A -->|"SQL via Prisma"| D
  A -->|"cache, rate limits, enqueue"| R
  A -->|"signed URLs"| O
  J -->|"consume jobs"| R
  J -->|"SQL"| D
```

| Container | Image / runtime | Scales by | Stateful? |
| --- | --- | --- | --- |
| Reverse proxy | Nginx or Caddy | Replicas or managed load balancer | No |
| API | Node 22, Express | Add instances | No |
| Worker | Node 22 | Add instances | No |
| PostgreSQL | postgres 16 | Bigger machine, then replicas | Yes |
| Redis | redis 7 | Bigger machine, then cluster | Yes (cache is disposable) |
| Object storage | S3-compatible | Managed | Yes |

## 6. Component catalog

Every component below lists its **purpose**, **how it helps the system**, and a **recommended technology**.

### 6.1 Client applications

| | |
| --- | --- |
| **Status** | Implemented (mobile), Recommended (web, admin) |
| **Purpose** | The interfaces people use: a React Native app built with Expo for iOS and Android, a React + Vite web app, and an admin dashboard. |
| **How it helps** | Separates presentation from business logic. The API is the single source of truth, so every client gets identical rules and data. Clients can be rebuilt or replaced without touching the backend. |
| **Technology** | Expo, React Native, React, Vite, TypeScript, TanStack Query, Zustand |
| **Rules** | Never trust the client. Validate again on the server. Never store secrets in a client bundle. Store tokens in secure storage (`expo-secure-store` on mobile). |

### 6.2 DNS

| | |
| --- | --- |
| **Status** | Recommended |
| **Purpose** | Translates names like `api.example.com` to server addresses. |
| **How it helps** | Lets you move servers without changing client configuration, and enables failover and traffic routing. |
| **Technology** | Cloudflare, Route 53, or your registrar's DNS |

### 6.3 CDN (Content Delivery Network)

| | |
| --- | --- |
| **Status** | Recommended |
| **Purpose** | Caches static files (images, JS, CSS) on servers close to users worldwide. |
| **How it helps** | Faster page loads, lower bandwidth cost, and less load on your API. Product images are the biggest static payload in e-commerce. |
| **Technology** | Cloudflare, CloudFront, Fastly, Bunny |

### 6.4 WAF and TLS termination

| | |
| --- | --- |
| **Status** | Recommended |
| **Purpose** | A Web Application Firewall filters malicious traffic. TLS termination handles HTTPS encryption. |
| **How it helps** | Blocks common attacks (SQL injection patterns, bots, DDoS) before they reach the app, and keeps traffic encrypted. |
| **Technology** | Cloudflare, AWS WAF, or your host's built-in HTTPS |

### 6.5 Reverse proxy and load balancer

| | |
| --- | --- |
| **Status** | Recommended |
| **Purpose** | Receives all incoming requests and forwards them to healthy API instances. |
| **How it helps** | Spreads load across instances, removes unhealthy ones automatically, enables zero-downtime deploys, adds compression and security headers, and hides internal topology. |
| **Technology** | Nginx, Caddy, Traefik, or a managed cloud load balancer |

Minimal Nginx configuration:

```nginx
upstream api {
    server api1:3000;
    server api2:3000;
}

server {
    listen 80;
    server_name api.example.com;

    gzip on;
    gzip_types application/json text/plain text/css application/javascript;

    client_max_body_size 5m;

    location / {
        proxy_pass http://api;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 30s;
    }
}
```

When running behind a proxy, tell Express to trust it so rate limiting and logs see the real client IP:

```ts
app.set('trust proxy', 1);
```

### 6.6 API server (Express)

| | |
| --- | --- |
| **Status** | Implemented |
| **Purpose** | The backend application. It exposes the REST API, enforces business rules, and talks to the database and other services. |
| **How it helps** | Centralizes all rules (pricing, stock, permissions) in one trusted place. It is **stateless**: no user data lives in server memory, so any instance can serve any request. That is what makes horizontal scaling possible. |
| **Technology** | Node.js 22, Express 5, TypeScript, Zod, Helmet, CORS |
| **Details** | See [Section 7](#7-backend-internals). |

### 6.7 Authentication and authorization

| | |
| --- | --- |
| **Status** | Implemented (JWT, roles). Recommended: refresh tokens, email verification |
| **Purpose** | **Authentication** proves who the user is. **Authorization** decides what they may do. |
| **How it helps** | Protects private data (carts, orders) and admin functions. Stateless JWTs mean no session lookup on every request. |
| **Technology** | JWT (`jsonwebtoken`), bcrypt (`bcryptjs`), role checks in middleware |
| **Roles** | `CUSTOMER` and `ADMIN` |

Recommended token strategy for production:

| Token | Lifetime | Storage | Purpose |
| --- | --- | --- | --- |
| Access token | 15 minutes | Memory (web) or secure storage (mobile) | Authorizes API calls |
| Refresh token | 7 to 30 days | HttpOnly cookie (web) or secure storage (mobile) | Gets new access tokens, can be revoked in the database |

Short access tokens limit damage if one leaks, and refresh tokens stored in the database can be revoked on logout or compromise.

### 6.8 Validation layer

| | |
| --- | --- |
| **Status** | Implemented |
| **Purpose** | Checks that every incoming request has the right shape and values before any logic runs. |
| **How it helps** | Stops bad or malicious input at the door, returns clear errors to clients, and gives TypeScript accurate types. |
| **Technology** | Zod |

### 6.9 Rate limiting and abuse protection

| | |
| --- | --- |
| **Status** | Implemented (in-memory). Recommended: Redis-backed |
| **Purpose** | Limits how many requests a client can make in a time window. |
| **How it helps** | Slows brute-force login attempts, scraping, and accidental overload. In-memory limits are per instance, so with several instances use a shared Redis store to enforce one global limit. |
| **Technology** | `express-rate-limit` with `rate-limit-redis` |

Suggested limits:

| Endpoint group | Limit |
| --- | --- |
| General API | 300 requests per 15 minutes per IP |
| `/auth/login`, `/auth/register` | 10 requests per 15 minutes per IP |
| Checkout | 20 requests per hour per user |

### 6.10 PostgreSQL

| | |
| --- | --- |
| **Status** | Implemented |
| **Purpose** | The primary database and **single source of truth** for users, products, carts, and orders. |
| **How it helps** | ACID transactions guarantee that an order, its items, and the stock decrement all succeed or all fail together. Foreign keys, unique constraints, and enums enforce integrity even if application code has a bug. It also supports JSON, full-text search, and replicas. |
| **Technology** | PostgreSQL 16, managed service in production (Neon, Supabase, RDS, Cloud SQL, Railway) |
| **Details** | See [Section 9](#9-data-architecture). |

### 6.11 Prisma ORM

| | |
| --- | --- |
| **Status** | Implemented |
| **Purpose** | The data access layer. Defines the schema, generates a type-safe client, and manages migrations. |
| **How it helps** | Catches query mistakes at compile time, keeps the schema in one readable file, version-controls database changes as migrations, and prevents SQL injection by parameterizing queries. |
| **Technology** | Prisma with the `pg` driver adapter |

### 6.12 Cache

| | |
| --- | --- |
| **Status** | Recommended |
| **Purpose** | Stores frequently read, rarely changed data in fast memory. |
| **How it helps** | Product listings and categories are read far more than written. Serving them from memory cuts database load and drops response time from tens of milliseconds to about one. |
| **Technology** | Redis |

Cache-aside pattern:

```ts
async function getCategories() {
  const key = 'categories:all';
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const categories = await prisma.category.findMany({ orderBy: { name: 'asc' } });
  await redis.set(key, JSON.stringify(categories), 'EX', 300); // 5 minutes
  return categories;
}

// Invalidate on write
async function createCategory(data) {
  const category = await prisma.category.create({ data });
  await redis.del('categories:all');
  return category;
}
```

What to cache, and for how long:

| Data | TTL | Invalidate when |
| --- | --- | --- |
| Category list | 5 to 60 minutes | Category created or changed |
| Product list pages | 1 to 5 minutes | Product changed (or let TTL expire) |
| Single product | 5 minutes | Product updated |
| Carts, orders, user data | **Do not cache** | Always read fresh |
| Stock levels at checkout | **Never cache** | Always read from PostgreSQL |

> Rule: the cache may be wrong for a short time. The database never is. Anything involving money or stock is read from the database inside a transaction.

### 6.13 Background jobs and queue

| | |
| --- | --- |
| **Status** | Recommended |
| **Purpose** | Runs slow or non-urgent work outside the request, such as sending emails, resizing images, and syncing the search index. |
| **How it helps** | Keeps API responses fast (the customer does not wait for an email server), retries failed work automatically, and absorbs traffic spikes by smoothing them into a queue. |
| **Technology** | BullMQ on Redis, with a separate worker process |

```ts
// Producer (in the API)
import { Queue } from 'bullmq';
export const emailQueue = new Queue('email', { connection: redis });

await emailQueue.add(
  'order-confirmation',
  { orderId: order.id },
  { attempts: 5, backoff: { type: 'exponential', delay: 5000 }, removeOnComplete: true },
);

// Consumer (in the worker)
import { Worker } from 'bullmq';
new Worker('email', async (job) => {
  await sendOrderConfirmation(job.data.orderId);
}, { connection: redis, concurrency: 5 });
```

Make jobs **idempotent** (safe to run twice), because queues guarantee at-least-once delivery.

### 6.14 Object storage

| | |
| --- | --- |
| **Status** | Recommended |
| **Purpose** | Stores uploaded files (product images, invoices) outside the server. |
| **How it helps** | Container disks are temporary and not shared between instances. Object storage is durable, cheap, and works with a CDN. The local `public/` folder is fine for development but not for production. |
| **Technology** | AWS S3, Cloudflare R2, Supabase Storage, MinIO (self-hosted) |

Use **pre-signed URLs** so clients upload directly to storage and the API never handles large files:

```mermaid
sequenceDiagram
  participant App as Client
  participant API
  participant S3 as Object storage
  App->>API: Request upload URL (admin)
  API->>API: Verify role, build key
  API-->>App: Pre-signed PUT URL
  App->>S3: Upload file directly
  App->>API: Save product with image key
```

### 6.15 Search

| | |
| --- | --- |
| **Status** | Optional |
| **Purpose** | Fast, typo-tolerant, relevance-ranked product search. |
| **How it helps** | SQL `LIKE`/`contains` gets slow and gives poor results as the catalog grows. A search engine returns ranked results with filters and facets in milliseconds. |
| **Technology** | Stage 1: PostgreSQL full-text search with a GIN index. Stage 2: Meilisearch, Typesense, or Elasticsearch |

PostgreSQL stays the source of truth. The search index is a rebuildable copy, updated by a background job when products change.

### 6.16 Payments

| | |
| --- | --- |
| **Status** | Recommended |
| **Purpose** | Collects money securely. |
| **How it helps** | A payment provider handles card data and compliance (PCI DSS), so your servers never see card numbers. |
| **Technology** | Stripe, PayPal, Adyen, or a regional provider |

Rules:

- Create a payment on the server, confirm it on the client with the provider's SDK.
- **Trust webhooks, not the client**, to mark an order as paid.
- Verify webhook signatures and read the raw request body for verification.
- Use an **idempotency key** on every payment request so retries never double-charge.

### 6.17 Email and notifications

| | |
| --- | --- |
| **Status** | Recommended |
| **Purpose** | Order confirmations, password resets, shipping updates, and push notifications. |
| **How it helps** | Keeps customers informed and reduces support requests. |
| **Technology** | Resend, SendGrid, Postmark, Amazon SES for email. Expo Push Notifications or Firebase Cloud Messaging for push. |

Always send through the background queue, never inline in a request.

### 6.18 Observability stack

| | |
| --- | --- |
| **Status** | Partly implemented (request logs). Rest Recommended |
| **Purpose** | Lets you see what the system is doing and why it broke. |
| **How it helps** | Without it you find out about outages from angry customers. With it you get alerted first and find the cause in minutes. |
| **Details** | See [Section 15](#15-observability). |

### 6.19 Secrets and configuration management

| | |
| --- | --- |
| **Status** | Partly implemented (`.env` validated by Zod) |
| **Purpose** | Stores passwords, API keys, and JWT secrets safely. |
| **How it helps** | Keeps secrets out of Git and lets you rotate them without code changes. |
| **Technology** | Host environment variables, Doppler, AWS Secrets Manager, HashiCorp Vault |

### 6.20 Containers and orchestration

| | |
| --- | --- |
| **Status** | Docker and Compose implemented |
| **Purpose** | Packages the app with its dependencies so it runs identically everywhere. |
| **How it helps** | Eliminates "works on my machine", makes deployments repeatable, and lets a platform restart, replace, and scale containers automatically. |
| **Technology** | Docker, Docker Compose (local), then Render, Fly.io, Railway, AWS ECS, or Kubernetes |

### 6.21 CI/CD

| | |
| --- | --- |
| **Status** | Recommended |
| **Purpose** | Automatically tests, builds, and deploys every change. |
| **How it helps** | Catches bugs before production, makes releases boring and frequent, and enforces quality gates. |
| **Details** | See [Section 18](#18-cicd-pipeline). |

### 6.22 Backups and disaster recovery

| | |
| --- | --- |
| **Status** | Recommended (required before production) |
| **Purpose** | Lets you restore data after deletion, corruption, or provider failure. |
| **How it helps** | A database without tested backups is one mistake away from losing the business. |
| **Details** | See [Section 9.7](#97-backup-and-recovery). |

## 7. Backend internals

### 7.1 Layered design

```mermaid
flowchart TB
  R["Routes<br/>URL to handler mapping"]
  M["Middleware<br/>auth, roles, errors"]
  C["Controllers<br/>HTTP in, HTTP out"]
  V["Schemas<br/>Zod validation"]
  S["Services<br/>business rules (as the app grows)"]
  D["Data access<br/>Prisma"]
  DB[("PostgreSQL")]

  R --> M --> C
  C --> V
  C --> S
  S --> D
  C -.->|"small apps may call directly"| D
  D --> DB
```

| Layer | Folder | Responsibility | Must not |
| --- | --- | --- | --- |
| Routes | `src/routes` | Map URL and method to a controller, attach middleware | Contain logic |
| Middleware | `src/middleware` | Cross-cutting concerns: auth, errors, logging | Contain business rules |
| Controllers | `src/controllers` | Parse input, call logic, shape the response | Know about SQL details |
| Schemas | `src/schemas` | Describe valid input | Touch the database |
| Services (add as you grow) | `src/services` | Business rules shared by several controllers | Know about HTTP (`req`, `res`) |
| Data access | `src/lib/prisma.ts` | Database client | Contain business rules |
| Config | `src/config` | Validated environment variables | Read `process.env` elsewhere |

**Dependency rule:** dependencies point downward only. Routes know controllers, controllers know services and Prisma. Lower layers never import upward. This keeps code testable and replaceable.

### 7.2 When to add a service layer

Start with controllers that call Prisma directly, as in the current code. Extract a `services/` function when:

- Two controllers need the same logic (for example, creating an order from both the API and an admin tool).
- A controller grows beyond about 50 lines.
- You want to unit test logic without HTTP.

### 7.3 Error handling model

| Error type | Thrown by | HTTP status |
| --- | --- | --- |
| `ZodError` | Validation | 400 |
| `AppError(status, message)` | Business rules | As specified |
| Prisma `P2002` | Unique constraint | 409 |
| Prisma `P2025` | Record not found | 404 |
| Prisma `P2003` | Foreign key violation | 400 |
| Anything else | Bugs | 500 (logged, generic message to client) |

Express 5 forwards errors thrown in `async` handlers to the central error handler, so controllers simply `throw`.

### 7.4 Statelessness rules

For horizontal scaling, an instance must never depend on its own memory or disk:

- No sessions in memory. Use JWT or Redis.
- No uploads on local disk. Use object storage.
- No in-memory caches that must agree between instances. Use Redis.
- No scheduled jobs inside the API process. Use one worker or a scheduler, otherwise every instance runs the job.

## 8. Request lifecycle

What happens to `POST /api/orders` from tap to response:

```mermaid
sequenceDiagram
  participant C as Client
  participant P as Proxy / LB
  participant A as Express API
  participant DB as PostgreSQL

  C->>P: HTTPS request + Bearer token
  P->>A: Forward (adds X-Forwarded headers)
  A->>A: Helmet, CORS, JSON parse, rate limit
  A->>A: requireAuth verifies JWT
  A->>A: Controller validates body with Zod
  A->>DB: BEGIN transaction
  A->>DB: Read cart, decrement stock, insert order
  A->>DB: COMMIT
  DB-->>A: Order row
  A-->>P: 201 JSON
  P-->>C: 201 JSON
```

If any step throws, the error handler converts it to a safe JSON response and the transaction rolls back.

## 9. Data architecture

### 9.1 Entity relationships

```mermaid
erDiagram
  USER ||--o{ ADDRESS : has
  USER ||--o{ CART_ITEM : has
  USER ||--o{ ORDER : places
  CATEGORY ||--o{ PRODUCT : contains
  PRODUCT ||--o{ CART_ITEM : "is in"
  PRODUCT ||--o{ ORDER_ITEM : "is sold as"
  ORDER ||--|{ ORDER_ITEM : contains
  ADDRESS ||--o{ ORDER : "ships to"

  USER {
    uuid id PK
    string email UK
    string passwordHash
    string name
    enum role
  }
  PRODUCT {
    uuid id PK
    string slug UK
    decimal price
    int stock
    bool isActive
    uuid categoryId FK
  }
  ORDER {
    uuid id PK
    uuid userId FK
    enum status
    decimal total
  }
  ORDER_ITEM {
    uuid id PK
    uuid orderId FK
    uuid productId FK
    string productName
    decimal unitPrice
    int quantity
  }
```

### 9.2 Data design principles

| Principle | Why |
| --- | --- |
| Money as `Decimal(10,2)` | Floating point cannot represent cents exactly |
| Price and name **snapshots** on `OrderItem` | Old orders stay correct after product edits |
| **Soft delete** products (`isActive`) | Order history keeps referencing them |
| UUID primary keys | Safe to expose in URLs, hard to guess |
| `createdAt` and `updatedAt` everywhere | Debugging, auditing, sorting |
| Foreign keys with explicit `onDelete` | Database enforces integrity |
| Unique constraints (`email`, `slug`, `userId + productId`) | Prevent duplicates even under race conditions |
| Indexes on foreign keys and filter columns | Fast joins and filters |

### 9.3 Transactions and concurrency

Checkout must not oversell. The key technique is an **atomic conditional update**:

```ts
const result = await tx.product.updateMany({
  where: { id: productId, stock: { gte: quantity } },
  data: { stock: { decrement: quantity } },
});
if (result.count === 0) throw new AppError(409, 'Not enough stock');
```

The check and the decrement happen in one SQL statement, so two simultaneous buyers of the last item cannot both succeed. The surrounding `prisma.$transaction` guarantees the order, items, stock change, and cart clearing all commit together or not at all.

### 9.4 Indexing strategy

| Query | Index |
| --- | --- |
| Products by category | `@@index([categoryId])` |
| Active products only | `@@index([isActive])` |
| Orders for a user | `@@index([userId])` |
| Orders by status (admin) | `@@index([status])` |
| Product lookup by slug | unique index on `slug` |
| Text search (later) | GIN index on a `tsvector` column |

Check slow queries with `EXPLAIN ANALYZE` and the `pg_stat_statements` extension. Add indexes only for real, measured queries, since each index slows writes.

### 9.5 Connection management

PostgreSQL connections are expensive. Each API instance holds a small pool.

| Setup | Guidance |
| --- | --- |
| One instance | Default pool size is fine |
| Many instances or serverless | Put **PgBouncer** or your provider's pooler in front of the database |
| Formula | Total connections across all instances must stay below the database `max_connections` |

### 9.6 Migrations

| Rule | Reason |
| --- | --- |
| Every schema change is a migration file, committed to Git | Reproducible environments |
| Development: `prisma migrate dev` | Creates and applies migrations |
| Production and CI: `prisma migrate deploy` | Applies only existing, reviewed migrations |
| Never edit an applied migration | Breaks other environments |
| Never run `migrate dev` or `migrate reset` on production | Can destroy data |

**Zero-downtime migrations (expand and contract):** deploy changes in compatible steps.

1. **Expand:** add the new column as nullable, deploy code that writes both old and new.
2. **Backfill:** copy old data into the new column.
3. **Switch:** deploy code that reads only the new column.
4. **Contract:** drop the old column in a later release.

Never rename or drop a column in the same release that stops using it.

### 9.7 Backup and recovery

| Item | Standard |
| --- | --- |
| Automated backups | Daily full backup plus continuous WAL archiving (point-in-time recovery) |
| Retention | 7 to 30 days |
| Storage | Different region or provider from the database |
| Restore drills | Test a full restore at least quarterly |
| Targets | RPO 15 minutes, RTO 1 hour |

Manual backup for small setups:

```bash
pg_dump -U postgres -Fc manman_ecommerce > backup_$(date +%F).dump
pg_restore -U postgres -d manman_ecommerce_restored backup_2026-01-01.dump
```

> A backup you have never restored is only a hope.

### 9.8 Data privacy and retention

- Store the minimum personal data needed.
- Hash passwords. Never log passwords, tokens, or full card data.
- Provide account export and deletion paths to meet privacy laws (for example GDPR).
- Keep order records as long as tax and accounting law requires, and anonymize user links when deleting accounts.
- Encrypt data at rest (managed databases do this by default) and in transit (TLS).

## 10. API design standards

### 10.1 Conventions

| Topic | Standard |
| --- | --- |
| Style | REST over HTTPS, JSON bodies |
| Base path | `/api` (add `/v1` before the first public release: `/api/v1`) |
| Resource names | Plural nouns: `/products`, `/orders` |
| Methods | `GET` read, `POST` create, `PATCH` partial update, `DELETE` remove |
| IDs | UUIDs in the path: `/orders/:id` |
| Field naming | `camelCase` |
| Dates | ISO 8601 UTC strings |
| Money | Decimal strings (`"19.99"`) |

### 10.2 Status codes

| Code | Use |
| --- | --- |
| 200 | Success with body |
| 201 | Resource created |
| 204 | Success, no body |
| 400 | Invalid input |
| 401 | Not authenticated |
| 403 | Authenticated but not allowed |
| 404 | Not found |
| 409 | Conflict (duplicate, out of stock) |
| 422 | Semantically invalid (optional alternative to 400) |
| 429 | Rate limited |
| 500 | Server bug |
| 503 | Dependency down or shutting down |

### 10.3 Error response shape

Keep errors consistent so clients can handle them in one place:

```json
{
  "message": "Validation failed",
  "errors": [
    { "field": "price", "message": "Too small: expected number to be >0" }
  ]
}
```

### 10.4 Pagination

```
GET /api/products?page=2&limit=20
```

```json
{
  "items": [],
  "page": 2,
  "limit": 20,
  "total": 134,
  "totalPages": 7
}
```

Always cap `limit` (current maximum is 100). For very large or fast-changing lists, switch to **cursor pagination** (`?cursor=<lastId>`) because deep `offset` values get slow.

### 10.5 Versioning

- Add `/v1` before external clients depend on the API.
- Only make **additive** changes within a version (new fields, new endpoints).
- Breaking changes go in `/v2`, with `/v1` supported for a deprecation period.
- Mobile apps stay installed for months, so old API versions must live long enough.

### 10.6 Idempotency

For operations that must not run twice (checkout, payment), accept an `Idempotency-Key` header. Store the key with the result. If the same key arrives again, return the saved result instead of repeating the work. This protects against double taps and network retries.

### 10.7 Documentation

Keep an **OpenAPI 3** specification (generated from Zod schemas with a tool like `zod-to-openapi`) and serve it with Swagger UI or Scalar. The `.rest` files in the repository serve as executable examples.

## 11. Key business flows

### 11.1 Registration and login

```mermaid
sequenceDiagram
  participant App
  participant API
  participant DB as PostgreSQL

  App->>API: POST /auth/register (name, email, password)
  API->>API: Validate with Zod
  API->>DB: Find user by email
  DB-->>API: none
  API->>API: bcrypt hash password
  API->>DB: Insert user
  API-->>App: 201 token + user

  App->>API: POST /auth/login
  API->>DB: Find user by email
  API->>API: bcrypt compare
  API-->>App: 200 token + user
  App->>API: GET /cart (Authorization Bearer token)
  API->>API: Verify JWT signature and expiry
  API-->>App: 200 cart
```

### 11.2 Checkout and payment (target design)

```mermaid
sequenceDiagram
  participant App
  participant API
  participant DB as PostgreSQL
  participant Pay as Payment provider
  participant Q as Queue
  participant W as Worker

  App->>API: POST /orders (Idempotency-Key)
  API->>DB: Transaction: reserve stock, create PENDING order
  API->>Pay: Create payment intent
  API-->>App: 201 order + client secret
  App->>Pay: Confirm payment with SDK
  Pay-->>API: Webhook payment_succeeded
  API->>API: Verify signature
  API->>DB: Mark order PAID
  API->>Q: Enqueue confirmation email
  Q->>W: Deliver job
  W->>W: Send email
  Pay-->>API: Webhook payment_failed
  API->>DB: Cancel order, restore stock
```

### 11.3 Order status lifecycle

```mermaid
stateDiagram-v2
  [*] --> PENDING
  PENDING --> PAID: payment confirmed
  PENDING --> CANCELLED: payment failed or timeout
  PAID --> SHIPPED: admin ships
  PAID --> CANCELLED: refund
  SHIPPED --> DELIVERED: carrier confirms
  DELIVERED --> [*]
  CANCELLED --> [*]
```

Enforce legal transitions in code. For example, a `DELIVERED` order must not move back to `PENDING`.

### 11.4 Abandoned order cleanup

A scheduled job (run by the worker, not every API instance) cancels `PENDING` orders older than a set time (for example 30 minutes) and returns their stock.

## 12. Security architecture

### 12.1 Defense in depth

```mermaid
flowchart LR
  A["WAF and TLS"] --> B["Rate limiting"]
  B --> C["Helmet and CORS"]
  C --> D["Authentication<br/>JWT"]
  D --> E["Authorization<br/>roles and ownership"]
  E --> F["Input validation<br/>Zod"]
  F --> G["Parameterized queries<br/>Prisma"]
  G --> H["Database constraints<br/>and least privilege"]
```

Each layer assumes the previous one might fail.

### 12.2 Threats and controls

| Threat | Example | Control |
| --- | --- | --- |
| Broken access control | User reads another user's order | Check `order.userId === req.user.id` (implemented in `getOrder`), admin-only routes via `requireRole` |
| Injection | SQL injection in search | Prisma parameterizes all queries, Zod validates input, never build raw SQL from user input |
| Credential stuffing and brute force | Automated login attempts | Strict rate limit on auth routes, bcrypt cost 12, consider account lockout |
| Token theft | XSS steals a JWT | Short-lived access tokens, HttpOnly cookies for refresh tokens, Content Security Policy, secure storage on mobile |
| Sensitive data exposure | Password hash in an API response | Explicit `select` of safe fields, never return `passwordHash` |
| Mass assignment | Client sends `role: "ADMIN"` | Zod schemas whitelist fields, role is never taken from the body |
| Price tampering | Client sends its own price | Server always reads price from the database |
| Overselling race | Two buyers, one item | Atomic conditional stock update in a transaction |
| Replay and double submit | Retried checkout | Idempotency keys |
| Webhook forgery | Fake "payment succeeded" call | Verify the provider's signature |
| Dependency vulnerabilities | Compromised package | `npm audit`, Dependabot or Renovate, lockfile, pinned versions |
| Secrets in Git | Committed `.env` | `.gitignore`, secret scanning, rotate on leak |
| Denial of service | Traffic flood | CDN/WAF, rate limiting, request size limits, timeouts |
| Insecure file upload | Malicious file | Validate type and size, store in object storage, serve from a separate domain, never execute uploads |

### 12.3 Authorization rules

| Resource | Customer | Admin |
| --- | --- | --- |
| Own profile and cart | Read and write | Read and write |
| Another user's data | No | Read (support), write only where needed |
| Products and categories | Read | Create, update, deactivate |
| Own orders | Read, create | Read |
| All orders | No | Read, change status |

Always check **both** the role (can this kind of user do this?) and ownership (is this their record?).

### 12.4 Password and token rules

- Passwords: minimum 8 characters, bcrypt with cost 12, maximum 72 bytes (bcrypt limit).
- JWT secret: at least 32 random characters, stored as a secret, rotated on suspicion.
- JWT payload: only `sub` (user ID) and `role`. No personal data.
- Never log `Authorization` headers or request bodies containing passwords.

### 12.5 Security headers and transport

- Helmet sets headers such as `X-Content-Type-Options`, `Strict-Transport-Security`, and `X-Frame-Options`.
- Enforce HTTPS everywhere and redirect HTTP to HTTPS.
- Restrict `CORS_ORIGIN` to exact frontend origins in production, never `*` with credentials.
- Run containers as a non-root user (the Dockerfile uses `USER node`).

### 12.6 Database access

- The application connects with a dedicated user that has only the privileges it needs (no superuser).
- Use a separate, more privileged user only for running migrations.
- Restrict database network access to the application network or an IP allow list.

## 13. Scalability

### 13.1 Scaling stages

Scale in steps, only when metrics show a bottleneck.

```mermaid
flowchart LR
  S1["Stage 1<br/>One server<br/>API + DB"] --> S2["Stage 2<br/>Managed DB<br/>+ backups"]
  S2 --> S3["Stage 3<br/>Multiple API instances<br/>+ load balancer<br/>+ Redis + CDN"]
  S3 --> S4["Stage 4<br/>Read replicas<br/>+ workers + search"]
  S4 --> S5["Stage 5<br/>Split services<br/>only if teams or load demand it"]
```

| Stage | Trigger | Action |
| --- | --- | --- |
| 1 | Launch | Docker Compose on one host |
| 2 | Real users, real money | Move to a managed PostgreSQL with automatic backups |
| 3 | CPU high or need zero-downtime deploys | Run 2 or more API instances behind a load balancer, add Redis for cache and shared rate limits, add a CDN |
| 4 | Database reads dominate | Add read replicas for catalog queries, move email and indexing to workers, add a search engine |
| 5 | Teams block each other or one domain needs independent scaling | Extract that domain (for example payments or search) into its own service |

### 13.2 Bottlenecks and fixes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Slow product lists | Missing index, large offset | Add index, cache, cursor pagination |
| High database CPU | Heavy reads | Cache, read replicas, query optimization |
| "Too many connections" | Many instances each with a pool | PgBouncer, smaller pools |
| API CPU maxed | Heavy work in request (bcrypt, image resize) | More instances, move work to workers |
| Slow checkout | Long transaction | Keep transactions short, no external calls inside them |
| Slow image loads | Images served by API | Object storage + CDN |
| Email delays checkout | Sending inline | Queue it |

### 13.3 Back-of-the-envelope capacity

Example for sizing, replace with your real numbers:

| Input | Value |
| --- | --- |
| Daily active users | 20,000 |
| Requests per user per day | 50 |
| Total requests per day | 1,000,000 |
| Average requests per second | about 12 |
| Peak (10x average) | about 120 per second |

A single well-tuned Node instance handles hundreds of simple requests per second, so Stage 3 (2 to 3 instances) covers this with room to spare. The database and external calls usually limit you before Node does. **Load test** (k6, Artillery) before guessing.

### 13.4 Read and write paths

- **Reads** (browsing) are the vast majority: cache and replicas.
- **Writes** (checkout) are rare but critical: always go to the primary database, always in a transaction.
- Never read from a replica for something you just wrote, because replicas lag slightly.

## 14. Reliability and failure handling

### 14.1 Failure modes

| Failure | Impact | Mitigation |
| --- | --- | --- |
| API instance crashes | Fewer instances serve traffic | Load balancer health checks, automatic restart, multiple instances |
| Database down | API cannot serve most requests | Managed database with failover, return 503, alert on-call |
| Redis down | Cache and queue unavailable | Treat the cache as optional (fall back to the database), queue jobs retry when it returns |
| Payment provider slow or down | Checkout delayed | Timeouts, retries with idempotency keys, clear user messaging |
| Email provider down | Emails delayed | Queue retries with backoff |
| Bad deploy | Errors after release | Health-checked rollout, quick rollback, feature flags |
| Region outage | Whole system down | Backups in another region, documented recovery |
| Bad migration | Data or schema broken | Test on a copy of production data, expand and contract, backups before migrating |

### 14.2 Health checks

| Endpoint | Meaning | Used by |
| --- | --- | --- |
| `GET /health` | Process is alive | Liveness probe (restart if failing) |
| `GET /health/db` | Database reachable | Readiness probe (stop sending traffic if failing) |

### 14.3 Timeouts, retries, and circuit breakers

- Set a **timeout** on every outbound call (database, payment, email). A missing timeout can freeze the whole server.
- **Retry** only idempotent operations, with exponential backoff and jitter.
- Use a **circuit breaker** for flaky third parties so repeated failures fail fast instead of piling up.

### 14.4 Graceful shutdown

On `SIGTERM` the server stops accepting new connections, finishes in-flight requests, disconnects Prisma, then exits (implemented in `server.ts`). This prevents dropped requests during deploys.

### 14.5 Disaster recovery plan

1. Detect: alert fires.
2. Assess: identify what failed using logs and dashboards.
3. Communicate: update the status page and stakeholders.
4. Recover: roll back the deploy, fail over the database, or restore from backup.
5. Verify: run smoke tests against health checks and a test order.
6. Review: write a blameless post-incident report with action items.

## 15. Observability

The three pillars: **logs**, **metrics**, **traces**, plus **error tracking** and **alerts**.

### 15.1 Logs

Use **structured JSON logs** with a request ID so you can follow one request across components.

```ts
import pino from 'pino';
import pinoHttp from 'pino-http';

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  redact: ['req.headers.authorization', 'req.body.password'],
});

app.use(pinoHttp({ logger }));
```

| Level | Use |
| --- | --- |
| `error` | Something failed and needs attention |
| `warn` | Unexpected but handled |
| `info` | Normal important events (server started, order created) |
| `debug` | Detailed troubleshooting, off in production |

Never log secrets, tokens, passwords, or full card data.

### 15.2 Metrics

| Category | Metrics |
| --- | --- |
| Traffic | Requests per second, per route |
| Errors | 4xx and 5xx rate |
| Latency | p50, p95, p99 per route |
| Saturation | CPU, memory, event loop lag, DB connections |
| Database | Query time, slow queries, connection count, replication lag |
| Queue | Depth, job age, failure rate |
| Business | Orders per hour, checkout success rate, revenue, signups |

Tools: Prometheus + Grafana, Datadog, Grafana Cloud, or your host's built-in metrics.

### 15.3 Tracing

Distributed tracing (OpenTelemetry) shows where time goes inside a slow request: API, database, payment call, cache. Add it when you have more than the API and database to look across.

### 15.4 Error tracking

Send unhandled exceptions with context (user ID, route, release version) to Sentry or similar, grouped and deduplicated, so you see new bugs the moment they ship.

### 15.5 Alerts

Alert on **symptoms users feel**, not every internal blip.

| Alert | Condition | Severity |
| --- | --- | --- |
| API down | Health check failing for 2 minutes | Page |
| High error rate | 5xx above 2% for 5 minutes | Page |
| Slow responses | p95 above 1 second for 10 minutes | Warn |
| Database connections | Above 80% of the limit | Warn |
| Disk space | Above 80% | Warn |
| Queue backlog | Oldest job older than 10 minutes | Warn |
| Checkout failures | Success rate below 95% | Page |
| Backup failed | Any failure | Warn |

### 15.6 Dashboards

Keep one overview dashboard that answers "is it healthy?" at a glance: traffic, errors, latency, database, queue, and orders per hour.

## 16. Environments and configuration

### 16.1 Environments

| Environment | Purpose | Data | Deploys |
| --- | --- | --- | --- |
| Local | Daily development | Seed data | Manual |
| CI | Automated tests | Throwaway database per run | On every push |
| Staging | Production-like testing and demos | Anonymized or fake data | On merge to `main` |
| Production | Real users | Real data | Manual approval or tagged release |

Keep staging as close to production as possible (same versions, same topology, smaller size). Never copy real personal data into non-production environments without anonymizing it.

### 16.2 Configuration reference

| Variable | Required | Example | Purpose |
| --- | --- | --- | --- |
| `NODE_ENV` | yes | `production` | Runtime mode |
| `PORT` | no | `3000` | HTTP port |
| `DATABASE_URL` | yes | `postgresql://user:pass@host:5432/db?schema=public` | Database connection |
| `JWT_SECRET` | yes | 32+ random characters | Signs access tokens |
| `JWT_EXPIRES_IN` | no | `15m` | Access token lifetime |
| `CORS_ORIGIN` | yes in prod | `https://shop.example.com` | Allowed frontend origin |
| `REDIS_URL` | when using Redis | `redis://host:6379` | Cache, queue, rate limits |
| `S3_BUCKET`, `S3_REGION`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` | when using storage | | Object storage |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | when taking payments | | Payments |
| `EMAIL_API_KEY`, `EMAIL_FROM` | when sending email | | Email |
| `SENTRY_DSN` | no | | Error tracking |
| `LOG_LEVEL` | no | `info` | Log verbosity |

### 16.3 Configuration rules

- All configuration comes from environment variables (twelve-factor app).
- Validate every variable at startup with Zod and **fail fast** if invalid.
- Commit `.env.example`, never `.env`.
- Different secrets per environment. A staging leak must not compromise production.
- Rotate secrets on staff changes or suspected exposure.

## 17. Deployment architecture

### 17.1 Local development

```mermaid
flowchart LR
  Dev["Developer machine"] --> Node["npm run dev<br/>tsx watch"]
  Node --> DBc[("PostgreSQL<br/>in Docker")]
  Dev --> Studio["Prisma Studio"]
  Studio --> DBc
```

```bash
docker compose up -d db
npm run db:generate
npm run db:migrate
npm run db:seed
npm run dev
```

### 17.2 Small production (Stage 1 to 2)

```mermaid
flowchart LR
  User --> HTTPS["Host HTTPS / proxy"]
  HTTPS --> App["API container"]
  App --> ManagedDB[("Managed PostgreSQL<br/>automatic backups")]
  App --> Obj[("Object storage")]
```

Suitable for early launches on Render, Railway, or Fly.io.

### 17.3 Scaled production (Stage 3 to 4)

```mermaid
flowchart TB
  Users --> CDN
  Users --> LB["Load balancer + WAF"]
  LB --> A1["API 1"]
  LB --> A2["API 2"]
  LB --> A3["API 3"]
  A1 & A2 & A3 --> Pool["PgBouncer"]
  Pool --> Primary[("PostgreSQL primary")]
  Primary --> Replica[("Read replica")]
  A1 & A2 & A3 --> Redis[("Redis")]
  Redis --> Workers["Workers"]
  Workers --> Primary
  CDN --> Obj[("Object storage")]
```

### 17.4 Docker image practices

- Multi-stage builds keep the runtime image small (implemented).
- Run as a non-root user (implemented).
- Use `npm ci --omit=dev` in the runtime stage (implemented).
- Pin base image versions (for example `node:22-alpine`).
- Never put secrets in the image. Inject them at runtime.
- Use `.dockerignore` to keep the build context small and clean.
- Scan images for vulnerabilities (Trivy, Docker Scout).

### 17.5 Release strategies

| Strategy | How it works | Use when |
| --- | --- | --- |
| Rolling | Replace instances one by one | Default, simple |
| Blue/green | Run old and new side by side, switch traffic | Need instant rollback |
| Canary | Send a small share of traffic to the new version | High-risk changes |
| Feature flags | Ship code disabled, enable gradually | Decouple deploy from release |

### 17.6 Rollbacks

- Keep the previous image tag available and redeploy it.
- Database changes must stay backward compatible for at least one release (expand and contract) so a code rollback does not need a database rollback.

## 18. CI/CD pipeline

```mermaid
flowchart LR
  Push["Push / pull request"] --> Lint["Lint + typecheck"]
  Lint --> Test["Unit + integration tests<br/>with real PostgreSQL"]
  Test --> Build["Build Docker image"]
  Build --> Scan["Security scan<br/>audit + image scan"]
  Scan --> Reg["Push image to registry"]
  Reg --> Stg["Deploy to staging"]
  Stg --> Smoke["Smoke tests"]
  Smoke --> Approve{"Approve?"}
  Approve -->|"yes"| Mig["Run prisma migrate deploy"]
  Mig --> Prod["Deploy to production"]
  Prod --> Verify["Verify health + alerts"]
```

### 18.1 Example GitHub Actions workflow

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: manman_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10

    env:
      NODE_ENV: test
      DATABASE_URL: postgresql://postgres:postgres@localhost:5432/manman_test?schema=public
      JWT_SECRET: ci-only-secret-at-least-thirty-two-characters-long
      CORS_ORIGIN: http://localhost:5173

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - run: npm ci
      - run: npx prisma generate
      - run: npx prisma migrate deploy
      - run: npm run typecheck
      - run: npm test
      - run: npm run build
      - run: npm audit --audit-level=high

  docker:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: false
          tags: manman-api:ci
```

Extend with registry login, image push, and a deploy step for your host.

### 18.2 Quality gates

A change merges only when: typecheck passes, tests pass, build passes, `npm audit` shows no high-severity issues, and at least one reviewer approves.

## 19. Developer workflow

### 19.1 Branching and commits

| Practice | Standard |
| --- | --- |
| Main branch | `main`, always deployable, protected |
| Work branches | `feat/cart-quantity`, `fix/checkout-stock`, `chore/update-deps` |
| Merging | Pull request with review, squash merge |
| Commit messages | [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:` |

### 19.2 Pull request checklist

- [ ] Change is small and focused
- [ ] Tests added or updated
- [ ] Types check, lint passes
- [ ] Migration included if the schema changed, and it is backward compatible
- [ ] No secrets or debug code
- [ ] API changes reflected in `.rest` files and API docs
- [ ] Architecture document updated if the design changed

### 19.3 Code conventions

- TypeScript `strict` mode on.
- ESLint and Prettier enforced in CI and pre-commit hooks (Husky + lint-staged).
- Import with the `.js` extension (ES modules, NodeNext).
- Validate input with Zod at the edge, trust typed data inside.
- Throw `AppError` for expected failures, let the error handler respond.
- One responsibility per file, descriptive names, no dead code.

### 19.4 Adding a new feature (example: wishlist)

1. Add the model to `prisma/schema.prisma`.
2. `npm run db:migrate -- --name add_wishlist`, then `npm run db:generate`.
3. Add Zod schemas in `src/schemas/`.
4. Add the controller in `src/controllers/`.
5. Add routes in `src/routes/` and register them in `routes/index.ts`.
6. Protect with `requireAuth` and check ownership.
7. Write tests, add `.rest` examples.
8. Update this document and the API reference.

### 19.5 Architecture Decision Records (ADRs)

Record significant decisions in `docs/adr/0001-title.md` so future developers know why:

```markdown
# ADR 0001: Use a modular monolith

## Status
Accepted

## Context
Small team, one product, need fast delivery and simple operations.

## Decision
Build a single deployable backend with clear internal layers.

## Consequences
Easy to develop and deploy. Must keep module boundaries clean so a service can be extracted later.
```

## 20. Testing strategy

```mermaid
flowchart TB
  E2E["End-to-end<br/>few, slow, high confidence"]
  INT["Integration<br/>API + real database"]
  UNIT["Unit<br/>many, fast, pure logic"]
  E2E --- INT --- UNIT
```

| Level | What | Tools | Database |
| --- | --- | --- | --- |
| Unit | Pure functions, validators, helpers | Vitest | None |
| Integration | HTTP routes with the real database | Vitest + Supertest | Dedicated test PostgreSQL |
| End to end | Full user journeys across client and API | Playwright (web), Maestro or Detox (mobile) | Staging-like |
| Load | Throughput and latency under stress | k6, Artillery | Staging |
| Security | Dependency and image scanning, basic penetration checks | npm audit, Trivy, OWASP ZAP | Staging |

Guidelines:

- Prefer real PostgreSQL over mocks for integration tests. Mocked databases hide real constraint and transaction behavior.
- Each test cleans up after itself or runs in a transaction.
- Test the **business-critical paths first**: auth, checkout, stock handling, permissions.
- Test concurrency: two simultaneous checkouts for the last item must result in exactly one success.

## 21. Technology decisions

| Area | Choice | Why | Alternatives |
| --- | --- | --- | --- |
| Language | TypeScript | Type safety, shared with clients | JavaScript, Go, Python |
| Runtime | Node.js | Large ecosystem, one language across the stack | Bun, Deno |
| Framework | Express 5 | Mature, simple, huge ecosystem | Fastify, NestJS, Hono |
| Database | PostgreSQL | Transactions, integrity, JSON, full-text search, replicas | MySQL, MongoDB (weaker fit for orders and stock) |
| ORM | Prisma | Type-safe, migrations, great developer experience | Drizzle, Kysely, TypeORM |
| Validation | Zod | Runtime validation plus TypeScript types | Joi, Yup, Valibot |
| Auth | JWT + bcrypt | Stateless, simple to start | Sessions, Auth0, Clerk, Supabase Auth |
| Cache and queue | Redis | Fast, versatile, standard | Memcached, SQS, RabbitMQ |
| Mobile | Expo + React Native | One codebase for iOS and Android, easy builds with EAS | Flutter, native |
| Web | React + Vite | Fast dev server, simple builds | Next.js (if SEO and server rendering matter) |
| Containers | Docker | Portable and repeatable | Podman |
| Hosting | Render, Railway, Fly.io, AWS | Pick by budget and team skill | Kubernetes when scale demands |

> If your storefront needs strong **SEO** (product pages in search results), consider Next.js for the web client so pages render on the server.

## 22. Performance guidelines

| Area | Guidance |
| --- | --- |
| Database queries | Select only needed fields, paginate everything, avoid N+1 queries (use `include` or batch), index filter columns |
| N+1 example | Loading 20 orders then querying items 20 times. Use `include: { items: true }` instead |
| Payload size | Enable gzip or brotli, return only needed fields |
| Caching | Cache catalog reads, set HTTP `Cache-Control` and `ETag` on public GET endpoints |
| Images | Serve from a CDN, resize to multiple widths, use WebP or AVIF |
| Transactions | Keep them short, no network calls inside |
| Event loop | Never block it. bcrypt is async, move heavy CPU work to workers |
| Clients | Use TanStack Query for caching, debounce search input, virtualize long lists (`FlatList`) |
| Measure first | Profile and load test before optimizing |

## 23. Operations runbook

### 23.1 Common tasks

| Task | Command or action |
| --- | --- |
| Check service health | `curl https://api.example.com/health` and `/health/db` |
| View logs | `docker compose logs -f api` or your host's log viewer |
| Apply migrations | `npx prisma migrate deploy` |
| Open a SQL shell | `docker compose exec db psql -U postgres -d manman_ecommerce` |
| Roll back a deploy | Redeploy the previous image tag |
| Rotate JWT secret | Set a new `JWT_SECRET`, deploy (this logs everyone out) |
| Take a backup | `pg_dump -Fc` or your provider's snapshot |
| Restore a backup | `pg_restore` into a fresh database, verify, then switch |

### 23.2 Incident playbooks

**API returns 5xx for everyone**

1. Check the latest deploy. If it was recent, roll back.
2. Check `/health/db`. If failing, check the database and connection limits.
3. Check logs and error tracker for the top error.
4. Check CPU, memory, and disk.

**Checkout is failing**

1. Check payment provider status and webhook delivery logs.
2. Check for `Not enough stock` spikes (inventory issue) versus 500s (bug).
3. Check database locks and slow queries.

**Database connections exhausted**

1. Look for stuck long-running transactions (`pg_stat_activity`).
2. Reduce instance count or pool size, or add PgBouncer.
3. Fix the leaking code path.

**Suspected secret leak**

1. Rotate the secret immediately.
2. Invalidate affected tokens or keys.
3. Review access logs for misuse.
4. Remove the secret from Git history and notify stakeholders as required.

## 24. Roadmap

| Phase | Focus | Items |
| --- | --- | --- |
| 1: Foundation (done) | Core store | Auth, catalog, cart, orders, Docker, PostgreSQL schema |
| 2: Production readiness | Safety and visibility | Managed database, backups, CI pipeline, structured logs, error tracking, refresh tokens, OpenAPI docs, `/api/v1` |
| 3: Commerce features | Revenue | Payments with webhooks, email notifications, address endpoints, order cancellation and refunds, admin dashboard |
| 4: Scale | Performance | Redis cache, shared rate limits, queue and workers, object storage + CDN, PgBouncer, read replicas |
| 5: Growth | Discovery and engagement | Search engine, reviews and ratings, wishlists, coupons, recommendations, analytics |
| 6: Platform | Org scale | Extract services where justified, event-driven integration, multi-region |

### When to consider microservices

Only when most of these are true: multiple teams collide in one codebase, one domain needs very different scaling (for example search or media processing), deploy frequency is blocked by coupling, and you have the operational maturity (monitoring, tracing, automation) to run many services.

## 25. Production readiness checklist

**Security**

- [ ] HTTPS enforced everywhere
- [ ] Strong, unique secrets per environment, stored outside Git
- [ ] `CORS_ORIGIN` restricted to real origins
- [ ] Rate limits on all routes, stricter on auth
- [ ] Seeded or default admin accounts removed or changed
- [ ] Dependency audit clean, automated updates enabled
- [ ] Database user has least privilege and is not publicly reachable

**Data**

- [ ] Managed database with automated backups and point-in-time recovery
- [ ] Restore tested successfully
- [ ] Migrations applied with `migrate deploy`
- [ ] Indexes verified on real queries

**Reliability**

- [ ] At least two API instances behind a load balancer
- [ ] Health checks configured (liveness and readiness)
- [ ] Graceful shutdown working
- [ ] Timeouts on all outbound calls
- [ ] Rollback procedure tested

**Observability**

- [ ] Structured logs with request IDs, secrets redacted
- [ ] Error tracking connected
- [ ] Dashboards and alerts live, on-call defined
- [ ] Uptime monitor on `/health`

**Delivery**

- [ ] CI runs typecheck, tests, build, audit
- [ ] Staging environment mirrors production
- [ ] Deployment documented and repeatable
- [ ] Load test completed for expected peak

**Product and legal**

- [ ] Payment webhooks verified and idempotent
- [ ] Privacy policy, terms, and data deletion process in place
- [ ] Email deliverability configured (SPF, DKIM, DMARC)

## 26. Glossary

| Term | Meaning |
| --- | --- |
| ACID | Atomicity, Consistency, Isolation, Durability: guarantees of reliable database transactions |
| API | Application Programming Interface, how programs talk to each other |
| CDN | Content Delivery Network, servers worldwide that cache static content |
| CI/CD | Continuous Integration and Continuous Delivery: automated testing and deployment |
| CORS | Cross-Origin Resource Sharing, browser rule controlling which sites can call your API |
| Horizontal scaling | Adding more machines instead of a bigger machine |
| Idempotent | Safe to repeat: running it twice has the same result as once |
| JWT | JSON Web Token, a signed token proving identity |
| Load balancer | Distributes requests across multiple servers |
| Middleware | Code that runs between a request arriving and the handler responding |
| Migration | A versioned change to the database schema |
| N+1 query | Running one query per item in a list instead of one query for all |
| ORM | Object-Relational Mapper, a library that maps database tables to code |
| p95 / p99 | The latency that 95% / 99% of requests beat |
| PgBouncer | A connection pooler for PostgreSQL |
| RPO / RTO | Acceptable data loss / acceptable downtime after a disaster |
| Read replica | A read-only copy of the database that reduces load on the primary |
| Reverse proxy | A server that sits in front of your app and forwards requests |
| Soft delete | Marking a record inactive instead of removing it |
| Stateless | Holds no per-user data between requests, so any instance can serve any request |
| TTL | Time To Live, how long cached data stays valid |
| WAF | Web Application Firewall |
| Webhook | An HTTP call from one service to another when an event happens |

## Related documents

- `README.md`: project setup and quick start
- `docs/adr/`: architecture decision records
- `prisma/schema.prisma`: the database schema (source of truth for data)
- `*.rest`: executable API examples

## License

MIT