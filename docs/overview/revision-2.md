---
icon: lucide/git-compare
description: What changed in the revised SBMS report and how each project was migrated.
---

# Revision 2 Overview

The revised **ServiceBook Management(SBMS) Requirement Analysis and Design
Report-1.pdf** (88 pages) is the source of truth. It supersedes the 93-page
design that shaped the first API build and the pharmacy/e-commerce portals.

---

## What changed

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

## Project status

### `api/` — done

- Migration `0020-revision2-rbac-verification` seeds the 42 grants, adds
  verification columns, renames permissions, maps issue/report vocabulary and
  gates payment surfaces.
- Payment, broker and company routers mount only when `SBMS_PAYMENTS_ENABLED`,
  `SBMS_BROKER_ENABLED` or `SBMS_COMPANIES_ENABLED` is true (all default
  `false`).
- Legacy property-management routers are frozen behind `LEGACY_PM_ENABLED=false`.
- Hiring lives in `SbmsHiringRouter`.
- Verification decisions and report export are `requireRole('administrator')`.
- `GET /ready` reports database and migration readiness; `GET /openapi.json`
  serves the bootstrap document outside production.
- Build and lint pass. Migration round-trip verification still requires a
  MySQL/TiDB instance.

### `web/` — done

React 18 + MUI 5 client/provider portal rebuilt against `/api/v1`: auth and
session, discovery, provider profile, booking request, booking timeline,
check-in/check-out, provider workspace, work posts, reviews, issues, profile and
settings. Pharmacy, cart, order, Chapa, Prisma, Supabase and test scaffolding
removed. `npm run lint` and `npm run build` pass.

### `admin/` — done

Support/administrator console rebuilt on the retained MUI theme and responsive
shell. Pages: dashboard, verifications, users, categories, meeting places,
reports, issues, trust, platform settings, feature flags, notification templates,
localization, activity log and settings. Navigation is permission-aware and
decision routes are hidden for support agents. Lint and build pass.

### `mobile/` — done

Flutter client rebuilt for all four roles with API-backed sessions, a plain
`ChangeNotifier` auth controller, camera/QR check-in, GPS, push notifications
and offline drafts. The pharmacy/Riverpod code and Supabase dependencies are
deleted. `flutter analyze` reports no issues. Media upload is caption-only
because the API's upload routes record metadata only.

### `guide-docs/` — done

Client and provider handbooks rewritten in English and Amharic, plus a help
section. `customer/`, `seller/` and the pharmacy pages are deleted.

### `technical/` — this site

Rewritten as the revision-2 developer reference. The legacy `mobile/`,
`admin-web/`, `seller-web/` and `supabase/` trees are deleted.

---

## Migration order used

1. **API contract and schema** — migration `0020`.
2. **Web client foundation** — API client, auth/session, role-aware routing.
3. **Client journeys** — discovery, provider profile, booking, check-in,
   reviews, issues.
4. **Provider journeys** — profile, services, availability, jobs, work posts,
   consent.
5. **Admin console** — verification, moderation, users, configuration, reports,
   audit.
6. **Mobile** — API auth, discovery, booking, check-in/QR, push, offline drafts.
7. **Guide docs** — client and provider handbooks.
8. **Supabase removal** — dependency, wrappers, environment variables and docs.

---

## Open questions carried forward

| ID | Question | Current interpretation |
|---|---|---|
| OQ-R2-01 | FREQ-48…50 and FREQ-76…83 are referenced but undefined | Covered by FREQ-36…47 and FREQ-58…60; no invented requirement |
| OQ-R2-02 | Use-case cross-references do not line up with the FR table | Track coverage by Table 2.3 |
| OQ-R2-03 | PDF says "modular monolith"; product owner requires separate projects | API is internally modular, repository stays multi-project |
| OQ-R2-05 | `refund` is an issue outcome, but refunds are out of scope | Record the decision only; settle externally |
| OQ-R2-07 | 2FA named only for providers and administrators | Enforce enrolment for those two roles only |

Product-owner confirmation is still required for these items and for the exact
"limited" support scope.

---

## Known gaps

- No local MySQL/TiDB, so the `0001`–`0020` up/down chain has not been
  round-trip verified.
- The PDF has numbering gaps (FREQ-48–50 absent, FREQ-76–83 referenced but
  undefined, BR-17/BR-19 absent, screen S-18 absent). Conservative
  interpretations are recorded in `api/docs/SBMS-REQUIREMENTS-EXTRACT.md` §15.
- Uploads cannot complete end to end because the API expects external object
  storage.
- Automated tests are deferred by product decision; build, lint and analysis are
  the gates until the system is finalized.
