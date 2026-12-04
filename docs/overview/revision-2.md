---
icon: lucide/git-compare
description: What changed in the revised SBMS report and how each project is being migrated.
---

# Revision 2 Overview

The revised **ServiceBook Management(SBMS) Requirement Analysis and Design Report-1.pdf** (88 pages) is the source of truth. It supersedes the 93-page design that shaped the first API build and the pharmacy/e-commerce portals.

---

## What Changed

| Area | Revision 1 | Revision 2 |
|---|---|---|
| Actors / roles | 7 (client, provider, company owner, company staff, broker, support, admin) | 4 (client, provider, support agent, administrator) |
| Permissions / grants | 19 / 69 | 18 / 42 |
| Client check-in | Not granted | Granted on own bookings |
| Provider consent decisions | Not granted | Granted on own bookings |
| Company / broker | Active | Retired; dormant code only |
| Payments, invoices, fees, payouts | Active | Out of scope; routes not mounted |
| Hiring (job posts, applications, agreements) | Inside broker surface | In scope, separate router |
| Categories | 5 generic | 4 product categories |
| Reviews | One rating | Quality, punctuality, communication, value |
| Issue states | open / in_progress / resolved / closed | new / in_review / waiting_for_user / escalated / resolved / dismissed / closed / reopened |
| Verification | `level_requested` | `level_requested` + `level_granted`, plus `users.verification_level` |
| Backend | Supabase assumed by clients | Express + MySQL + Socket.IO only; all clients use `/api/v1` |

The detailed API-side change log is `api/docs/REVISION-2-DELTA.md`.

---

## Project Status

### `api/` — active

- Migration `0020-revision2-rbac-verification` seeds the 42 grants, adds verification columns, renames the four categories, adds review dimensions, and aligns issue/report vocabulary.
- Payment, broker and company routers are mounted only when `SBMS_PAYMENTS_ENABLED`, `SBMS_BROKER_ENABLED` or `SBMS_COMPANIES_ENABLED` is true (all default `false`).
- Legacy property-management routers are frozen behind `LEGACY_PM_ENABLED=false`.
- Hiring lives in `SbmsHiringRouter`.
- `GET /ready` reports database and migration readiness; `GET /openapi.json` serves the bootstrap document outside production.
- Build and lint pass. Migration round-trip verification still requires a MySQL/TiDB instance.

### `web/` and `admin/` — rebuild required

The current React portals are a pharmacy/e-commerce product (products, orders, pharmacy subscriptions, Supabase auth). They are not an SBMS UI and cannot be "aligned" by renaming roles. The rebuild targets:

- **Web (client + provider):** sign-up/login, explore, search results, provider profile, booking form, meeting mode and location picker, booking timeline, check-in/check-out, provider dashboard, calendar and availability, Work Posts area, composer, consent request and decision, post view, chat, report/issue form, reports dashboard, safety settings.
- **Admin (support + administrator):** verification queue, moderation queue, users, categories, settings, feature flags, notification templates, localization strings, platform reports, activity log, issues and incident reports.

Both must use the `/api/v1` contract and the 18-permission model, with no Supabase client.

### `mobile/` — rebuild required

The Flutter app currently targets the pharmacy product with Supabase auth and `admin`/`seller` roles. The rebuild must use API-backed sessions, the four SBMS roles, camera/GPS/QR, push notifications and offline drafts. The shared `ApiClient` can be retained after its credential logging is redacted.

### `guide-docs/` — content rewrite required

The customer/seller guides describe ordering pharmacy products. They must be rewritten for client and provider journeys: discovery, booking, meeting modes, check-in, consent, work posts, reviews, issues and safety.

### `technical/` — this site

The landing page and this overview are revision-2 aligned. Legacy `mobile/`, `admin-web/` and `seller-web/` pages remain until their replacement pages are written, and are explicitly marked as legacy.

---

## Migration Order

1. **API contract and schema** — complete for revision 2 (migration `0020`).
2. **Web client foundation** — API client, auth/session, role-aware routing, design tokens.
3. **Client journeys** — discovery, provider profile, booking, check-in, reviews, issues.
4. **Provider journeys** — profile, services, availability, jobs, work posts, consent.
5. **Admin console** — verification, moderation, users, configuration, reports, audit.
6. **Mobile** — API auth, discovery, booking, check-in/QR, push, offline drafts.
7. **Guide docs** — client and provider handbooks.
8. **Supabase removal** — delete the dependency, service wrappers, environment variables and documentation only after the replacement flows are verified.

---

## Open Questions Carried Forward

| ID | Question | Current interpretation |
|---|---|---|
| OQ-R2-01 | FREQ-48…50 and FREQ-76…83 are referenced but undefined | Covered by FREQ-36…47 and FREQ-58…60; no invented requirement |
| OQ-R2-02 | Use-case cross-references do not line up with the FR table | Track coverage by Table 2.3 |
| OQ-R2-03 | PDF says "modular monolith"; product owner requires separate projects | API is internally modular, repository stays multi-project |
| OQ-R2-05 | `refund` is an issue outcome, but refunds are out of scope | Record the decision only; settle externally |
| OQ-R2-07 | 2FA named only for providers and administrators | Enforce enrolment for those two roles only |

Product-owner confirmation is still required for these items and for the exact "limited" support scope.
