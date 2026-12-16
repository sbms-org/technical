---
icon: lucide/table-2
description: Domain tables, relationships and migration rules for the SBMS MySQL schema.
---

# Database Schema

MySQL 8 with TypeORM migrations. `synchronize` is always false; the only way to
change the schema is a versioned migration with a working `down()`.

## Domain groups

| Group | Tables |
|---|---|
| Identity | `users`, `roles`, `permissions`, `role_permissions`, `user_roles`, `user_sessions`, `otp_challenges`, `contact_share_consents` |
| Catalogue | `categories`, `services`, `service_media` |
| Providers | `provider_profiles`, `provider_badges`, `verifications`, `availability_slots` |
| Bookings | `bookings`, `booking_offers`, `booking_events`, `check_in_codes`, `meeting_places`, `booking_mode_proposals` |
| Showcase | `work_posts`, `work_post_media`, `post_consents`, `post_likes`, `post_comments`, `post_views` |
| Trust | `reviews`, `review_dimensions`, `provider_review_summaries`, `reports`, `report_actions` |
| Support | `issues`, `issue_messages`, `issue_sla` |
| Messaging | `conversations`, `conversation_participants`, `messages`, `notifications`, `notification_preferences` |
| Platform | `platform_settings`, `feature_flags`, `notification_templates`, `localization_strings`, `activity_logs` |
| Hiring | `job_posts`, `applications`, `agreements` |
| Dormant | payment, invoice, fee, payout, broker, company and legacy property tables |

## Core relationships

```mermaid
erDiagram
    users ||--o{ user_roles : has
    roles ||--o{ user_roles : grants
    roles ||--o{ role_permissions : includes
    permissions ||--o{ role_permissions : maps
    users ||--o| provider_profiles : owns
    provider_profiles ||--o{ services : offers
    users ||--o{ bookings : client
    provider_profiles ||--o{ bookings : receives
    bookings ||--o{ booking_events : records
    bookings ||--o{ check_in_codes : issues
    bookings ||--o| work_posts : backs
    work_posts ||--o{ post_consents : requires
    bookings ||--o{ reviews : reviewed_by
    provider_profiles ||--o| provider_review_summaries : summarizes
    users ||--o{ issues : reports
    issues ||--o{ issue_messages : contains
```

## Key columns

### `users`
`id`, `phone`, `email`, `password_hash`, `first_name`, `last_name`, `locale`,
`is_active`, `verification_level`, timestamps.

### `provider_profiles`
`user_id`, `display_name`, `bio`, `years_experience`, `service_radius_m`,
`home_lat`, `home_lng`, `is_available`, `accepting_bookings`, `avg_rating`,
`total_bookings`, `completion_rate`.

### `services`
`provider_user_id`, `category_id`, `title`, `description`,
`pricing_model` (`fixed|hourly|per_item|quote`), `base_price_minor`, `currency`,
`duration_min`, `is_remote`, `status`.

### `bookings`
`client_id`, `provider_user_id`, `assigned_staff_id`, `service_id`, `mode`
(`provider_comes|client_goes|third_location|in_person|home_visit`), `status`,
`starts_at`, `ends_at`, `lat`, `lng`, `landmark`, `address_text`,
`meeting_place_id`, `price_minor`, `currency`, `note`.

### `check_in_codes`
`booking_id`, `type` (`arrive|finish`), `code_hash`, `expires_at`, `used_at`,
`issued_by`. A code is valid for 30 minutes and once only.

### `work_posts`
`provider_user_id`, `service_id`, `category_id`, `source_booking_id`, `title_en`,
`title_am`, `caption`, `type`, `status` (`draft|published|hidden`).

### `post_consents`
`work_post_id`, `client_user_id`, `decision` (`granted|limited|denied|revoked`),
`scope`, `created_at`.

### `issues`
`reporter_id`, `booking_id`, `type`, `title`, `description`, `status`
(`new|in_review|waiting_for_user|escalated|resolved|dismissed|closed|reopened`),
`priority` (`normal|high|urgent`), `assigned_to`, `due_at`.

### `reviews`
`booking_id`, `reviewer_id`, `reviewee_id`, `rating`, `comment`,
`is_published`. Provider rating stats (`avg_rating`, `rating_count`,
`total_reviews`) are recomputed from published reviews after a review is written.

### `provider_review_summaries`
`provider_id` (primary key → `provider_profiles.id`), `reviews_hash` (SHA-256 of
the sorted review id/rating/comment set), `review_count`, `summary_text`,
`model_used`, `created_at`, `updated_at`. One row per provider; the hash decides
whether a cached summary is stale.

## Migration rules

1. Files live in `api/src/migrations/`, named `202601010000NN-description.ts`.
2. Every migration implements `up()` and `down()`; `down()` restores the prior
   schema and seed state.
3. Seed data that RBAC depends on belongs in the migration, not a separate script.
4. Never edit an applied migration; add a new one.
5. `GET /ready` fails when pending migrations exist.

## Migration set (revision 2)

`0001`–`0019` build the SBMS schema and seed baseline RBAC. `0020` is the
revision-2 migration:

- adds `verification_level` and `level_granted`;
- retires company/broker roles and grants;
- renames `verify_providers_brokers` → `verify_providers` and
  `configure_platform_fees` → `configure_platform`;
- seeds the final 18 permissions and 42 grants;
- maps issue/report states and priorities;
- gates payment surfaces off.

Later migrations:

- `0021` seeds the curated service catalogue (categories and service types).
- `0022` adds message edit/delete metadata to ticket messages.
- `0023` adds `manage_users`, granted to support agents (`limited`) and
  administrators (`any`).
- `0024` creates `provider_review_summaries` for the cached AI summaries.

Round-trip verification of the full set requires a local MySQL/TiDB instance.
`npm run db:migrate` applies every pending migration and `GET /ready` stays
unready until it does.

## Related

- `api/docs/SCHEMA.md` — column-level reference
- `api/docs/ROLES-MATRIX.md` — RBAC seed
