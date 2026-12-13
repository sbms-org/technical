---
icon: lucide/laptop
description: Bring up MySQL, the API and each client for local development.
---

# Local Setup

## Prerequisites

| Tool | Version |
|---|---|
| Node.js | 20+ |
| npm | 10+ |
| MySQL | 8.0.17+ (or TiDB compatible) |
| Flutter | `>=3.41.0 <4.0.0` |
| Git | latest |

## 1. Database

Create a database and user:

```sql
CREATE DATABASE sbms CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE USER 'sbms_app'@'localhost' IDENTIFIED BY 'change_me';
GRANT ALL PRIVILEGES ON sbms.* TO 'sbms_app'@'localhost';
```

## 2. API

```bash
cd api
cp .env.example .env
# set DB_*, JWT_SECRET, SMTP/SMS, Firebase paths
npm install
npm run db:migrate
npm run db:seed
npm run dev
```

The API listens on `PORT` (default `4242`) under `API_BASE` (`/api/v1`).

Verify:

```bash
curl http://localhost:4242/api/v1/health
curl http://localhost:4242/api/v1/ready
```

## 3. Web

```bash
cd web
cp .env.example .env   # VITE_API_URL=http://localhost:4242/api/v1
npm install
npm run dev
```

Add the web origin to `CORS_ORIGINS` in `api/.env`.

## 4. Admin

```bash
cd admin
cp .env.example .env
npm install
npm run dev
```

Bootstrap the first administrator:

```bash
cd api
BOOTSTRAP_ADMIN_PHONE=+251911000000 \
BOOTSTRAP_ADMIN_NAME="Admin" \
BOOTSTRAP_ADMIN_PASSWORD="at-least-12-chars" \
npm run db:bootstrap-admin
```

## Push notifications (Firebase)

In-app notifications work without Firebase. Push delivery needs credentials:

- **API**: set one of `FIREBASE_SERVICE_ACCOUNT_PATH`,
  `FIREBASE_SERVICE_ACCOUNT_JSON`, `FIREBASE_SERVICE_ACCOUNT_JSON_BASE64`, or the
  `FIREBASE_PROJECT_ID` / `FIREBASE_CLIENT_EMAIL` / `FIREBASE_PRIVATE_KEY` trio.
  On Render, base64 of the service-account JSON is the easiest option.
- **Web and admin**: copy the `VITE_FIREBASE_*` values from `.env.example` into
  the local `.env`, then add `VITE_FIREBASE_VAPID_KEY` from
  *Firebase Console → Project settings → Cloud Messaging → Web Push
  certificates*. Without the VAPID key both sites still show the in-app inbox,
  but do not register for background push.
- **Mobile**: `android/app/google-services.json` is already present. iOS push
  needs `ios/Runner/GoogleService-Info.plist` before it can register a token.

`web/public/firebase-messaging-sw.js` and
`admin/public/firebase-messaging-sw.js` contain the same public Firebase web
config. Update them if the Firebase project changes.

## 5. Mobile

```bash
cd mobile
flutter pub get
flutter run --dart-define=SBMS_API_BASE_URL=http://10.0.2.2:4242/api/v1
```

Use `localhost` for iOS simulators and your LAN IP for physical devices.

## Environment matrix

| Project | Variable | Example |
|---|---|---|
| api | `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | local MySQL |
| api | `JWT_SECRET` | 32+ random bytes |
| api | `CORS_ORIGINS` | `http://localhost:5173,http://localhost:5174` |
| web/admin | `VITE_API_URL` | `http://localhost:4242/api/v1` |
| mobile | `SBMS_API_BASE_URL` | `http://10.0.2.2:4242/api/v1` |

Never commit `.env` files or real credentials.
