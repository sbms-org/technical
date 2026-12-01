---
icon: lucide/star
description: Service review system — create, read, update, and delete reviews.
---

# Reviews

Source: Various files in `servicebook/lib/`

## Pages

Reviews are embedded into service detail pages as a section rather than a standalone page.

| Component | File | Description |
|-----------|------|-------------|
| Rating summary | `features/service provider/presentation/pages/service_details_page.dart` | Aggregate rating display |
| Review list | `features/service provider/presentation/pages/service_details_page.dart` | Individual review cards |

## Providers

Source: `servicebook/lib/core/providers/review_provider.dart`

| Provider | Type | Description |
|----------|------|-------------|
| `serviceReviewsProvider` | `FutureProvider.family<String>` | Reviews for a service |
| `reviewNotifierProvider` | `StateNotifierProvider<AsyncValue<void>>` | Create/update/delete review |

## API

Source: `servicebook/lib/core/api/review_api.dart`

| Method | Description |
|--------|-------------|
| `fetchServiceReviews(serviceId)` | List reviews for service |
| `createReview(serviceId, rating, comment)` | Submit new review |
| `updateReview(reviewId, rating, comment)` | Edit existing review |
| `deleteReview(reviewId)` | Remove review |

## Review Model

Source: `servicebook/lib/core/models/review_model.dart`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | Primary key |
| `serviceId` | `String` | FK to services |
| `userId` | `String` | FK to profiles |
| `rating` | `int` | 1-5 star rating |
| `comment` | `String?` | Review text |
| `createdAt` | `DateTime` | Timestamp |
| `user` | `ReviewUser?` | Includes `firstName`, `lastName`, `profilePictureUrl` |

## Related

- [Services](./services.md) — Review display on detail page
- [DB: Reviews](../../supabase/tables/reviews.md) — Reviews table schema
