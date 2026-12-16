---
icon: lucide/list-checks
description: Every mobile screen, what it calls and how the role gaps are handled.
---

# Mobile Features

## Authentication

- **Splash** restores the session and routes by role.
- **Login** supports password and OTP challenge.
- **Register** collects name, phone, email, password and role.
- **Forgot password** requests and confirms a reset code.
- **Verify OTP** completes login or reset.

## Client

### Discover
Category chips, search, location filter, a MapTiler provider map and provider
cards from `GET /providers`. Tapping a card or pin opens the profile.

### Provider profile
Bio, verification, rating, availability, services, **reviews**, an **AI review
summary**, work posts and a **Book** action per service. The review section sits
between Services and Work posts. When no summary exists, **Summarize reviews**
generates one; an existing summary offers **Regenerate** and shows a "New
reviews" hint when the review set changed. Disabled when the provider is not
accepting bookings.

### Book service
Date/time, meeting mode, address or GPS, note and draft recovery. Sends
`POST /bookings` with an idempotency key.

## Bookings

- **List** filters active/completed/cancelled/all from `GET /bookings`.
- **Detail** shows service, provider, timeline, location when active, price and
  buttons from `GET /bookings/:id/available-actions`.
- Actions: confirm, decline, offer, accept/reject offer, reschedule, cancel,
  no-show.
- **Check-in**: provider generates arrival/completion codes; client enters or
  scans them. The QR dialog renders with `qr_flutter`; the scanner uses
  `mobile_scanner`.
- **Message**: the booking detail opens or creates the booking conversation and
  pushes the chat screen.
- **SOS** inside an active booking shares location with the safety team.

## Provider

- **Dashboard** — profile, availability toggles, stats, verification, badges,
  services and quick actions.
- **Profile form** — display name, bio, experience, radius, home base.
- **Add service** — category, pricing model, price, duration, remote flag.
- **Work posts** — list, publish drafts, create a caption-only post.

## Support

- **Support tab** on every role (clients, providers, support agents and
  administrators) driven by `RoleShell`.
- **Ticket queue** with open/closed filters, newest activity first.
- **Create ticket** from a booking or generally, with draft recovery.
- **Ticket detail** thread, staff status/priority update, internal notes,
  message edit/delete, close and reopen.
- **Live refresh**: the ticket detail polls every 12 seconds while open, so
  support replies appear without a manual pull.

## Console

- **Overview** — user, booking and issue metrics. No revenue panel because
  payments are out of scope.
- **Verifications** — queue; support reads, administrator decides.
- **Reports** — queue; support reads, administrator updates status.

## Profile

- **Profile** — identity, roles, verification, switch role.
- **Edit profile** — name, phone, email.
- **Settings** — language, notification preferences, sign out all devices.
- **Notifications** — list and mark read.

## Deliberately absent

Cart, checkout, orders, pharmacy, subscriptions, Chapa, image picking and media
upload. Upload sessions exist in the API but only record metadata, so work posts
are text-only here.

## Verification checklist

- `flutter analyze` clean.
- `flutter build apk --debug` succeeds.
- Login, discovery, booking, check-in and issue creation exercise the live API.
