---
icon: lucide/blocks
description: Internal structure of the Flutter app — core services, auth state and API wrappers.
---

# Mobile Architecture

## Layers

```
lib/
├── main.dart                 # bootstrap, Firebase, auth gate, shared helpers
├── core/
│   ├── api/api_client.dart   # envelope, headers, refresh rotation
│   ├── api/sbms_api.dart     # endpoint wrappers grouped by domain
│   ├── auth/                 # AppUser, AuthApi, AuthController, AuthScope
│   ├── config/               # AppConfig (API base URL)
│   ├── constants/            # colors, roles, permissions, status labels
│   ├── services/             # notifications, location, drafts, settings, storage
│   ├── theme/                # AppTheme
│   └── utils/                # formatters, logger
├── features/                 # one folder per role area
└── widgets/common.dart
```

## ApiClient

- Base URL from `AppConfig`.
- Unwraps `{ data, meta }` and throws `ApiException` on `{ error }`.
- Adds `Authorization`, `X-Device-ID`, `X-Client-Platform`.
- Serializes query parameters and JSON bodies.
- On `401`: refresh once, persist the rotated token, retry the original request.
- Accepts an idempotency key for booking creation and report export.

## AuthController

`ChangeNotifier` holding `AppUser?`, status, error and session actions:

| Action | Effect |
|---|---|
| `login` | Store tokens, fetch user |
| `verifyLoginOtp` | Complete a 2FA challenge |
| `register` | Create account, start OTP |
| `refresh` | Rotate tokens |
| `switchRole` | Change active role |
| `updateProfile` | Patch profile and refresh user |
| `logout` / `logoutAll` | Revoke session(s) |

`AuthScope` is an `InheritedNotifier` so any widget can call
`AuthScope.of(context)` without a provider package.

## AppUser

Carries `id`, name, phone/email, `roleCodes`, `permissions`, `activeRole` and
`verificationLevel`, with helpers `can(permission)` and role predicates
(`isClient`, `isProvider`, `isSupport`, `isAdministrator`).

## Role shell

`RoleShell` composes bottom navigation per role:

- Client: Discover, Bookings, Support, Profile
- Provider: Dashboard, Bookings, Work posts, Profile
- Support/Administrator: Console, Issues, Profile

Tabs are filtered by permission, so a role without a capability never sees the
entry.

## Services

| Service | Responsibility |
|---|---|
| `SecureStorageService` | Tokens and device id |
| `NotificationService` | FCM token, local notifications, tap handling |
| `LocationService` | Permission-aware current position |
| `DraftStore` | JSON drafts for booking and issue forms |
| `AppSettings` | Locale and notification preferences |

## Error handling

`describeError` converts `ApiException` and network failures into short user
messages. `showActionError` presents them consistently. Widgets never show raw
stack traces.

## Design system

`AppColors` and `AppTheme` keep the existing visual language: green primary,
soft surfaces, rounded cards, consistent spacing and typography. Shared widgets
in `common.dart` prevent per-screen drift.
