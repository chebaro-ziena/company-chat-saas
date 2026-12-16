# CompanyHub — Backend

Multi-tenant SaaS API that lets companies showcase their products and talk to customers through real-time chat.

![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?logo=postgresql&logoColor=white)
![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-C5F74F?logo=drizzle&logoColor=black)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white)

---

## Contents

- [Features](#features)
- [Backend map](#backend-map)
- [Project structure](#project-structure)
- [API reference](#api-reference)
- [Real-time chat events](#real-time-chat-events)
- [Data model](#data-model)
- [Security](#security)
- [Getting started](#getting-started)
- [Scripts](#scripts)

---

## Features

- **Cookie-based auth**: JWT in an HTTP-only cookie, never exposed to client JavaScript.
- **Multi-tenant companies**: users can belong to several companies, as `ADMIN` or `TEAM_MEMBER`.
- **Subscriptions**: a $20/month `PAID` plan through Stripe Checkout, activated only by a verified webhook.
- **Product catalog**: company admins manage products with image uploads. Customers browse a public catalog.
- **Real-time chat**: Socket.IO conversations between customers and company teams, with typing indicators.
- **Team management**: admins invite members, change roles, and remove members.
- **Rate limiting**: per-IP HTTP limits, stricter limits on auth, and per-user socket limits.

---

## Backend map

```mermaid
flowchart LR
    FE["Next.js frontend<br/>credentials: 'include'"]
    STRIPE["Stripe"]

    subgraph API["NestJS API · :3000"]
        direction TB
        MW["cookie-parser · ValidationPipe · CORS<br/>ThrottlerGuard (global)"]

        subgraph Guards
            JWT["JwtAuthGuard"]
            MEM["CompanyMembershipGuard"]
            ROLE["CompanyRolesGuard"]
        end

        AUTH["AuthModule<br/>/auth"]
        COMP["CompaniesModule<br/>/companies"]
        TEAM["TeamModule<br/>/companies/:id/team"]
        PROD["ProductsModule<br/>/products · /companies/:id/products"]
        SUB["SubscriptionsModule<br/>/subscriptions"]
        CHAT["ChatModule<br/>/chat (REST)"]
        GW["ChatGateway<br/>Socket.IO"]
        DB["DbModule<br/>Drizzle ORM"]
    end

    PG[("PostgreSQL 16")]
    UP[["/uploads<br/>static files"]]

    FE -- "HTTPS + cookie" --> MW
    FE <-- "WebSocket + cookie" --> GW
    STRIPE -- "signed webhook" --> SUB
    SUB -- "Checkout session" --> STRIPE

    MW --> AUTH & COMP & TEAM & PROD & SUB & CHAT
    COMP & TEAM & PROD & CHAT -.-> JWT
    COMP & TEAM & PROD -.-> MEM
    TEAM & PROD -.-> ROLE

    AUTH & COMP & TEAM & PROD & SUB & CHAT & GW --> DB
    DB --> PG
    PROD --> UP
```

### Request lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant T as ThrottlerGuard
    participant J as JwtAuthGuard
    participant M as Membership / Roles guards
    participant V as ValidationPipe
    participant S as Service
    participant D as PostgreSQL

    C->>T: Request + access_token cookie
    T-->>C: 429 if over limit
    T->>J: allowed
    J-->>C: 401 if cookie missing or invalid
    J->>M: req.user = { userId, email }
    M-->>C: 403 if not a member or wrong role
    M->>V: authorized
    V-->>C: 400 if DTO invalid
    V->>S: typed DTO
    S->>D: Drizzle query
    D-->>S: rows
    S-->>C: JSON
```

---

## Project structure

```
src/
├── main.ts                  # Bootstrap: cookies, validation, CORS, raw body for Stripe
├── app.module.ts            # Root module: config, throttling, static uploads, feature modules
├── auth/
│   ├── auth.controller.ts   # register · login · logout · me
│   ├── guards/              # JwtAuthGuard · CompanyMembershipGuard · CompanyRolesGuard
│   ├── decorators/          # @CompanyRoles()
│   ├── strategies/          # Passport JWT strategy (reads the cookie)
│   └── dto/
├── companies/               # Company creation (requires an ACTIVE PAID subscription)
├── team/                    # Company memberships & roles (ADMIN only)
├── products/
│   ├── products.controller.ts          # Admin CRUD, scoped to a company
│   ├── public-products.controller.ts   # Public catalog
│   └── product-upload.config.ts        # Multer image upload config
├── subscriptions/           # Plans, Stripe Checkout, webhook
├── chat/
│   ├── chat.controller.ts   # Conversations & message history (REST)
│   ├── chat.gateway.ts      # Socket.IO real-time events
│   └── chat.service.ts      # Access checks, OPEN-conversation reuse
├── common/
│   └── ws-rate-limiter.ts   # Per-user limiter for socket events
├── db/
│   ├── schema/index.ts      # Drizzle schema: tables & enums
│   └── db.provider.ts       # pg pool + Drizzle instance
└── users/                   # Users module
drizzle/                     # Generated SQL migrations
uploads/                     # Uploaded product images (served at /uploads)
```

---

## API reference

🔓 public · 🔐 signed in · 🏢 company member · 👑 company admin

### Auth — `/auth`

| Method | Route            | Access | Notes                                   |
| ------ | ---------------- | ------ | --------------------------------------- |
| POST   | `/auth/register` | 🔓     | New users are `CUSTOMER`s. 5 per hour per IP |
| POST   | `/auth/login`    | 🔓     | Sets the `access_token` cookie. 10 per 15 min per IP |
| POST   | `/auth/logout`   | 🔓     | Clears the cookie                       |
| GET    | `/auth/me`       | 🔐     | Current user + company memberships. Not throttled |

### Subscriptions — `/subscriptions`

| Method | Route                     | Access | Notes                                    |
| ------ | ------------------------- | ------ | ---------------------------------------- |
| GET    | `/subscriptions/plans`    | 🔓     | Available plans                          |
| GET    | `/subscriptions/me`       | 🔐     | Current user's subscription              |
| POST   | `/subscriptions/free`     | 🔐     | Activate the FREE plan                   |
| POST   | `/subscriptions/checkout` | 🔐     | Create a Stripe Checkout session (PAID)  |
| POST   | `/subscriptions/webhook`  | Stripe | Signature-verified; activates PAID plans |

### Companies — `/companies`

| Method | Route            | Access | Notes                                |
| ------ | ---------------- | ------ | ------------------------------------ |
| POST   | `/companies`     | 🔐     | Requires an ACTIVE PAID subscription |
| GET    | `/companies/:id` | 🏢     | Company details                      |

### Team — `/companies/:companyId/team`

| Method | Route                                     | Access | Notes        |
| ------ | ----------------------------------------- | ------ | ------------ |
| GET    | `/companies/:companyId/team`              | 👑     | List members |
| POST   | `/companies/:companyId/team`              | 👑     | Add a member |
| PATCH  | `/companies/:companyId/team/:membershipId` | 👑    | Change role  |
| DELETE | `/companies/:companyId/team/:membershipId` | 👑    | Remove       |

### Products

| Method | Route                                         | Access | Notes                |
| ------ | --------------------------------------------- | ------ | -------------------- |
| GET    | `/products`                                   | 🔓     | Public catalog       |
| GET    | `/companies/:companyId/products`              | 🏢     | Company's products   |
| POST   | `/companies/:companyId/products`              | 👑     | Create (with image)  |
| PATCH  | `/companies/:companyId/products/:productId`   | 👑     | Update               |
| DELETE | `/companies/:companyId/products/:productId`   | 👑     | Delete               |

### Chat — `/chat` (🔐 on every route)

| Method | Route                                        | Notes                                              |
| ------ | -------------------------------------------- | -------------------------------------------------- |
| POST   | `/chat/conversations`                        | Start a conversation, or reuse the existing OPEN one |
| GET    | `/chat/my-conversations`                     | Customer's conversations                           |
| GET    | `/chat/company/:companyId`                   | Company inbox (members only)                       |
| GET    | `/chat/conversations/:conversationId`        | Conversation details                               |
| GET    | `/chat/conversations/:conversationId/messages` | Message history                                  |
| POST   | `/chat/conversations/:conversationId/messages` | Send a message over REST (fallback)              |
| PATCH  | `/chat/conversations/:conversationId/close`  | Close a conversation                               |
| DELETE | `/chat/conversations/:conversationId`        | Delete a conversation                              |

---

## Real-time chat events

Sockets authenticate during the handshake with the same `access_token` cookie. The sender's identity always comes from the JWT, never from the payload.

```mermaid
sequenceDiagram
    participant Cu as Customer
    participant GW as ChatGateway
    participant Co as Company team

    Cu->>GW: connect (cookie)
    Co->>GW: connect (cookie)
    Cu->>GW: join_conversation { conversationId }
    Co->>GW: join_conversation { conversationId }
    Note over GW: access checked · both join<br/>room conversation:{id}
    Cu->>GW: typing { conversationId }
    GW-->>Co: typing { conversationId, userId }
    Cu->>GW: send_message { conversationId, content }
    Note over GW: rate limit → validate → save
    GW-->>Cu: new_message
    GW-->>Co: new_message
```

| Event                | Direction        | Payload                        | Rate limit (per user)     |
| -------------------- | ---------------- | ------------------------------ | ------------------------- |
| `join_conversation`  | client → server  | `{ conversationId }`           | —                         |
| `leave_conversation` | client → server  | `{ conversationId }`           | —                         |
| `send_message`       | client → server  | `{ conversationId, content }`  | 20 per 10 s (returns an error) |
| `new_message`        | server → room    | saved message                  | —                         |
| `typing`             | both             | `{ conversationId, userId }`   | 10 per 5 s (extras dropped) |

Message content must be 1–5000 characters after trimming.

---

## Data model

```mermaid
erDiagram
    users ||--o{ company_memberships : "belongs to"
    companies ||--o{ company_memberships : has
    users ||--o{ subscriptions : owns
    companies ||--o{ products : sells
    companies ||--o{ conversations : receives
    users ||--o{ conversations : "starts (customer)"
    products |o--o{ conversations : "about"
    conversations ||--o{ messages : contains
    users ||--o{ messages : sends
```

| Enum                  | Values                                    |
| --------------------- | ----------------------------------------- |
| `company_role`        | `ADMIN`, `TEAM_MEMBER`                    |
| `subscription_plan`   | `FREE`, `PAID`                            |
| `subscription_status` | `PENDING`, `ACTIVE`, `CANCELLED`, `EXPIRED` |
| `company_status`      | `ACTIVE`, `SUSPENDED`                     |
| `conversation_status` | `OPEN`, `CLOSED`                          |

---

## Security

- **Tokens**: the JWT lives only in an `httpOnly` cookie (`sameSite: lax`, and `secure` in production). It is never stored in localStorage.
- **Identity**: user and sender IDs always come from the verified JWT. IDs sent by the client are ignored.
- **Authorization**: guards check sign-in, company membership and role. Services check conversation access again before every read, join or send.
- **Validation**: a global `ValidationPipe` runs with `whitelist` and `forbidNonWhitelisted`.
- **Payments**: a PAID subscription is activated only by a Stripe webhook whose signature checks out against the raw request body.
- **Rate limiting** (`@nestjs/throttler` and `WsRateLimiter`):
  - Global: 100 requests/min per IP.
  - Login: 10 per 15 min. Register: 5 per hour.
  - Socket events: limited per user, so opening extra tabs doesn't raise the allowance.
  - Counters are in memory, so each instance counts separately. Use a Redis store if you scale out.
  - Behind a reverse proxy, enable `app.set('trust proxy', 1)` so limits apply per real client IP.

---

## Getting started

### Prerequisites

- Node.js 20+ and pnpm
- Docker (for PostgreSQL)
- Stripe CLI (to forward webhooks locally)

### 1. Install

```bash
pnpm install
```

### 2. Start PostgreSQL

```bash
docker compose up -d
```

This starts Postgres 16 on **localhost:5433**. The database is `company_chat` and the user is `app_user`.

### 3. Configure environment

Create a `.env` file in the project root:

```env
PORT=3000
NODE_ENV=development
FRONTEND_URL=http://localhost:3001

DATABASE_URL=postgresql://app_user:<password>@localhost:5433/company_chat

JWT_SECRET=<long-random-string>

STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PAID_PRICE_ID=price_...
```

> Never commit `.env`. Use Stripe **test** keys in development.

### 4. Run migrations

```bash
pnpm drizzle-kit migrate
```

After changing `src/db/schema/index.ts`, generate a new migration with `pnpm drizzle-kit generate`.

### 5. Run

```bash
pnpm start:dev
```

The API runs at `http://localhost:3000`.

### 6. Forward Stripe webhooks (for paid plans)

```bash
stripe listen --forward-to localhost:3000/subscriptions/webhook
```

Copy the `whsec_...` secret it prints into `STRIPE_WEBHOOK_SECRET`.

---

## Scripts

| Command           | Description                    |
| ----------------- | ------------------------------ |
| `pnpm start:dev`  | Start in watch mode            |
| `pnpm start:prod` | Run the compiled build         |
| `pnpm build`      | Compile to `dist/`             |
| `pnpm lint`       | Lint with oxlint               |
| `pnpm format`     | Format with Prettier           |
| `pnpm test`       | Unit tests                     |
| `pnpm test:e2e`   | End-to-end tests               |
| `pnpm test:cov`   | Coverage report                |
