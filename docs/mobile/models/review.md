---
icon: lucide/star
description: Review and ReviewUser data models for the service review system.
---

# Review Models

Source: `servicebook/lib/core/models/review_model.dart`

## Review — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `serviceId` | `String` | FK to services |
| `userId` | `String` | FK to profiles |
| `rating` | `int` | 1-5 star rating |
| `comment` | `String?` | Review text |
| `createdAt` | `DateTime` | Creation timestamp |
| `updatedAt` | `DateTime` | Last update |
| `user` | `ReviewUser?` | Included reviewer info |

## ReviewUser — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `firstName` | `String?` | Reviewer first name |
| `lastName` | `String?` | Reviewer last name |
| `profilePictureUrl` | `String?` | Reviewer avatar |

## Related

- [Reviews Feature](../features/reviews.md) — Review UI
- [DB: Reviews](../../supabase/tables/reviews.md) — Reviews table
