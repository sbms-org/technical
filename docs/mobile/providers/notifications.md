---
icon: lucide/bell
description: Notification providers — list, unread count, and service.
---

# Notifications Providers

Source: `servicebook/lib/core/providers/notification_provider.dart`

## Provider Reference

| Provider | Type | Description |
|----------|------|-------------|
| `notificationServiceProvider` | `Provider<NotificationService>` | Singleton service |
| `notificationsProvider` | `FutureProvider<List<AppNotification>>` | User notifications |
| `unreadCountProvider` | `FutureProvider<int>` | Unread notification count |

## Usage

```dart
// Fetch notifications
final notificationsAsync = ref.watch(notificationsProvider);

// Show unread badge count
final unread = ref.watch(unreadCountProvider);
if (unread > 0) Badge(child: Icon(Icons.notifications), label: Text('$unread'));

// Create notification (service)
final notificationService = ref.read(notificationServiceProvider);
await notificationService.createNotification(
  userId: userId,
  type: 'booking_status',
  title: 'Booking Shipped',
  message: 'Your booking #123 is on its way!',
  relatedId: bookingId,
  relatedType: 'booking',
);
```

## Service Methods

Source: `servicebook/lib/core/services/notification_service.dart`

| Method | Description |
|--------|-------------|
| `createNotification(...)` | Insert single notification |
| `createBulkNotifications(userIds, ...)` | Insert for multiple users |
| `notifySellers(bookingId, sellerIds)` | Notify sellers of new booking |
| `notifyAdmins(title, message, ...)` | Notify all admin users |

## Related

- [Notifications Feature](../features/notifications.md) — UI
- [Notification Model](../models/notification.md) — Data model
