---
icon: lucide/compass
description: How the ServiceBook Management System is put together and where each responsibility lives.
---

# Platform Overview

ServiceBook (SBMS) is a verified local-services marketplace. Clients find and
book providers; providers publish services and manage jobs; support agents and
administrators run the platform. The source of truth is the revised 88-page
**SBMS Requirement Analysis and Design Report-1.pdf**.

## Projects

| Path | Stack | Audience | Calls |
|---|---|---|---|
| `api/` | Express 5, TypeScript, TypeORM, MySQL 8, Socket.IO | Every client | — |
| `web/` | React 18, MUI 5, Redux Toolkit, Vite | Clients, providers | `/api/v1` |
| `admin/` | React 18, MUI 5, Redux Toolkit, Vite | Support agents, administrators | `/api/v1` |
| `mobile/` | Flutter 3, ChangeNotifier | Clients, providers, support, admins | `/api/v1` |
| `guide-docs/` | Mintlify | End users | — |
| `technical/` | Zensical | Developers | — |

Each project is its own git repository. There is no shared npm package; the API
contract is the integration boundary.

## Roles

Exactly four roles, seeded from the report:

| Role | Scope |
|---|---|
| `client` | Discovery, booking, check-in, reviews, issues |
| `provider` | Profile, services, bookings, check-in codes, work posts, verification |
| `support_agent` | Issues, reports, moderation, read-only verification review |
| `administrator` | Everything, including verification decisions and report outcomes |

Authorization is data-driven through **18 permissions** and **42 role grants**.
See `api/docs/ROLES-MATRIX.md` for the matrix; no role or permission is invented
in client code.

## Core flows

```mermaid
flowchart LR
  A[Client discovers provider] --> B[Requests booking]
  B --> C{Provider decision}
  C -->|Accept| D[Confirmed]
  C -->|Offer / reschedule| B
  C -->|Decline| E[Closed]
  D --> F[Provider arrives]
  F --> G[Client checks in]
  G --> H[Work done]
  H --> I[Client checks out]
  I --> J[Review]
  J --> K[Work post with consent]
```

## What is out of scope

In-app payment processing, settlement, invoicing, receipts, platform fees,
commissions and payouts. Broker and company/team surfaces are retired. Legacy
property-management routes remain frozen behind `LEGACY_PM_ENABLED=false`.

## Architecture at a glance

```mermaid
graph TB
  subgraph Clients
    W[web]
    A[admin]
    M[mobile]
  end
  W --> API
  A --> API
  M --> API
  API[Express API /api/v1] --> DB[(MySQL 8)]
  API --> FCM[Firebase Cloud Messaging]
  API --> MAIL[SMTP / SMS]
  API --> STORE[Object storage adapter]
  API -.-> WS[Socket.IO]
  WS -.-> M
```

## Next reads

- [Architecture](./architecture.md)
- [Database schema](./database-schema.md)
- [Revision 2 changes](./revision-2.md)
- [API contract](../api/index.md)
