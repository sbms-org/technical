---
icon: lucide/shield-check
description: Administrator routes for dashboard, verification decisions, reports, configuration and audit.
---

# Platform Administration

All routes are under `/admin` and require a platform role. Decision and
configuration routes are administrator-only.

## Dashboard

`GET /admin/dashboard` returns:

```json
{
  "users": { "total": 0, "active": 0 },
  "bookings": { "total": 0, "open": 0, "completed": 0 },
  "open_issues": 0,
  "revenue_minor": 0
}
```

`revenue_minor` is retained for shape compatibility but payments are out of
scope; clients do not display it.

## Users

| Route | Purpose |
|---|---|
| `GET /admin/users` | Cursor-paginated list with `role_codes` |
| `GET /admin/users/:id` | Detail and roles |
| `PATCH /admin/users/:id` | Activate/deactivate, update profile fields |
| `POST /admin/users/:id/roles` | Grant a role |
| `DELETE /admin/users/:id/roles/:role` | Revoke a role |

Response items include `role_codes: ["client"]`, `is_active`,
`verification_level` and timestamps.

## Verifications

| Route | Role |
|---|---|
| `GET /admin/verifications` | support, administrator |
| `GET /admin/verifications/:id` | support, administrator |
| `POST /admin/verifications/:id/approve` | administrator |
| `POST /admin/verifications/:id/reject` | administrator |

Approval body: `{ "level_granted": 1 }`. Rejection body: `{ "reason": "..." }`.
The applicant sees the granted level and rejection reason.

## Categories and meeting places

`GET/POST/PATCH/DELETE /admin/categories*` and `/admin/meeting-places*` are
administrator-only. Categories can be moved or disabled; meeting places back
third-location bookings.

## Reports

| Route | Role |
|---|---|
| `GET /admin/reports` | support, administrator |
| `PATCH /admin/reports/:id` | administrator |
| `POST /admin/reports/exports` | administrator (`Idempotency-Key`) |
| `GET /admin/reports/exports/:id` | creator/administrator |
| `GET /admin/reports/insights` | reports permission |

Report states are `new`, `in_review`, `resolved`, `dismissed`. Export accepts a
format and date range and returns a job id.

## Configuration

| Route | Purpose |
|---|---|
| `GET/PUT /admin/settings/:key` | Platform settings |
| `GET/PUT /admin/feature-flags/:key` | Feature flags |
| `GET/PUT /admin/localization-strings` | UI copy overrides |
| `GET/POST/DELETE /admin/badges` | Badge catalogue |
| `GET /admin/notification-templates` | Templates |
| `GET /admin/activity-logs` | Audit trail |

## Activity log

`activity_logs` records actor, action, entity, entity id, IP and metadata. Support
agents see only the scopes needed for issues, moderation and reports; full audit
is administrator-only.

## Role boundaries

| Capability | Support | Administrator |
|---|---|---|
| Read verification queue | yes | yes |
| Approve/reject verification | no | yes |
| Review reports | yes | yes |
| Set report outcome | no | yes |
| Export reports | no | yes |
| Users and roles | no | yes |
| Settings, flags, localization | no | yes |
| Full activity log | limited | yes |

## Legacy surfaces

Property-management routes stay registered but return 404 unless
`LEGACY_PM_ENABLED=true`, which must remain false for SBMS. Payment, broker and
company routers mount only when their flags are enabled.
