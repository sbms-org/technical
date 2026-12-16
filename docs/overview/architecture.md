---
icon: lucide/network
description: Component boundaries, request lifecycle and realtime design of the SBMS platform.
---

# Architecture

## System shape

```mermaid
graph TB
  subgraph Browsers
    WEB[web &#40;client + provider&#41;]
    ADM[admin &#40;support + administrator&#41;]
  end
  subgraph Mobile
    APP[mobile &#40;all roles&#41;]
  end
  subgraph API[api — Express 5 / TypeScript]
    R[Router] --> C[Controller]
    C --> S[Service]
    S --> REPO[TypeORM / raw SQL]
    S --> JOBS[In-process cron + queue]
  end
  WEB -->|HTTPS /api/v1| R
  ADM -->|HTTPS /api/v1| R
  APP -->|HTTPS /api/v1| R
  REPO --> DB[(MySQL 8)]
  S --> FCM[Firebase Cloud Messaging]
  S --> SMTP[SMTP / SMS gateway]
  S --> STORE[Upload adapter]
  S --> CF[Cloudflare Workers AI]
  S -.->|Socket.IO| APP
```

The API is internally modular — one router/service area per domain — but is
deployed as a single Express application. The PDF's "modular monolith" wording is
interpreted this way; the repository stays multi-project.

## Request lifecycle

1. `helmet`, CORS, JSON body parsing, request-ID and access logging.
2. Rate limiting on sensitive routes.
3. `requireAuth` validates the bearer access token and loads `req.sbmsUser`.
4. `requirePermission` / `requireAnyPermission` / `requireRole` enforces RBAC.
5. `express-validator` validates params, query and body.
6. Controller delegates to a service; the service owns transactions and rules.
7. Response envelope `{ data, meta: { request_id } }` or
   `{ error: { code, message, details, request_id } }`.
8. Socket.IO emits domain events for connected clients.

## Layer rules

| Layer | Owns | Must not |
|---|---|---|
| Router | paths, middleware, validation | business rules |
| Controller | request → service call → response | SQL |
| Service | rules, authorization checks, transactions | Express types |
| Data access | SQL/TypeORM queries | HTTP concerns |
| Client | presentation, optimistic UI | authorization decisions |

## Authentication

- Password login with optional OTP challenge.
- Short-lived access JWT (`JWT_ACCESS_TTL`, default 900s) and rotating refresh
  token (`JWT_REFRESH_TTL`, default 30 days).
- Native clients receive `refresh_token` in the body and store it in secure
  storage; browsers receive an HttpOnly `sbms_refresh` cookie.
- Refresh tokens are bound to `X-Device-ID`, revoked on sign-out, and listed in
  the session manager.
- `users.verification_level` mirrors provider verification for fast reads.

## Realtime

Socket.IO carries booking-chat messages, edits, deletions, read receipts and
typing indicators, plus `notification:new` events for the in-app bell. It is
attached to the same HTTP server and authenticates each handshake with the shared
`resolveSbmsUser` session resolver. The REST API remains authoritative: every
socket write goes through the same service layer, and clients refetch on resume
because sockets drop on mobile networks. No authorization decision relies on a
socket message.

## Support and messaging

Support tickets (`issues` + `issue_messages`) and booking chat (`conversations` +
`messages`) are separate domains. Tickets have staff status, priority, SLA and
internal notes; conversations are participant chat tied to a booking. The web
**Messages** page and the admin **Messages** inbox surface tickets, while booking
chat is opened from a booking. Merging their data would leak staff-only notes and
is deliberately avoided.

## AI review summaries

`reviewSummarizer.service.ts` calls Cloudflare Workers AI over REST and
`reviewSummaries.service.ts` owns the cache and job rules. Reads are database-only;
generation is bounded (review count and character budget), deduplicated per
provider, and chunked for batch runs. A failed inference leaves the last good
summary in place. The model is configurable so a deprecated free-tier model can
be replaced without a code change.

## Uploads

`POST /uploads` creates a session, `PUT /uploads/:id/parts/:n` records a part and
`POST /uploads/:id/complete` finalises metadata. The current adapter only records
metadata; media bytes are expected to be handed to external object storage. This
is why mobile work posts are caption-only in this build.

## Failure behaviour

- Database errors become `INTERNAL_ERROR` with a request ID; details stay in logs.
- Validation errors return field-level `details`.
- Rate limits return `429` with `Retry-After`.
- `GET /ready` reports database and migration readiness; `GET /openapi.json`
  serves the bootstrap contract outside production.

## Related

- [Tech stack](./tech-stack.md)
- [Database schema](./database-schema.md)
- [API contract](../api/index.md)
