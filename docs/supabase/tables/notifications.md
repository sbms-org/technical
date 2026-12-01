---
icon: lucide/bell
description: Notifications table — user notifications with type, related entity, and JSONB data payload.
---

# Notifications

Table: `public.notifications`

## Columns

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| `id` | `bigint` | PK auto-increment | Notification ID |
| `user_id` | `uuid` | FK → `profiles(id)` | Recipient |
| `type` | `text` | `'system'` | `booking_created`, `booking_status`, `promotion_activated`, `system`, etc. |
| `title` | `text` | NOT NULL | Notification title |
| `message` | `text` | NOT NULL | Notification body |
| `related_id` | `text` | nullable | FK reference |
| `related_type` | `text` | nullable | Entity type |
| `is_read` | `boolean` | `false` | Read status |
| `read_at` | `timestamptz` | nullable | Read timestamp |
| `data` | `jsonb` | nullable | Arbitrary payload |
| `created_at` | `timestamptz` | `now()` | |

## Indexes

- `idx_notifications_user_id` on `user_id`
- `idx_notifications_user_unread` on `(user_id) WHERE is_read = false`

## Notification Types

| Type | Trigger | Recipients |
|------|---------|------------|
| `booking_created` | New booking placed | Sellers + Admins |
| `booking_status` | Status changed | Customer |
| `service_approved` | Admin approves service | Seller |
| `service_rejected` | Admin rejects service | Seller |
| `service provider_approved` | Admin approves service provider | Applicant |
| `service provider_rejected` | Admin rejects service provider | Applicant |
| `promotion_activated` | Admin starts promotion | All customers |
| `offer_created` | Seller creates offer | Admins |
| `system` | General | Targeted |

## RLS

- Owner: full CRUD on own notifications
- Admin: can insert for any user (`createNotificationForAllCustomers`)

## Related

- [Mobile: Notifications](../../mobile/features/notifications.md) — Notification UI
- [Mobile: Notification Model](../../mobile/models/notification.md) — Flutter model
