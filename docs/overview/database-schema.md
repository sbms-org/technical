---
icon: lucide/table-2
description: Entity-relationship overview of all 32 database tables across the ServiceBook platform.
---

# Database Schema

> **Legacy revision-1 page.** This page describes the earlier pharmacy/e-commerce baseline. For the current product model see [Revision 2 Overview](./revision-2.md); the client rebuild status is summarised there.

## Entity Relationship Overview

```mermaid
erDiagram
    profiles ||--o| sellers : "service provider_id"
    profiles ||--o{ bookings : "user_id"
    profiles ||--o{ addresses : "user_id"
    profiles ||--o{ reviews : "user_id"
    profiles ||--o{ notifications : "user_id"
    profiles ||--o{ chats : "via chat_participants"
    profiles ||--o{ wishlists : "user_id"

    sellers ||--o{ services : "seller_id"
    sellers ||--o{ bookings : "via booking_items.seller_id"
    sellers ||--o{ featured_service_payments : "service provider_id"
    sellers ||--o{ service provider_subscriptions : "service provider_id"
    sellers ||--o{ analytics : "service provider_id"
    sellers ||--o{ offer_services : "service provider_id"

    categories ||--o{ categories : "parent_id"
    categories ||--o{ services : "category_id"
    brands ||--o{ services : "brand_id"

    services ||--o{ booking_items : "service_id"
    services ||--o{ variant_options : "service_id"
    services ||--o{ variant_combinations : "service_id"
    services ||--o{ reviews : "service_id"
    services ||--o{ wishlist_items : "service_id"
    services ||--o{ offer_services : "service_id"
    services ||--o{ featured_service_payments : "service_id"
    services ||--o{ featured_service_access : "service_id"

    variant_options ||--o{ variant_values : "variant_option_id"
    variant_combinations ||--o{ variant_combination_values : "variant_combination_id"
    variant_values ||--o{ variant_combination_values : "variant_value_id"

    bookings ||--o{ booking_items : "booking_id"
    bookings ||--o{ payments : "booking_id"
    bookings ||--o{ booking_status_history : "booking_id"

    carts ||--o{ cart_items : "cart_id"
    cart_items ||--o| services : "service_id"

    chats ||--o{ messages : "chat_id"
    chats ||--o{ chat_participants : "chat_id"

    promotions ||--o{ offer_services : "promotion_id"
    banners ||--o| promotions : "promotion_id"
```

## Table Inventory

| # | Table | Domain | Key Columns |
|---|-------|--------|-------------|
| 1 | `profiles` | Users | id, email, role, fcm_token, security prefs |
| 2 | `sellers` | Users | id, user_id, store_name, approval_status, bank info |
| 3 | `categories` | Catalog | id, name, parent_id, sort_booking |
| 4 | `brands` | Catalog | id, name, slug, logo |
| 5 | `services` | Catalog | id, seller_id, price, discount, booking request, variants |
| 6 | `variant_options` | Catalog | id, service_id, option_name |
| 7 | `variant_values` | Catalog | id, variant_option_id, value_name |
| 8 | `variant_combinations` | Catalog | id, service_id, sku, price, stock |
| 9 | `variant_combination_values` | Catalog | id, combo_id, value_id |
| 10 | `carts` | Commerce | id, user_id |
| 11 | `cart_items` | Commerce | id, cart_id, service_id, quantity |
| 12 | `addresses` | Users | id, user_id, address_line, city, is_default |
| 13 | `bookings` | Commerce | id, booking_number, user_id, total, status |
| 14 | `booking_items` | Commerce | id, booking_id, service_id, seller_id, price, status |
| 15 | `payments` | Commerce | id, booking_id, tx_ref, amount, status, chapa_response |
| 16 | `booking_status_history` | Commerce | id, booking_id, old_status, new_status, notes |
| 17 | `reviews` | Engagement | id, service_id, user_id, rating, comment |
| 18 | `wishlists` | Engagement | id, user_id |
| 19 | `wishlist_items` | Engagement | id, wishlist_id, service_id |
| 20 | `chats` | Engagement | id, last_message, unread_count |
| 21 | `chat_participants` | Engagement | id, chat_id, user_id |
| 22 | `messages` | Engagement | id, chat_id, sender_id, content, type, attachment |
| 23 | `notifications` | Engagement | id, user_id, type, title, message, related_id, data |
| 24 | `banners` | CMS | id, title, image_url, link_url, position, sort_booking, promotion_id |
| 25 | `static_pages` | CMS | id, title, slug, content |
| 26 | `settings` | CMS | id, key, value, group, type |
| 27 | `analytics` | Analytics | id, service provider_id, booking_id, metrics |
| 28 | `featured_service_payments` | Monetization | id, service_id, service provider_id, duration, status, amount |
| 29 | `service provider_subscriptions` | Monetization | id, service provider_id, type, status, amount, tx_ref |
| 30 | `featured_service_access` | Monetization | id, service_id, date, views, clicks, conversions |
| 31 | `promotions` | Promotions | id, title, status, start_date, end_date, created_by |
| 32 | `offer_services` | Promotions | id, service_id, promotion_id, service provider_id, discount, price |

## Related

- [Full Supabase Schema](../supabase/schema.md) — Complete table definitions with constraints
- [Supabase Tables](../supabase/tables/) — Detailed column-level documentation
- [Migrations](../supabase/migrations.md) — Schema migration history
