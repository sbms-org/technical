---
icon: lucide/package
description: Booking lifecycle — creation, listing, detail view, tracking, and status history.
---

# Bookings

Source: `servicebook/lib/features/bookings/` + `public/`

## Pages

| Page | File | Description |
|------|------|-------------|
| `CustomerBookingListPage` | `features/bookings/presentation/pages/customer_booking_list_page.dart` | Customer booking history |
| `BookingDetailsPage` | `features/bookings/presentation/pages/booking_details_page.dart` | Full booking detail |
| `TrackBookingPage` | `features/bookings/presentation/pages/track_booking_page.dart` | Real-time booking tracking |
| `PaymentSuccessPage` | `features/bookings/presentation/pages/payment_success_page.dart` | Post-payment confirmation |
| `BookingsPage` | `features/public/presentation/pages/bookings_page.dart` | Alternative booking list |

## API

Source: `servicebook/lib/core/api/booking_api.dart`

| Method | Description |
|--------|-------------|
| `createBooking(items, shippingAddress, paymentMethod, notes)` | Place booking (also triggers notifications) |
| `fetchBookings()` | Get current user's bookings |
| `fetchUserBookings()` | Bookings with items and status |
| `getBookingById(bookingId)` | Full booking details |
| `updatePaymentStatus(bookingId, status)` | Update after Chapa callback |
| `cancelBooking(bookingId, reason)` | Cancel with reason |
| `fetchBookingStatusHistory(bookingId)` | Status change timeline |

## Booking States

```
pending → confirmed → processing → shipped → delivered
  ↓          ↓
cancelled  cancelled
```

Each status transition is logged in `booking_status_history` with:
- Old status, new status
- Updated by (user/admin/system)
- Optional notes
- Timestamp

## Providers

| Provider | Type | Description |
|----------|------|-------------|
| `bookingsProvider` | `StateNotifierProvider<AsyncValue<List<Booking>>>` | Booking list |
| `bookingStreamProvider` | `StreamProvider<List<Map<String, dynamic>>>` | Real-time booking updates |
| `bookingDetailsProvider` | `FutureProvider.family<String>` | Single booking detail |

## Real-Time Updates

Bookings use Supabase Realtime subscriptions:

```dart
final bookingStreamProvider = StreamProvider<List<Map<String, dynamic>>>((ref) {
  final api = ref.read(bookingApiProvider);
  return api.supabase
    .from('bookings')
    .stream(primaryKey: ['id'])
    .eq('user_id', userId);
});
```

This means the booking list and tracking page update automatically when the seller or admin changes the status.

## Related

- [Cart & Checkout](./cart.md) — Booking creation flow
- [Payments](./payments.md) — Payment processing
- [Notifications](./notifications.md) — Booking status notifications
- [DB: Bookings](../../supabase/tables/bookings.md) — Bookings table schema
