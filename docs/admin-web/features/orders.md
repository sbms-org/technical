---
icon: lucide/receipt
description: Booking management — listing, detail view, status timeline, and updates.
---

# Bookings

Source: `servicebook-admin/src/pages/Bookings/Bookings.jsx`

## Overview

Full booking lifecycle management with real-time updates via Supabase Realtime.

## Components

| Component | File | Description |
|-----------|------|-------------|
| `BookingFilters` | `components/bookings/BookingFilters.jsx` | Status filter controls |
| `BookingList` | `components/bookings/BookingList.jsx` | Paginated booking table |
| `BookingDetailsModal` | `components/bookings/BookingDetailsModal.jsx` | Full booking details |
| `BookingTimeline` | `components/bookings/BookingTimeline.jsx` | Status history timeline |
| `BookingStatusUpdate` | `components/bookings/BookingStatusUpdate.jsx` | Status change form |

## Service

Source: `servicebook-admin/src/services/bookings.js`

| Function | Description |
|----------|-------------|
| `getBookings({page, limit, search, status})` | List with customer info |
| `getBookingById(id)` | Full detail with items, services, payments |
| `updateBookingStatus(id, status, trackingData)` | Change status + log history + notify customer |
| `updateBooking RequestStatus(id, status)` | Verify/reject booking request |

## Real-Time Updates

```js
// bookingSlice.js — subscribeToBookings middleware
const subscription = supabase
  .channel('bookings-channel')
  .on('postgres_changes',
    { event: '*', schema: 'public', table: 'bookings' },
    (payload) => { dispatch(fetchBookings()); }
  )
  .subscribe();
```

## Related

- [Payments](./payments.md) — Payment transactions
- [Mobile: Bookings](../../mobile/features/bookings.md) — Customer booking view
- [DB: Bookings](../../supabase/tables/bookings.md) — Bookings table schema
