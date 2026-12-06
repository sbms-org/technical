---
icon: lucide/wrench
description: ServiceBook — a verified local-services marketplace connecting clients with providers for on-site and online services.
---

# ServiceBook Platform

**ServiceBook (SBMS)** is a multi-project platform for discovering, booking and
managing nearby skill services. Clients search verified providers, agree a
meeting mode, follow the provider's arrival, check in with a one-time code,
complete the service and review it. Providers manage their profile, services,
availability and bookings, and publish finished work only with the client's
recorded consent.

The product baseline is the revised **88-page `ServiceBook Management(SBMS)
Requirement Analysis and Design Report-1.pdf`**. It supersedes the earlier
93-page design and the pharmacy/e-commerce product that shaped the first build.

---

## Platform components

| Component | Stack | Users | Status |
|---|---|---|---|
| [`api/`](../api/index.md) | Express 5, TypeScript, TypeORM, MySQL 8, Socket.IO | All clients | Active — revision 2 aligned |
| [`web/`](../web/index.md) | React 18, MUI 5, Redux Toolkit, Vite | Clients, providers | Rebuilt as SBMS client |
| [`admin/`](../admin/index.md) | React 18, MUI 5, Redux Toolkit, Vite | Support agents, administrators | Rebuilt as SBMS console |
| [`mobile/`](../mobile/index.md) | Flutter 3, `ChangeNotifier` | All four roles | Rebuilt as SBMS client |
| [`technical/`](index.md) | Zensical | Developers | This site |
| `guide-docs/` | Mintlify | End users | Rewritten client/provider handbook |

There is **no Supabase** anywhere in revision 2. Every client uses the `/api/v1`
contract. Payment, broker and company routers exist but stay unmounted unless
their flag is enabled, which it must not be for SBMS.

---

## Revision-2 product model

### Four roles

| Role | Capabilities |
|---|---|
| **Client** | Search, book, check in/out, consent decisions, engage with posts, raise issues and reports |
| **Provider** | Profile, services, availability, confirm/decline, check in/out, work posts, consent request and decision on own bookings |
| **Support agent** | Issues, incident reports, moderation, read-only verification queue, limited reports and activity log |
| **Administrator** | Verification decisions, moderation, categories, settings, feature flags, localization, platform reports, full activity log, user management |

The authorization seed is exactly **18 permissions** and **42 grants**. See
`api/docs/ROLES-MATRIX.md`.

### Four service categories

- Personal & Beauty
- Home & Technical
- Professional & Educational
- Creative & Custom

Providers choose a pricing model of `fixed`, `hourly`, `per_item` or `quote`.

### Out of scope

In-app payment processing, real-money settlement, invoicing and receipts,
platform fees and commissions, payouts, national-ID integration, procurement,
physical-goods delivery and video calling. Cash or an external service settles
between the parties.

---

## Architecture at a glance

```mermaid
graph TB
    subgraph Clients
        WEB[web — client + provider]
        ADM[admin — support + administrator]
        MOB[mobile — all roles]
    end

    subgraph API[SBMS API]
        REST[Express 5 + TypeScript<br/>REST /api/v1]
        RT[Socket.IO]
        JOB[Background jobs<br/>SLA, expiry, notifications]
    end

    subgraph Data
        DB[(MySQL 8)]
        OBJ[Object storage adapter]
    end

    subgraph External
        FCM[Firebase Cloud Messaging]
        SMS[SMS gateway]
        SMTP[Email]
    end

    WEB --> REST
    ADM --> REST
    MOB --> REST
    REST --> DB
    REST --> JOB
    REST --> OBJ
    JOB --> FCM
    JOB --> SMS
    JOB --> SMTP
    REST -.-> RT
    RT -.-> MOB
```

The backend is internally modular (domain routers and services) but deployed as
one `api/` project. The repository is deliberately **not monolithic**: web,
admin, mobile, technical and guide-docs are independent repositories.

---

## Quick links

| Purpose | Link |
|---|---|
| Revision-2 delta | [Revision 2 overview](./overview/revision-2.md) |
| Architecture | [Platform architecture](./overview/architecture.md) |
| Tech stack | [Tech stack](./overview/tech-stack.md) |
| Database | [Schema](./overview/database-schema.md) |
| API contract | [API contract](../api/index.md) |
| Authentication | [Auth](../api/auth.md) |
| Bookings | [Booking flow](../api/bookings.md) |
| Web app | [Web overview](../web/index.md) |
| Admin console | [Admin overview](../admin/index.md) |
| Mobile app | [Mobile overview](../mobile/index.md) |
| Local setup | [Setup guide](./guides/setup-local.md) |
| Contributing | [Contributing guide](./guides/contributing.md) |

Column-level API references live in the `api/` repository:
`docs/API-CONTRACT.md`, `docs/SCHEMA.md`, `docs/ROLES-MATRIX.md` and
`docs/SBMS-REQUIREMENTS-EXTRACT.md`.
