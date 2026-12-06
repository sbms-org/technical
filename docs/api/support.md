---
icon: lucide/life-buoy
description: Issues, messages, reports, reviews and the read-only support scope.
---

# Support and Trust

## Issues

| Route | Who |
|---|---|
| `POST /issues` | Anyone with `create_issues_reports` |
| `GET /issues` | Reporter sees own; support sees the queue |
| `GET /issues/:id` | Reporter or platform staff |
| `PATCH /issues/:id` | Support/administrator |
| `POST /issues/:id/messages` | Participants; staff may mark internal |
| `POST /issues/:id/close` | Reporter or platform |
| `POST /issues/:id/reopen` | Reporter |
| `GET /issues/:id/sla` | Support/administrator |

Create body: `type`, `title`, `description`, `priority`
(`normal|high|urgent`), optional `booking_id`.

Message body: `{ "content": "...", "visibility": "internal" }`. Internal notes
are hidden unless the viewer is support or an administrator.

### Issue states

`new`, `in_review`, `waiting_for_user`, `escalated`, `resolved`, `dismissed`,
`closed`, `reopened`.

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

Aggregates update `provider_profiles.avg_rating`.

## Work posts and consent

- Public feed: `GET /work-posts`.
- Own posts: `GET /work-posts/me`.
- Create, publish, hide and comment per the showcase router.
- A post tied to a completed booking needs recorded consent
  (`post_consents.decision` in `granted|limited|denied|revoked`) before publish.
- Likes, comments and views are counters; they never affect authorization.

## Support-agent scope

Support agents get read access to issues, reports, moderation and verification
lists. They cannot approve verification, change report outcomes, edit platform
settings, feature flags, localization or user roles. Administrator-only routes
enforce this with `requireRole('administrator')`.

## Notifications

`GET /notifications`, `POST /notifications/:id/read`,
`GET/PUT /notifications/preferences`. Preference fields are `push_enabled`,
`sms_enabled`, `email_enabled`, `booking_updates`, `marketing` (0/1).

## Knowledge base and surveys

`GET /kb-articles`, `GET /kb-articles/:slug`, and the survey routes provide
self-service support content. Surveys accept responses from authenticated users.
