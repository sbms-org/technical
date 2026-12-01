---
icon: lucide/star
description: Reviews table — user ratings and reviews for services and service providers.
---

# Reviews

## reviews

Table: `public.reviews`

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| `id` | `uuid` | PK | UUID |
| `user_id` | `uuid` | FK → `profiles(id)` | Reviewer |
| `service_id` | `uuid` | FK → `services(id)` nullable | Service review |
| `service provider_id` | `uuid` | FK → `sellers(id)` nullable | Service Provider review |
| `rating` | `int` | NOT NULL | 1-5 |
| `comment` | `text` | nullable | |
| `images` | `jsonb` | `'[]'` | Photo URLs |
| `is_verified_purchase` | `boolean` | `false` | Purchase verified |
| `is_active` | `boolean` | `true` | Visible |
| `created_at` | `timestamptz` | `now()` | |
| `updated_at` | `timestamptz` | `now()` | |

## Indexes

- `idx_reviews_service` on `reviews(service_id)`
- `idx_reviews_service provider` on `reviews(service provider_id)`

## Related

- [Mobile: Reviews](../../mobile/features/reviews.md) — Review UI
- [Mobile: Review Model](../../mobile/models/review.md) — Flutter model
