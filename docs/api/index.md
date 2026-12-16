---
icon: lucide/server
description: The SBMS HTTP contract — envelopes, authentication, errors, pagination and the endpoint map.
---

# API Contract

Base path: **`/api/v1`**. The authoritative human-readable contract is
`api/docs/API-CONTRACT.md`; bootstrap OpenAPI is served at `GET /openapi.json`
outside production.

## Envelope

Success:

```json
{ "data": { "id": "..." }, "meta": { "request_id": "..." } }
```

Error:

```json
{ "error": { "code": "VALIDATION_FAILED", "message": "...", "details": [], "request_id": "..." } }
```

`204` is used for deletes and revokes. `201` adds a `Location` header.

## Headers

| Header | When |
|---|---|
| `Authorization: Bearer <jwt>` | Protected routes |
| `X-Request-ID` | Optional client correlation |
| `Idempotency-Key` | Required on `POST /bookings`, report export and other marked writes |
| `X-Device-ID` | Login, OTP, refresh, logout |
| `X-Client-Platform` | `web`, `admin`, `android`, `ios`, `api` |
| `Accept-Language` | `en` or `am` |
| `If-Match` | Conditional writes where supported |

## Conventions

- IDs are UUIDs.
- Instants are ISO 8601 UTC; dates are `YYYY-MM-DD`.
- Money is integer minor units (`base_price_minor: 125000`, `currency: "ETB"`).
- Booleans are JSON booleans; database `0/1` is converted at the boundary.
- Enumerations are lowercase `snake_case`.
- Unknown request fields are rejected; unknown response fields must be ignored.

## Pagination

List routes return `meta.limit`, `meta.next_cursor` and sometimes
`meta.total_count`. Pass `cursor` and `limit`. Some public feeds return
`{ items, next_cursor }` directly.

## Endpoint map

| Area | Prefix | Notes |
|---|---|---|
| Auth | `/auth` | register, login, OTP, refresh, logout, sessions, switch-role |
| Users | `/users` | profile, preferences, sessions |
| Catalogue | `/categories`, `/service-types`, `/services` | public reads, provider writes |
| Providers | `/providers` | search, profile, public reviews, own profile, stats, hours, badges, verifications |
| Bookings | `/bookings` | lifecycle, offers, timeline, actions, check-in, reviews |
| Showcase | `/work-posts` | feed, own posts, publish/hide, likes, comments, consent |
| Trust | `/reviews`, `/reports` | reviews and user reports |
| Review summaries | `/reviews/summaries` | cached AI summaries, single and batch |
| Support | `/issues` | support tickets, messages, resolve/close/reopen, SLA, KB |
| Places | `/meeting-places` | meeting place catalogue |
| Communication | `/conversations`, `/notifications`, `/devices` | booking chat, in-app notifications and FCM device tokens |
| Platform | `/admin` | dashboard, verifications, reports, settings, flags, localization, activity |
| Users admin | `/admin/users` | scoped user management (`manage_users`) |
| Hiring | `/job-posts`, `/applications`, `/agreements` | in scope |
| Uploads | `/uploads` | session metadata and single-shot direct upload |
| Config | `/config` | public map provider configuration (MapTiler tile/style URLs) |
| Health | `/ready`, `/health` | readiness and liveness |
| Dormant | `/payments`, `/broker`, `/companies` | mounted only when the matching flag is true |

## Push notifications

Business events write a row to `notifications` (the in-app inbox) and, when
Firebase credentials are configured, fan the same payload out through Firebase
Cloud Messaging to every active device registered via `POST /devices`.
Delivery respects `notification_preferences.push_enabled`; unregistered tokens
are revoked. Clients register with platform `android`/`ios` (mobile), `web`
(client site) or `admin` (console). Push is best-effort: the in-app row remains
the source of truth when Firebase is unconfigured or a device is offline.

## Permission enforcement

Routes declare a permission (`requirePermission`) or a role (`requireRole`).
Support agents and administrators share read access in some areas; decisions such
as verification approval and report outcome are administrator-only.

## Rate limits and readiness

Sensitive auth routes are rate limited and return `429` with `Retry-After`.
`GET /ready` reports database connectivity and pending migrations and is the
deployment gate.

## Related

- [Authentication](./auth.md)
- [Booking flow](./bookings.md)
- [Providers and discovery](./providers.md)
- [Support and trust](./support.md)
- [Platform administration](./admin.md)
