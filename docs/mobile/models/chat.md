---
icon: lucide/message-square
description: ChatRoom and ChatMessage data models for the real-time messaging system.
---

# Chat Models

Source: `servicebook/lib/core/models/chat_model.dart`

## ChatRoom — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `createdAt` | `DateTime?` | Room creation |
| `updatedAt` | `DateTime?` | Last activity |
| `lastMessage` | `String?` | Latest message preview |
| `lastMessageType` | `String` | `text`, `image`, `file` |
| `lastMessageAttachmentUrl` | `String?` | Latest attachment |
| `lastMessageAt` | `DateTime?` | Last activity time |
| `serviceId` | `String?` | Context: service inquiry |
| `unreadCount` | `int` | Unread messages count |
| `participantIds` | `List<String>?` | (ignored in JSON) Joined at runtime |
| `otherParticipantName` | `String?` | (ignored in JSON) Computed display name |
| `otherParticipantPhoto` | `String?` | (ignored in JSON) Computed photo |
| `serviceName` | `String?` | (ignored in JSON) Context service |
| `servicePhoto` | `String?` | (ignored in JSON) Context service image |
| `isOnline` | `bool` | (ignored in JSON) Real-time online status |

## ChatMessage — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `chatId` | `String` | FK to chats |
| `senderId` | `String` | FK to profiles |
| `content` | `String` | Message text |
| `createdAt` | `DateTime?` | Sent timestamp |
| `isRead` | `bool` | Read status |
| `type` | `String` | `text`, `image`, `file` |
| `attachmentUrl` | `String?` | Image/file URL |

## Related

- [Chat Feature](../features/chat.md) — Real-time messaging
- [DB: Chats](../../supabase/tables/chats.md) — Chat tables
