---
icon: lucide/database
description: Complete reference of all 25 Riverpod providers used in the Flutter app.
---

# Providers (Flutter)

Source: `servicebook/lib/core/providers/`

The app uses **Riverpod ^3.2.1** with 6 provider types covering all state management needs.

## Provider Type Summary

| Type | Count | Usage |
|------|-------|-------|
| `Provider` | 8 | Singletons, computed state |
| `FutureProvider` | 14 | One-shot fetches |
| `FutureProvider.family` | 6 | Parameterized fetches |
| `StreamProvider` | 5 | Real-time subscriptions |
| `NotifierProvider` | 5 | Synchronous mutable state |
| `StateNotifierProvider` | 8 | Async mutable state with actions |
| `AsyncNotifierProvider` | 3 | Async state |

## Provider Index

| Provider | File | Type | Description |
|----------|------|------|-------------|
| [Auth](./auth.md) | `auth_provider.dart` | `StreamProvider` | Auth state stream |
| [Auth](./auth.md) | `user_provider.dart` | `NotifierProvider` | User role |
| [Services](./services.md) | `service_provider.dart` | Mixed | Categories, services, search |
| [Bookings](./bookings.md) | `booking_provider.dart` | Mixed | Booking list, stream, details |
| [Cart](./cart.md) | `cart_provider.dart` | `NotifierProvider` | Cart items |
| [Notifications](./notifications.md) | `notification_provider.dart` | Mixed | List, unread count |
| [Promotions](./promotions.md) | `promotion_provider.dart` | Mixed | Offers, active promotions |
| [Location](./location.md) | `location_provider.dart` | `StateNotifierProvider` | GPS position |
| [Settings](./settings.md) | `profile_provider.dart` | `StateNotifierProvider` | User profile |
| [Settings](./settings.md) | `security_settings_provider.dart` | `StateNotifierProvider` | Security prefs |
| [Settings](./settings.md) | `app_lock_provider.dart` | `StateNotifierProvider` | PIN lock state |
| [Settings](./settings.md) | `locale_provider.dart` | `NotifierProvider` | Language |
| [Settings](./settings.md) | `privacy_conditions_provider.dart` | `StateNotifierProvider` | Privacy consent |
| [Settings](./settings.md) | `ui_provider.dart` | `StateNotifierProvider` | View mode toggle |
| Services | `address_provider.dart` | `AsyncNotifierProvider` | Addresses |
| Services | `wishlist_provider.dart` | `AsyncNotifierProvider` | Wishlist items |
| Services | `bookmark_provider.dart` | `AsyncNotifierProvider` | Bookmarks |
| Chat | `chat_provider.dart` | Multiple | Rooms, messages, unread |
| Service Provider | `service provider_provider.dart` | Multiple | Service Provider state, bookings |
| CMS | `cms_provider.dart` | Multiple | Banners, static pages |
| Featured | `featured_service_provider.dart` | Multiple | Subscriptions, featured |

## Related

- [Architecture](../architecture.md) — Riverpod pattern details
- [Features](../features/) — Feature-specific provider usage
