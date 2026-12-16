---
icon: lucide/globe
description: Client and provider portal — structure, routes and API integration.
---

# Web App

`web/` is the browser client for **clients** and **providers**. It is a React 18
+ TypeScript + Vite SPA using MUI 5 with the retained ServiceBook theme.

## Principles

- Talks only to `/api/v1`; no Supabase, Prisma or direct database access.
- Navigation and actions are permission-aware, but the API is authoritative.
- Access token in memory; refresh token in the HttpOnly `sbms_refresh` cookie
  issued by the API.
- Native/web differences are presentation only.

## Route map

| Area | Routes |
|---|---|
| Public | `/`, `/login`, `/register`, `/forgot-password`, `/verify-otp` |
| Discovery | `/discover`, `/providers/:id`, `/categories/:id` |
| Booking | `/bookings`, `/bookings/:id`, `/services/:id/book` |
| Provider | `/provider`, `/provider/profile`, `/provider/services`, `/provider/bookings`, `/provider/work-posts` |
| Messages | `/messages` (booking chats + support tickets), `/support`, `/support/:id` |
| Trust | `/reviews`, `/issues`, `/issues/:id`, `/reports` |
| Account | `/profile`, `/settings`, `/notifications` |
| Errors | `/403`, `*` |

Role guards redirect users without the required permission to `/403`.

## Key flows

1. **Discovery** — category chips, text search, distance and rating filters.
2. **Provider profile** — services, work posts, verification level, reviews.
3. **Booking request** — date/time, meeting mode, address/GPS, note, with an
   idempotency key.
4. **Booking detail** — timeline, offers, accept/decline, reschedule, cancel,
   check-in and check-out.
5. **Provider workspace** — profile, services, availability, job decisions,
   check-in codes, work posts and consent.
6. **Trust** — reviews, issue threads and safety reporting.

## State and API

- Redux Toolkit slices hold session, notifications and cached lists.
- API services live in `src/services/` and use a shared HTTP client that attaches
  the bearer token, `X-Client-Platform: web`, and handles refresh on `401`.
- Server errors are surfaced with `error.code` and `error.message`; field errors
  map to form inputs.
- Lists use cursor pagination where the API returns `next_cursor`.

## Quality gates

```bash
npm install
npm run lint
npm run build
```

Tests are deferred until the full system is finalized. Build and lint are the
gates.

## Related

- [Getting started](./getting-started.md)
- [Features](./features.md)
- [API contract](../api/index.md)
