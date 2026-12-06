---
icon: lucide/play
description: Set up Flutter and run the SBMS mobile client.
---

# Mobile — Getting Started

## Prerequisites

| Tool | Version |
|---|---|
| Flutter | `>=3.41.0 <4.0.0` |
| Dart | `^3.9.2` |
| Android SDK | API 23+ |
| Xcode (iOS) | 15+ |

## Run

```bash
cd mobile
flutter pub get
flutter run --dart-define=SBMS_API_BASE_URL=http://10.0.2.2:4242/api/v1
```

| Target | Base URL |
|---|---|
| Android emulator | `http://10.0.2.2:4242/api/v1` |
| iOS simulator | `http://localhost:4242/api/v1` |
| Physical device | Your machine's LAN IP |

`SBMS_API_BASE_URL` is read by `AppConfig`; the URL is never hardcoded.

## Firebase

- Android: `android/app/google-services.json`
- iOS: `ios/Runner/GoogleService-Info.plist`
- `lib/firebase_options.dart` is checked in for this project.

Push requires the FCM service account configured on the API.

## Permissions

| Platform | Declared |
|---|---|
| Android | Camera, fine/coarse location, internet, notifications |
| iOS | Camera, photo library, location when in use/always |

Camera is used for QR check-in; location for discovery, booking and check-in.

## Checks

```bash
flutter analyze
flutter build apk --debug
```

There are no widget tests in this pass; analysis and build are the gates.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `pub get` version error | Flutter must satisfy `>=3.41.0 <4.0.0` |
| Network error on emulator | Use `10.0.2.2`, not `localhost` |
| 401 loop | Clear app data, sign in again; check API clock |
| QR scanner black | Grant camera permission, restart the app |
| No push | Firebase config on both app and API |
