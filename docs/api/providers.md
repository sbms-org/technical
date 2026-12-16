---
icon: lucide/users
description: Provider discovery, profiles, services, availability and verification.
---

# Providers and Discovery

## Search

`GET /providers`

| Query | Meaning |
|---|---|
| `q` | Free text over display name and services |
| `category_id` | Restrict to a category |
| `lat`, `lng`, `radius_km` | Distance search |
| `available_now` | Only providers currently available |
| `min_rating` | Minimum average rating |
| `limit`, `cursor` | Pagination |

Response: `{ data: [...], meta: { limit, next_cursor, total_count } }`.

Each item carries `id`, `user_id`, `display_name`, `bio`, `avg_rating`,
`total_bookings`, `verification_level`, `is_available`, `accepting_bookings`,
`distance_km` (when coordinates are supplied) and category summaries.

## Public profile

`GET /providers/:id` returns the same fields plus service radius, years of
experience and badges. The joined `avatar_url` comes from `users`, so the public
profile can show the provider's photo. Exact coordinates are never exposed; only
the service area.

`GET /providers/:id/services` (or `GET /services?provider_id=`) lists published
services.

## Public reviews

`GET /providers/:id/reviews`

| Query | Meaning |
|---|---|
| `limit` | Page size, 1–200 (default 50) |
| `offset` | Zero-based offset for older reviews |

Returns published client reviews for that provider, newest first:

```json
{
  "data": {
    "items": [
      {
        "id": "…",
        "booking_id": "…",
        "rating": 5,
        "comment": "…",
        "created_at": "2026-01-01T10:00:00.000Z",
        "reviewer_name": "Client name",
        "reviewer_avatar_url": null,
        "service_title": "Car coloring"
      }
    ],
    "total": 12,
    "limit": 50,
    "offset": 0,
    "has_more": false
  }
}
```

Only `is_published = 1` reviews are returned. The provider id is the
`provider_profiles.id`, matching the profile route, and the query joins
`reviews` to `users` and the reviewed booking's service.

Requires an authenticated viewer with `search_providers_browse_feed` (the same
permission that opens the profile).

## AI review summaries

Summaries are cached in `provider_review_summaries` and keyed by provider profile
id. A GET never calls the AI provider; it reads the cache and reports staleness.

| Route | Auth | Purpose |
|---|---|---|
| `GET /reviews/summaries` | `configure_platform` | Paginated cache list (`page`, `limit`) |
| `GET /reviews/summaries/:providerId` | viewer | Cached summary or `404 SUMMARY_NOT_FOUND` |
| `POST /reviews/summaries/:providerId` | viewer | Generate if missing; `409 SUMMARY_EXISTS` if present |
| `PUT /reviews/summaries/:providerId` | viewer | Regenerate if the review hash changed, or when `{ "force": true }` |
| `POST /reviews/summaries/batch` | `configure_platform` | Generate for `providerIds` or `{ "all": true }` |
| `PUT /reviews/summaries/batch` | `configure_platform` | Regenerate for `providerIds` or `{ "all": true }` |

Summary row: `provider_id`, `reviews_hash` (SHA-256 of sorted review
id/rating/comment), `review_count`, `summary_text`, `model_used`, timestamps,
plus a computed `is_stale` and `current_review_count` on reads.

Behavior worth knowing:

- A `POST` returns `422 NO_REVIEWS` when there is nothing to summarise.
- Hash comparison avoids needless inference; an edited review changes the hash.
- Concurrent requests for one provider share a single in-flight job.
- Batch jobs run in chunks of 3–5 and return `succeeded` / `failed` per provider
  (`207 Multi-Status` when some fail).
- `429 AI_QUOTA_EXCEEDED`, `503 AI_NOT_CONFIGURED` / `AI_AUTH_FAILED` and
  `504 AI_TIMEOUT` leave any cached summary untouched.
- Input is capped (default newest 40 reviews or ~3,000 characters) before it is
  sent to Cloudflare Workers AI. The model is `CF_AI_MODEL`.
- Creating a review refreshes the provider's cached summary in the background
  when Workers AI is configured, so the next profile view is already current.

## Own profile

| Route | Purpose |
|---|---|
| `GET /providers/me/provider-profile` | Current provider profile |
| `PUT /providers/me/provider-profile` | Create or update |
| `GET /providers/me/provider-stats` | Bookings, rating, completion rate |
| `GET/PUT /providers/me/working-hours` | Weekly availability |
| `GET/POST/DELETE /providers/me/service-areas` | Extra coverage areas |
| `GET /providers/me/badges` | Earned badges |
| `GET /providers/verifications/me` | Own verification requests |

Upsert body: `display_name`, `bio`, `years_experience`, `service_radius_m`,
`home_lat`, `home_lng`, `is_available`, `accepting_bookings`.

## Services

| Route | Permission |
|---|---|
| `GET /services`, `GET /services/:id` | public / any signed-in |
| `POST /services` | `manage_profile_services` |
| `PATCH /services/:id` | owner |
| `DELETE /services/:id` | owner |

Create body: `service_type_id` (required, from the curated catalog),
`base_price_minor` (optional; omit or `null` for "price on request"),
`duration_min` (optional), `is_remote`, and `pricing_model`
(`fixed|hourly|per_item|quote`, defaulting to `quote` when no price is set).
Titles and descriptions are derived from the selected service type, so
providers no longer type free-text names for the same work.

## Categories and service types

`GET /categories` is public and returns the active top-level categories with
their English and Amharic names. `GET /service-types?category_id=` returns the
curated services inside a category, each with `name_en`, `name_am`,
`description_en` and `description_am`. Providers pick one category and one
service type when they publish a listing.

Seeded categories include Home Services, Cleaning & Domestic Help, Technical &
Electrical Services, Appliance & Electronics Repair, Dish/Satellite & Internet,
Photography & Videography, Personal Care & Beauty, Events & Catering,
Professional & Digital Services, Tutoring & Languages, Tailoring & Textiles,
Auto & Motorcycle Services, Gardening & Outdoor Work, Security & Caretaking,
Health & Wellness, Transport & Delivery, Daily Labor & Moving, and Freelance &
Errands.

## Verification

`POST /providers/verifications` submits an identity or trade document with
`type`, `level_requested` and `document_url`.

- Support agents can read the queue.
- Only administrators call the decision routes:
  `POST /admin/verifications/:id/approve`,
  `POST /admin/verifications/:id/reject`.
- Approval sets `level_granted` and `users.verification_level`.

The mobile and web clients display the **granted** level, never the requested
level.

## Availability signals

`is_available` means the provider is online now. `accepting_bookings` means new
requests are welcome. Turning `accepting_bookings` off pauses new bookings but
does not cancel confirmed jobs.
