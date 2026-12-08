---
icon: lucide/list-checks
description: What the client and provider portal does today.
---

# Web Features

## Client

### Discovery
Category browsing, text search, distance and rating filters, availability toggle
and pagination over `GET /providers`.

### Provider profile
Bio, verification level, rating, completed bookings, services, work posts and
reviews. A provider that is not accepting bookings disables the book action.

### Booking request
Date and time picker, meeting-mode selector, address or GPS for travel modes,
MapTiler-backed map pin for the exact place, note field, client-side validation
and `Idempotency-Key`. A failed request keeps a draft in local storage.

### Bookings
Tabs for active, completed, cancelled and all. Detail shows service, provider,
timeline, meeting place, location when active, price and actions returned by
`available-actions`.

### Check-in and check-out
Provider generates a 6-digit code/QR; the client enters or scans it. Codes expire
after 30 minutes. Check-out completes the booking.

### Reviews
Four ratings plus a comment, submitted after completion.

### Issues
Create an issue from a booking or the support page, reply in the thread, close
and reopen. Priority and status are visible; internal notes are staff-only.

## Provider

### Workspace
Profile summary, availability toggles, stats, verification status, badges and
quick actions.

### Profile and services
Display name, bio, experience, service radius, home base, and services with
`fixed|hourly|per_item|quote` pricing, duration and remote flag.

### Booking decisions
Confirm, decline, make an offer, accept/reject offers, reschedule, cancel and
mark no-show. Actions come from the API, not hardcoded guesses.

### Check-in codes
Generate arrival and completion codes and show the QR to the client.

### Work posts
Draft or publish posts. A post backed by a completed booking requires recorded
client consent before it can be published.

## Shared

- Profile editing, language (English/Amharic), notification preferences.
- Active sessions and sign-out-all.
- Notifications list and unread badge.
- Permission-aware menu; unauthorized routes redirect to `/403`.

## Deliberately absent

Products, carts, orders, pharmacy subscriptions, Chapa, delivery tracking,
wishlists and promotions. They belonged to the retired e-commerce product.
