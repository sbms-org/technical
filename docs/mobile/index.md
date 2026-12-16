---
icon: lucide/smartphone
description: Flutter client for every SBMS role — architecture, screens and API usage.
---

# Mobile App

`mobile/` is the Flutter client for all four roles. Role-specific bottom
navigation is built from the permissions returned at login.

## Architecture

| Layer | Contents |
|---|---|
| Core | `ApiClient`, `SbmsApi`, `AuthController`/`AuthScope`, config, constants, services, theme |
| Features | auth, shell, client, bookings, provider, support, console, profile |
| Widgets | shared cards, buttons, pills, empty/error/loading views |

State is plain `ChangeNotifier` exposed through `InheritedNotifier`; no Riverpod.

## Screen map

| Area | Screens |
|---|---|
| Auth | Splash, Login, Register, Forgot password, Verify OTP |
| Shell | `RoleShell` with per-role tabs |
| Client | Discover, Provider profile, Book service |
| Bookings | List, Detail (with booking chat), QR scanner |
| Provider | Dashboard, Profile form, Add service, Work posts |
| Support | Ticket queue, Create ticket, Ticket detail |
| Console | Overview, Verifications, Reports |
| Profile | Profile, Edit profile, Settings, Notifications |

## Session handling

- Access token and refresh token in `flutter_secure_storage`.
- `ApiClient` attaches `Authorization`, `X-Device-ID` and
  `X-Client-Platform: android|ios`.
- On `401` it refreshes once, rotates the stored refresh token, and retries.
- Logout revokes the current session and clears storage.

## Device capabilities

- **Camera** — `mobile_scanner` for check-in QR codes.
- **GPS** — `geolocator` for nearby search, booking location and check-in.
- **Push** — `firebase_messaging` with local notifications; preference toggles
  map to the API.
- **Offline drafts** — booking and issue forms persist to `shared_preferences`.

## Localization

The app ships English and Amharic ARB files and uses
`GlobalMaterialLocalizations`. `AppSettings` stores the chosen locale.

## Build

```bash
flutter pub get
flutter analyze
flutter run --dart-define=SBMS_API_BASE_URL=http://10.0.2.2:4242/api/v1
```

Android package `com.alyahsoftware.servicebook`. Release workflow builds an APK
on GitHub release.

## Related

- [Getting started](./getting-started.md)
- [Architecture](./architecture.md)
- [Screens and flows](./features.md)
