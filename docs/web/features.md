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
Bio, verification level, rating, completed bookings, services, **reviews**,
**AI review summary** and work posts. The review section sits between Services
and Work posts and shows every published review with the reviewer name, avatar,
rating, comment, date and service. A provider that is not accepting bookings
disables the book action.

### Reviews and the AI summary
The **What other clients say** section loads a cached summary of the provider's
published reviews. When no summary exists, **Summarize reviews** generates one on
demand through the API's Cloudflare Workers AI integration. Once a summary is
cached, **Regenerate** refreshes it; a **New reviews** chip appears when the
review set has changed since the cached summary. Summaries are written only from
review text and are shown with the review count and model.

### Booking request
Date and time picker, meeting-mode selector, address or GPS for travel modes,
MapTiler-backed map pin for the exact place, note field, client-side validation
and `Idempotency-Key`. A failed request keeps a draft in local storage.

### Bookings
Tabs for active, completed, cancelled and all. Detail shows service, provider,
timeline, meeting place, location when active, price and actions returned by
`available-actions`. A **Message** action on the booking detail creates or reuses
the booking conversation and opens it.

### Check-in and check-out
Provider generates a 6-digit code/QR; the client enters or scans it. Codes expire
after 30 minutes. Check-out completes the booking.

### Reviews
Four ratings plus a comment, submitted after completion.

### Issues
Create an issue from a booking or the support page, reply in the thread, close
and reopen. Priority and status are visible; internal notes are staff-only.
Authors can edit or delete their own ticket messages.

## Messages

The **Messages** page is a hub with two tabs:

- **Booking chats** — conversations tied to a booking, with message history, read
  state and mute. Booking conversations come from `/conversations`.
- **Support tickets** — the ticket inbox backed by `/issues`. Clients and
  providers see their own tickets; support agents and administrators see the
  queue. Staff can post internal notes, resolve with an outcome, and use the SLA
  view.

The two systems stay separate in the API even though they share a page. Direct
links are `/messages?tab=chats`, `/messages?tab=support`, `/support` and
`/support/:id`.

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
