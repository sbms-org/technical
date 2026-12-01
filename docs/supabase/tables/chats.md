---
icon: lucide/message-square
description: Chats, chat_participants, and messages tables for real-time messaging between customers and service providers.
---

# Chats & Messages

## chats

Table: `public.chats`

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| `id` | `uuid` | PK | UUID |
| `service_id` | `uuid` | FK → `services(id)` nullable | |
| `booking_id` | `uuid` | FK → `bookings(id)` nullable | |
| `customer_id` | `uuid` | FK → `profiles(id)` | Customer |
| `service provider_id` | `uuid` | FK → `sellers(id)` | Service Provider |
| `is_active` | `boolean` | `true` | |
| `last_message` | `text` | nullable | Preview |
| `last_message_time` | `timestamptz` | nullable | |
| `created_at` | `timestamptz` | `now()` | |

## chat_participants

Table: `public.chat_participants`

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| `id` | `uuid` | PK | UUID |
| `chat_id` | `uuid` | FK → `chats(id)` | |
| `user_id` | `uuid` | FK → `profiles(id)` | |
| `joined_at` | `timestamptz` | `now()` | |

## messages

Table: `public.messages`

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| `id` | `uuid` | PK | UUID |
| `chat_id` | `uuid` | FK → `chats(id)` | Parent chat |
| `sender_id` | `uuid` | FK → `profiles(id)` | Sender |
| `message` | `text` | nullable | |
| `message_type` | `text` | `'text'` | `text`, `image`, `system` |
| `attachment_url` | `text` | nullable | File |
| `is_read` | `boolean` | `false` | |
| `read_at` | `timestamptz` | nullable | |
| `created_at` | `timestamptz` | `now()` | |

## Indexes

- `idx_chats_customer` on `chats(customer_id)`
- `idx_chats_service provider` on `chats(service provider_id)`
- `idx_messages_chat` on `messages(chat_id)`
- `idx_chat_participants_chat` on `chat_participants(chat_id)`

## Related

- [Mobile: Chat](../../mobile/features/chat.md) — Messaging UI
- [Mobile: Chat Model](../../mobile/models/chat.md) — Flutter model
- [Realtime](../realtime.md) — Real-time subscription setup
