---
icon: lucide/package
description: Booking providers — list, real-time stream, and detail.
---

# Bookings Providers

Source: `servicebook/lib/core/providers/booking_provider.dart`

## Provider Reference

| Provider | Type | Description |
|----------|------|-------------|
| `bookingsProvider` | `StateNotifierProvider<AsyncValue<List<Booking>>>` | Booking list with CRUD actions |
| `bookingStreamProvider` | `StreamProvider<List<Map<String, dynamic>>>` | Real-time booking updates |
| `bookingDetailsProvider` | `FutureProvider.family<Map<String, dynamic>, String>` | Single booking detail |

## Booking Stream (Real-time)

```dart
final bookingStreamProvider = StreamProvider<List<Map<String, dynamic>>>((ref) {
  final userId = ref.watch(currentUserProvider)?.id;
  if (userId == null) return Stream.value([]);

  return supabase
    .from('bookings')
    .stream(primaryKey: ['id'])
    .eq('user_id', userId)
    .booking('created_at', ascending: false);
});
```

Bookings update in real-time as sellers/admins change booking statuses.

## Usage

```dart
final bookingsAsync = ref.watch(bookingsProvider);
final bookings = ref.watch(bookingStreamProvider);
final details = ref.watch(bookingDetailsProvider(bookingId));
```

## Related

- [Bookings Feature](../features/bookings.md) — UI and API
- [Booking Model](../models/booking.md) — Data model fields
