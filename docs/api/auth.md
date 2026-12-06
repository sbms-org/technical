---
icon: lucide/key-round
description: Registration, login, OTP, refresh rotation, sessions and role switching.
---

# Authentication

## Registration

`POST /auth/register`

```json
{
  "first_name": "Abebe",
  "last_name": "Kebede",
  "phone": "+251911000000",
  "email": "abebe@example.com",
  "password": "correct horse battery",
  "role": "client"
}
```

- `role` is one of `client`, `provider`. Support and administrator accounts are
  provisioned by an administrator.
- A 6-digit OTP is issued and must be verified before first login.
- Passwords are bcrypt-hashed; never logged.

## Login

`POST /auth/login` returns an access token and, for native clients, a
`refresh_token`.

```json
{ "access_token": "...", "expires_in": 900, "refresh_token": "...", "user": { } }
```

If the account requires an OTP challenge, the response carries
`otp_challenge_id` and `otp_expires_at` instead of tokens; complete it with
`POST /auth/login/verify-otp`.

Browser clients receive the refresh token as an HttpOnly `sbms_refresh` cookie
instead of in the body.

## Refresh and rotation

`POST /auth/refresh` with `X-Device-ID`.

- Each refresh rotates the token and revokes the previous one.
- A reused rotation token revokes the whole session family.
- The response includes the new access token and, for native clients, a new
  `refresh_token`.

## Logout and sessions

| Route | Purpose |
|---|---|
| `POST /auth/logout` | Revoke current session |
| `DELETE /auth/sessions/:id` | Revoke a specific session |
| `POST /auth/sessions/revoke-all` | Revoke every session except the current one |
| `GET /auth/sessions` | List active sessions for the account |

## Password reset

1. `POST /auth/password/reset/request` with phone or email.
2. Receive `otp_challenge_id` and `otp_expires_at`.
3. `POST /auth/password/reset/confirm` with the challenge, code and new password.

## Role switching

`POST /auth/switch-role` with `{ "role": "provider" }`.

The role must already be granted to the user. Switching issues a new access token
with the role codes and permission list for that role. The mobile and admin
clients rebuild their navigation from the returned permissions.

## Device binding

Refresh tokens are bound to `X-Device-ID`. Logging in from a new install creates
a separate session. Revoking one device does not sign out the others.

## Security rules

- Access tokens are short-lived; clients refresh proactively on `401`.
- Only hashes of OTPs and refresh tokens are stored.
- Login and reset routes are rate limited.
- Never place tokens in query strings or logs.
