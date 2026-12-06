---
icon: lucide/calendar-check
description: Booking creation, offers, status transitions, check-in codes and reviews.
---

# Booking Flow

## Create a booking

`POST /bookings` — requires `Idempotency-Key` and `book_service`.

```json
{
  "service_id": "uuid",
  "starts_at": "2026-12-08T07:00:00.000Z",
  "mode": "provider_comes",
  "lat": 9.0192,
  "lng": 38.7525,
  "address_text": "Bole, near the mosque",
  "note": "Bring a ladder"
}
```

| Field | Rules |
|---|---|
| `starts_at` | ISO 8601 in the future |
| `mode` | `provider_comes`, `client_goes`, `third_location`, `in_person`, `home_visit` |
| `lat` / `lng` | Required for modes where the provider travels |
| `address_text` / `landmark` | Optional free text |
| `note` | Optional, max 500 chars |

The booking starts in `requested`. Address details are hidden from the provider
until the booking is confirmed and active.

## Statuses

```
requested → offered → confirmed → on_the_way → arrived → in_progress → completed
     ↘ declined / expired / cancelled        ↘ no_show
```

`settled` exists for historical payment flows and is treated like `completed` by
clients.

## Provider decisions

| Route | Permission | Effect |
|---|---|---|
| `POST /bookings/:id/confirm` | `confirm_decline_bookings` | `requested → confirmed` |
| `POST /bookings/:id/decline` | `confirm_decline_bookings` | closes as `declined` |
| `POST /bookings/:id/no-show` | `confirm_decline_bookings` | marks `no_show` |
| `POST /bookings/:id/reschedule` | either booking permission | moves `starts_at` |
| `POST /bookings/:id/cancel` | either booking permission | closes as `cancelled` |

## Offers

- `GET /bookings/:id/offers`
- `POST /bookings/:id/offers` with `amount_minor`, optional `message`
- `POST /bookings/:id/offers/:offerId/accept`
- `POST /bookings/:id/offers/:offerId/reject`
- `DELETE /bookings/:id/offers/:offerId` to withdraw

An accepted offer sets the agreed amount and confirms the booking.

## Actions and timeline

- `GET /bookings/:id/available-actions` returns `{ actions: ["confirm", ...] }`
  so clients render only legal buttons.
- `GET /bookings/:id/timeline` returns `booking_events` ordered by time.

## Check-in and check-out

| Route | Actor | Body |
|---|---|---|
| `POST /bookings/:id/check-in-codes` | provider | `{ "type": "arrive" }` or `{ "type": "finish" }` |
| `POST /bookings/:id/check-ins` | either party | `{ "type": "arrive", "code": "123456", "lat": 9.0, "lng": 38.7 }` |

A code is valid for 30 minutes and once. `arrive` moves the booking to `arrived`
and then `in_progress`; `finish` completes it. The check-in route is party
authorized rather than permission gated.

## Engagement extras

The bookings router also exposes:

- mode proposals, third-location proposals and suggested meeting places;
- live location and ETA;
- recurring bookings and waiting list;
- booking reviews.

## Booking shape

List and detail responses include nested `service` and `provider` objects plus
`provider_user_id`, `assigned_staff_id`, `starts_at`, `ends_at`, `status`,
`mode`, `meeting_place`, `price_minor`, `currency` and `note`. `location` is
present only when the viewer is a party and the booking is active.

## Reviews

`POST /bookings/:id/reviews` accepts four integer ratings (1–5):
`quality`, `punctuality`, `communication`, `value`, plus an optional comment.
One review per booking per client.

## Payment is out of scope

The API records the agreed price for reference only. No charge, invoice, receipt,
fee, commission or payout is created.
