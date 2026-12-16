---
icon: lucide/check-check
description: Console capabilities and the read-only boundaries for support agents.
---

# Admin Features

## Dashboard

Counts of users, active users, bookings (open/completed) and open issues from
`GET /admin/dashboard`. Revenue is not presented because payments are out of
scope.

## Verifications

- Filter by pending, approved and rejected.
- Detail shows applicant, contact, type, requested level, document reference and
  submission time.
- **Support** can review and annotate but not decide.
- **Administrator** approves with a granted level or rejects with a reason.
- The applicant sees the granted level, not the requested one.

## Users

- Cursor-paginated list with role codes and active state.
- Create accounts, edit profile fields, grant or revoke roles, suspend and
  restore.
- Role changes take effect on the user's next login/switch-role.
- **Administrators** manage every account and role.
- **Support agents** hold the same `manage_users` permission with `limited`
  scope: they only see and modify accounts whose active roles are a subset of
  `client` and `provider`, and can only assign those two roles.

## Messages

- Support inbox backed by `/issues`, at `/messages`.
- Tickets show reporter, priority, status, message preview and age, ordered by
  newest activity.
- Open a ticket to reply, post an internal note, change status/priority, resolve
  with an outcome, and read SLA information.
- Internal notes are hidden from the reporter; authors and staff can edit or
  delete their own messages.
- Booking conversations remain a separate system and are not shown here as
  tickets.

## Reports and trust

- Report list with target, reason, state and age.
- Support can read and route; administrators set `new`, `in_review`, `resolved`
  or `dismissed` and record an outcome.
- Export is administrator-only, requires an idempotency key and returns a job id
  that is polled through the export endpoint.

## Issues

- Queue filtered by open/closed and priority.
- Thread view with internal-note toggle for staff.
- Close, reopen and SLA information.
- Support owns day-to-day handling; escalated issues remain visible to admins.

## Categories and meeting places

Administrators manage the four seeded categories (move/disable) and the meeting
place catalogue used by third-location bookings.

## Configuration

- **Platform settings** — key/value pairs read by the API.
- **Feature flags** — enable or disable optional behaviour.
- **Notification templates** — push/SMS/email copy.
- **Localization strings** — English/Amharic overrides.

## Activity log

Audit entries with actor, action, entity, IP and time. Support sees the subset
needed for issues, moderation and reports; administrators see everything.

## Not present

Product/order/promotion CMS, subscriptions, featured products, payment
reconciliation and Chapa settings — all retired with the e-commerce product.
