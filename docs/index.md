---
icon: lucide/wrench
description: ServiceBook — a verified local-services marketplace connecting clients with providers for on-site and online services.
---

# ServiceBook Platform

**ServiceBook (SBMS)** is a multi-project platform for discovering, booking and managing nearby skill services. Clients search verified providers, agree a meeting mode, follow the provider's arrival, check in with a one-time code, complete the service and review it. Providers manage their profile, services, availability and bookings, and publish finished work only with the client's recorded consent.

The current product baseline is the revised **88-page `ServiceBook Management(SBMS) Requirement Analysis and Design Report-1.pdf`**. It supersedes the earlier 93-page design and retires the pharmacy/e-commerce assumptions still present in older pages of this site.

---

## Platform Components

| Component | Stack | Users | Status |
|---|---|---|---|
| [`api/`](https://github.com/anomalyco/servicebook/tree/main/api) | Express 5, TypeScript, TypeORM, MySQL 8, Socket.IO | All clients | **Active** — revision 2 aligned |
| [`web/`](https://github.com/anomalyco/servicebook/tree/main/web) | React 18, MUI 5, Redux Toolkit, Vite | Clients, providers | **Rebuild required** — currently a legacy portal |
| [`admin/`](https://github.com/anomalyco/servicebook/tree/main/admin) | React 18, MUI 5, Redux Toolkit, Vite | Support agents, administrators | **Rebuild required** — currently a legacy portal |
| [`mobile/`](https://github.com/anomalyco/servicebook/tree/main/mobile) | Flutter 3, Riverpod | Clients, providers | **Rebuild required** — currently a legacy app |
| [`technical/`](https://github.com/anomalyco/servicebook/tree/main/technical) | Zensical | Developers | This documentation |
| [`guide-docs/`](https://github.com/anomalyco/servicebook/tree/main/guide-docs) | Mintlify | End users | **Content rewrite required** |

There is **no Supabase** in revision 2. Every client uses the `/api/v1` contract; Supabase-backed services are being removed.

---

## Revision-2 Product Model

### Four roles

| Role | Capabilities |
|---|---|
| **Client** | Search, book, check in/out, decide consent, engage with posts, raise issues and reports |
| **Provider** | Profile, services, availability, confirm/decline, check in/out, work posts, consent requests, consent decisions on own bookings |
| **Support agent** | Issues, incident reports, moderation, limited verification queue, limited reports and activity log |
| **Administrator** | Verification, moderation, categories, settings, feature flags, localization, platform reports, full activity log, user management |

The authorization seed is exactly **18 permissions** and **42 grants**. See the API's `docs/ROLES-MATRIX.md`.

### Four service categories

- Personal & Beauty
- Home & Technical
- Professional & Educational
- Creative & Custom

Providers choose a pricing model of `fixed`, `hourly`, `per_item` or `quote`.

### Out of scope

In-app payment processing, real-money settlement, invoicing and receipts, platform fees and commissions, payouts, national-ID integration, procurement, physical-goods delivery and video calling. Cash or an external service settles between the parties.

---

## Architecture at a Glance

```mermaid
graph TB
    subgraph "Clients"
        WEB[Web app<br/>React]
        ADM[Admin console<br/>React]
        MOB[Mobile app<br/>Flutter]
        LAND[Landing site]
    end

    subgraph "SBMS API"
        API[Express 5 + TypeScript<br/>REST /api/v1]
        RT[Socket.IO<br/>chat + live trip]
        JOB[Background jobs<br/>SLA, expiry, reports]
    end

    subgraph "Data and media"
        DB[(MySQL 8)]
        OBJ[Object storage<br/>Cloudinary]
    end

    subgraph "External"
        FCM[Firebase Cloud Messaging]
        SMS[SMS gateway]
        SMTP[Email]
    end

    WEB --> API
    ADM --> API
    MOB --> API
    LAND --> API
    WEB --> RT
    MOB --> RT
    API --> DB
    API --> JOB
    API --> OBJ
    JOB --> FCM
    JOB --> SMS
    JOB --> SMTP
```

The backend is internally modular (domain services and routers) but deployed as one `api/` project. The repository itself is deliberately **not monolithic**: web, admin, mobile, technical and guide-docs are independent deliverables with their own git history.

---

## Quick Links

| Purpose | Link |
|---|---|
| Revision-2 delta and client migration | [Revision 2 Overview](./overview/revision-2.md) |
| Architecture | [Platform Architecture](./overview/architecture.md) |
| API contract | [API contract of record](https://github.com/anomalyco/servicebook/blob/main/api/docs/API-CONTRACT.md) |
| Data model | [Schema](https://github.com/anomalyco/servicebook/blob/main/api/docs/SCHEMA.md) |
| Roles and permissions | [Roles matrix](https://github.com/anomalyco/servicebook/blob/main/api/docs/ROLES-MATRIX.md) |
| Requirements | [Requirements extract](https://github.com/anomalyco/servicebook/blob/main/api/docs/SBMS-REQUIREMENTS-EXTRACT.md) |
| Local setup | [Setup guide](./guides/setup-local.md) |
| Contributing | [Contributing guide](./contributing.md) |

> Pages under `mobile/`, `admin-web/` and `seller-web/` describe the legacy pharmacy/e-commerce portals and are retained until the client rebuild replaces them. Do not treat them as the revision-2 specification.
