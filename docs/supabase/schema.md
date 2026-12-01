---
icon: lucide/table-2
description: Full database schema reference with all 32 tables, columns, types, and constraints.
---

# Database Schema

## Entity-Relationship Diagram

!!! info "Diagram needed"
    Place full ERD at `assets/images/supabase/erd.png`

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
        sellers ||--o{ featured_service_payments : "service provider_id"
        sellers ||--o{ service provider_subscriptions : "service provider_id"
        sellers ||--o{ analytics : "service provider_id"
        sellers ||--o{ offer_services : "service provider_id"
        categories ||--o{ categories : "parent_id"
        categories ||--o{ services : "category_id"
        brands ||--o{ services : "brand_id"
        services ||--o{ booking_items : "service_id"
        services ||--o{ reviews : "service_id"
        services ||--o{ offer_services : "service_id"
        bookings ||--o{ booking_items : "booking_id"
        bookings ||--o{ payments : "booking_id"
        bookings ||--o{ booking_status_history : "booking_id"
        chats ||--o{ messages : "chat_id"
        promotions ||--o{ offer_services : "promotion_id"
        banners ||--o| promotions : "promotion_id"
    ```

## Table Reference

| # | Table | Schema | Key Columns | Description |
|---|-------|--------|-------------|-------------|
| 1 | [profiles](./tables/profiles.md) | `public` | id, email, role, fcm_token | User profiles (extends auth.users) |
| 2 | [sellers](./tables/sellers.md) | `public` | id, user_id, store_name, approval_status | Service Provider registrations |
| 3 | [categories](./tables/categories.md) | `public` | id, name, parent_id, sort_booking | Service categories (hierarchical) |
| 4 | [brands](./tables/categories.md) | `public` | id, name, slug, logo | Service manufacturers |
| 5 | [services](./tables/services.md) | `public` | id, seller_id, price, sku, images | Service/services |
| 6 | [variant_options](./tables/services.md) | `public` | id, service_id, option_name | Variant definitions |
| 7 | [variant_values](./tables/services.md) | `public` | id, variant_option_id, value_name | Variant values |
| 8 | [variant_combinations](./tables/services.md) | `public` | id, service_id, sku, price, stock | SKU-level variants |
| 9 | [variant_combination_values](./tables/services.md) | `public` | id, combo_id, value_id | Junction table |
| 10 | [carts](./tables/bookings.md) | `public` | id, user_id | Shopping carts |
| 11 | [cart_items](./tables/bookings.md) | `public` | id, cart_id, service_id, quantity | Cart line items |
| 12 | [addresses](./tables/addresses.md) | `public` | id, user_id, city, is_default | Shipping addresses |
| 13 | [bookings](./tables/bookings.md) | `public` | id, booking_number, user_id, total, status | Customer bookings |
| 14 | [booking_items](./tables/bookings.md) | `public` | id, booking_id, service_id, seller_id, price | Booking line items |
| 15 | [payments](./tables/bookings.md) | `public` | id, booking_id, tx_ref, amount, status | Chapa transactions |
| 16 | [booking_status_history](./tables/bookings.md) | `public` | id, booking_id, old_status, new_status | Status audit log |
| 17 | [reviews](./tables/reviews.md) | `public` | id, service_id, user_id, rating, comment | Service reviews |
| 18 | [wishlists](./tables/bookings.md) | `public` | id, user_id | User wishlists |
| 19 | [wishlist_items](./tables/bookings.md) | `public` | id, wishlist_id, service_id | Wishlist items |
| 20 | [chats](./tables/chats.md) | `public` | id, last_message, unread_count | Chat conversations |
| 21 | [chat_participants](./tables/chats.md) | `public` | id, chat_id, user_id | Chat membership |
| 22 | [messages](./tables/chats.md) | `public` | id, chat_id, sender_id, content | Chat messages |
| 23 | [notifications](./tables/notifications.md) | `public` | id, user_id, type, title, data (jsonb) | User notifications |
| 24 | [banners](./tables/banners.md) | `public` | id, title, image_url, position, promotion_id | Homepage banners |
| 25 | [static_pages](./tables/settings.md) | `public` | id, title, slug, content | CMS pages |
| 26 | [settings](./tables/settings.md) | `public` | id, key, value, group | System settings |
| 27 | [analytics](./tables/services.md) | `public` | id, service provider_id, booking_id, metrics | Seller analytics |
| 28 | [featured_service_payments](./tables/featured-services.md) | `public` | id, service_id, service provider_id, status, amount | Paid service boosts |
| 29 | [service provider_subscriptions](./tables/subscriptions.md) | `public` | id, service provider_id, type, status, amount | Subscription plans |
| 30 | [featured_service_access](./tables/featured-services.md) | `public` | id, service_id, date, views, clicks | Access tracking |
| 31 | [promotions](./tables/promotions.md) | `public` | id, title, status, start_date, end_date | Campaign timelines |
| 32 | [offer_services](./tables/promotions.md) | `public` | id, service_id, promotion_id, discount_type, offer_price | Seller discounts |

## Indexes

Key performance indexes include:
- `idx_services_seller_id` on `services(seller_id)`
- `idx_services_category_id` on `services(category_id)`
- `idx_bookings_user_id` on `bookings(user_id)`
- `idx_bookings_booking_status` on `bookings(booking_status)`
- `idx_notifications_user_id` on `notifications(user_id)`
- `idx_offer_services_service_id` on `offer_services(service_id)`
- `idx_service provider_subscriptions_service provider_status` on `service provider_subscriptions(service provider_id, status)` WHERE `status = 'active'`

## Related

- [Tables Reference](./tables/) — Detailed column-level documentation
- [Overview: Database Schema](../overview/database-schema.md) — ERD overview
