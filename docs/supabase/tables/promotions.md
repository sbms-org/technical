---
icon: lucide/megaphone
description: Promotions and offer_services tables for campaign and discount management.
---

# Promotions & Offers

## promotions

Table: `public.promotions`

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| `id` | `uuid` | PK | UUID |
| `title` | `text` | NOT NULL | Campaign name |
| `description` | `text` | nullable | Details |
| `banner_id` | `uuid` | FK → `banners(id)` | Associated banner |
| `status` | `text` | `'draft'` | `draft`, `active`, `ended`, `cancelled` |
| `start_date` | `timestamptz` | NOT NULL | Campaign start |
| `end_date` | `timestamptz` | NOT NULL | Campaign end |
| `created_by` | `uuid` | FK → `profiles(id)` | Admin creator |
| `created_at` | `timestamptz` | `now()` | |
| `updated_at` | `timestamptz` | `now()` | |

## offer_services

Table: `public.offer_services`

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| `id` | `uuid` | PK | UUID |
| `service_id` | `uuid` | FK → `services(id)` | Offered service |
| `promotion_id` | `uuid` | FK → `promotions(id)` | Campaign |
| `service provider_id` | `uuid` | FK → `sellers(id)` | Offering seller |
| `discount_type` | `text` | `'percentage'` | `percentage`, `fixed` |
| `discount_value` | `numeric` | NOT NULL | Discount amount |
| `original_price` | `numeric` | NOT NULL | Price at offer creation |
| `offer_price` | `numeric` | NOT NULL | Computed discounted price |
| `max_quantity` | `int` | nullable | Per-customer limit |
| `is_active` | `boolean` | `true` | Toggle |
| `created_at` | `timestamptz` | `now()` | |
| `updated_at` | `timestamptz` | `now()` | |

## Indexes

- `idx_offer_services_service_id` on `offer_services(service_id)`
- `idx_offer_services_promotion_id` on `offer_services(promotion_id)`
- `idx_offer_services_active` on `offer_services(is_active)`
- `idx_promotions_status` on `promotions(status)`

## Related

- [Banners](./banners.md) — Banner-promotion FK
- [Admin: Promotions](../../admin-web/features/promotions.md) — Admin management
- [Seller: Offers](../../seller-web/features/promotions-offers.md) — Seller offer creation
- [Mobile: Promotions](../../mobile/features/promotions-offers.md) — Customer display
