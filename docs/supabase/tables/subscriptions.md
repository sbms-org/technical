---
icon: lucide/crown
description: Subscriptions table — service provider subscription plans for visibility and featured service slots.
---

# Subscriptions

## subscription_plans

Table: `public.subscription_plans`

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| `id` | `uuid` | PK | UUID |
| `name` | `text` | NOT NULL | Plan name |
| `description` | `text` | nullable | |
| `price` | `numeric` | NOT NULL | Monthly fee |
| `duration_days` | `int` | `30` | Billing period |
| `max_services` | `int` | `0` | Service limit (0 = unlimited) |
| `max_featured_services` | `int` | `0` | Featured slots |
| `has_delivery` | `boolean` | `false` | Delivery feature |
| `has_analytics` | `boolean` | `false` | Reports access |
| `has_promotions` | `boolean` | `false` | Offer creation |
| `visibility_priority` | `int` | `0` | Higher = better rank |
| `is_active` | `boolean` | `true` | |
| `created_at` | `timestamptz` | `now()` | |

## service provider_subscriptions

Table: `public.service provider_subscriptions`

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| `id` | `uuid` | PK | UUID |
| `seller_id` | `uuid` | FK → `sellers(id)` | Service Provider |
| `plan_id` | `uuid` | FK → `subscription_plans(id)` | Plan |
| `status` | `text` | `'active'` | `active`, `expired`, `cancelled`, `pending` |
| `start_date` | `timestamptz` | NOT NULL | |
| `end_date` | `timestamptz` | NOT NULL | |
| `auto_renew` | `boolean` | `true` | |
| `payment_status` | `text` | `'pending'` | |
| `price_paid` | `numeric` | NOT NULL | |
| `created_at` | `timestamptz` | `now()` | |

## Indexes

- `idx_subscriptions_seller` on `service provider_subscriptions(seller_id)`
- `idx_subscriptions_status` on `service provider_subscriptions(status)`

## Related

- [Admin: Subscriptions](../../admin-web/features/subscriptions.md) — Plan + subscription management
- [Seller: Subscriptions](../../seller-web/features/subscriptions.md) — Plan viewing
- [Mobile: Featured Subscriptions](../../mobile/features/featured-subscriptions.md) — Mobile plan listing
