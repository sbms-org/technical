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
experience and badges. Exact coordinates are never exposed; only the service
area.

`GET /providers/:id/services` (or `GET /services?provider_id=`) lists published
services.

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
