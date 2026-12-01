---
icon: lucide/receipt
description: Incoming booking management — listing, detail view, status updates, and booking request verification.
---

# Bookings

Source: `servicebook-web/src/pages/Bookings/Bookings.jsx`

## Overview

Sellers manage incoming customer bookings with full lifecycle support.

## Components

| Component | File | Description |
|-----------|------|-------------|
| `BookingFilters` | `components/bookings/BookingFilters.jsx` | Status filter |
| `BookingList` | `components/bookings/BookingList.jsx` | Paginated table |
| `BookingDetailsModal` | `components/bookings/BookingDetailsModal.jsx` | Full booking detail |
| `BookingStatusUpdate` | `components/bookings/BookingStatusUpdate.jsx` | Status change form |
| `BookingTimeline` | `components/bookings/BookingTimeline.jsx` | Status history |

## Service

Source: `servicebook-web/src/services/bookings.js`

| Function | Description |
|----------|-------------|
| `getBookings({page, limit, search, status})` | Seller's incoming bookings |
| `getBookingById(id)` | Full detail with items |
| `updateBookingStatus(id, status, trackingData)` | Change status + notify customer |
| `updateBooking RequestStatus(id, status)` | Verify/reject Rx |

## Booking Status Flow

```
pending → confirmed → processing → shipped → delivered
  ↓          ↓
cancelled  cancelled
```

## Notifications

When a seller updates an booking status, a notification is sent to the customer:

```javascript
await notificationService.createNotification({
  user_id: booking.user_id,
  type: 'booking_status',
  title: 'Booking Updated',
  message: `Booking #${bookingNumber} is now ${newStatus}`,
  relatedId: bookingId,
  relatedType: 'booking',
});
```

## Related

- [Dashboard](./dashboard.md) — Booking KPIs
- [Payments](./payments.md) — Payment status
- [Admin: Bookings](../../admin-web/features/bookings.md) — Admin booking oversight
