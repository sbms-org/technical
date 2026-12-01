---
icon: lucide/star
description: Featured services table — queue of services paid to be featured on the home screen.
---

# Featured Services

Table: `public.featured_services`

## Columns

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| `id` | `uuid` | PK | UUID |
| `service_id` | `uuid` | FK → `services(id)` | Featured service |
| `seller_id` | `uuid` | FK → `sellers(id)` | Owner |
| `start_date` | `timestamptz` | NOT NULL | Feature start |
| `end_date` | `timestamptz` | NOT NULL | Feature end |
| `fee_paid` | `numeric` | `0` | Amount paid |
| `payment_status` | `text` | `'pending'` | `pending`, `completed`, `failed` |
| `is_active` | `boolean` | `true` | Active toggle |
| `position` | `int` | `0` | Sort position |
| `created_at` | `timestamptz` | `now()` | |

## Indexes

- `idx_featured_services_active` on `(is_active, start_date, end_date)`
- `idx_featured_services_seller` on `seller_id`

## Business Logic

- Services with an active `featured_services` entry appear in the home screen featured carousel
- Position determined by `position` column (lower = higher)
- Admin can toggle `is_active` to override
- Seller must have an active subscription with available featured slots

## Related

- [Admin: Featured Services](../../admin-web/features/featured-services.md) — Admin approval
- [Seller: Featured Services](../../seller-web/features/featured-services.md) — Seller purchase
- [Mobile: Subscribe](../../mobile/features/featured-subscriptions.md) — Payment flow
