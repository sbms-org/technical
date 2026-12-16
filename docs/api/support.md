---
icon: lucide/life-buoy
description: Support tickets, conversations, reports, reviews and the scoped support role.
---

# Support and Trust

Support is split into two independent systems:

- **Issues** are support tickets with a staff workflow, SLA and internal notes.
- **Conversations** are booking chat between the client and provider.

The web and mobile clients present both in one **Messages** area, but the API and
data model stay separate.

## Support tickets (issues)

| Route | Who |
|---|---|
| `POST /issues` | Anyone with `create_issues_reports` |
| `GET /issues` | Reporter sees own; platform staff see the queue |
| `GET /issues/:id` | Reporter, booking parties or platform staff |
| `PATCH /issues/:id` | Support/administrator (`handle_issues_reports`) |
| `GET /issues/:id/messages` | Participants |
| `POST /issues/:id/messages` | Participants; staff may post internal notes |
| `PATCH /issues/:id/messages/:messageId` | Message author or platform staff |
| `DELETE /issues/:id/messages/:messageId` | Message author or platform staff |
| `POST /issues/:id/resolve` | Support/administrator |
| `POST /issues/:id/close` | Reporter or platform |
| `POST /issues/:id/reopen` | Reporter |
| `GET /issues/:id/sla` | Support/administrator |

Create body: `type`, `title`, `description`, `priority`
(`normal|high|urgent`), optional `booking_id`. Reporter visibility also covers
anyone on the linked booking (client, provider, assigned staff, broker or active
company member), so both sides of a job can follow the same ticket.

Message body: `{ "content": "...", "visibility": "internal" }`. Internal notes are
hidden unless the viewer is support or an administrator; the list route filters
`is_internal = 1` for everyone else. Message edits and deletes are limited to the
author or platform staff.

`GET /issues` is cursor-paginated and returns a ticket summary with
`reporter_name`, `last_message_preview`, `last_message_at`, `message_count`, and
`next_cursor`. Ordering is by the newest message, so active tickets rise to the
top.

Resolve body: `{ "outcome": "resolved|refund|partial_refund|warning|suspension",
"refund_amount_minor": 0 }` (`refund_amount_minor` applies to refund outcomes).

### Issue states

`new`, `in_review`, `waiting_for_user`, `escalated`, `resolved`, `dismissed`,
`closed`, `reopened`.

## Booking conversations

Booking chat uses the communication router.

| Route | Purpose |
|---|---|
| `GET /conversations` | Conversations the viewer participates in |
| `POST /conversations` | Create or reuse one for `context_type` (`booking`, `support`, `broadcast`) and optional `context_id` |
| `GET /conversations/:id` | Conversation with participants |
| `GET /conversations/:id/messages` | Cursor-paginated messages |
| `POST /conversations/:id/messages` | Send text and/or `media_url` |
| `PATCH /conversations/:id/messages/:messageId` | Edit own message |
| `DELETE /conversations/:id/messages/:messageId` | Delete own message |
| `POST /conversations/:id/read` | Mark read and advance the read receipt |
| `PATCH /conversations/:id/participants/me` | Mute until `muted_until` |

Booking chat is opened from the booking detail screen (**Message**), which
creates or reuses the booking conversation and then routes to it. Contact sharing
is explicit: `POST /bookings/:bookingId/contact-share-requests` followed by
`grant`, `decline` or `revoke` on `/contact-share-requests/:requestId`.

Conversations are access-checked per participant. Opening a booking chat never
exposes another booking's thread.

## Reports

User reports cover trust and safety signals. Report states are `new`,
`in_review`, `resolved`, `dismissed`. Support reviews reports; only an
administrator sets the outcome. Report rows carry `target_type`, `reason`,
`subject_type`, `subject_id` and `outcome`.

## Reviews

Reviews are created through the booking (`POST /bookings/:id/reviews`) and read
through provider and booking endpoints. Dimensions:

- quality
- punctuality
- communication
- value

Aggregates update `provider_profiles.avg_rating`, `rating_count` and
`total_reviews` from published reviews only.

Additional reads:

- `GET /providers/:id/reviews` — public published reviews with reviewer name,
  avatar, rating, comment, date and service title.
- `GET /reviews/me` — reviews the viewer wrote.
- `GET /me/reviews` — reviews the viewer received (providers).
- `POST /reviews/:reviewId/report` — report a review.

AI summaries of a provider's reviews are cached and exposed under
`/reviews/summaries`; see [Providers and Discovery](./providers.md#ai-review-summaries).

## Work posts and consent

- Public feed: `GET /work-posts`.
- Own posts: `GET /work-posts/me`.
- Create, publish, hide and comment per the showcase router.
- A post tied to a completed booking needs recorded consent
  (`post_consents.decision` in `granted|limited|denied|revoked`) before publish.
- Likes, comments and views are counters; they never affect authorization.

## Support-agent scope

Support agents get read access to issues, reports, moderation and verification
lists. They can reply to tickets, post internal notes, edit their own messages
and work the queue. They cannot approve verification, change report outcomes,
edit platform settings, feature flags, localization or administrator accounts.

The `manage_users` permission is delegated with scope:

| Actor | Can create/edit/suspend |
|---|---|
| Administrator (`manage_users: any`) | Every account and role |
| Support agent (`manage_users: limited`) | Only accounts whose active roles are a subset of `client` and `provider` |

`/admin/users` enforces this in the service layer, not just the menu. A support
agent cannot see or modify support/administrator accounts, and cannot grant a
role above client/provider.

## Notifications

`GET /notifications`, `POST /notifications/:id/read`,
`GET/PUT /notification-preferences`. Preference fields are `push_enabled`,
`sms_enabled`, `email_enabled`, `booking_updates`, `marketing` (0/1).

Support activity notifies the other side: a platform reply notifies the reporter,
and a reporter reply notifies platform staff and the assigned agent. In-app rows
are the source of truth; FCM delivery is best-effort.

## Knowledge base and surveys

`GET /kb-articles`, `GET /kb-articles/:slug`, and the survey routes provide
self-service support content. Surveys accept responses from authenticated users.
