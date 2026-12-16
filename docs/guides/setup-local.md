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

## AI review summaries (Cloudflare)

Provider review summaries use **Cloudflare Workers AI** over REST. Without the
credentials the profile still shows reviews and the summary endpoints return a
clear `AI_NOT_CONFIGURED` error.

1. In the Cloudflare dashboard open **Workers & Pages → AI**.
2. Create an API token with **Workers AI** permission.
3. Copy the account id and token into `api/.env`:

```bash
CF_ACCOUNT_ID=your_cloudflare_account_id
CF_API_TOKEN=your_cloudflare_api_token
CF_AI_MODEL=@cf/meta/llama-3.2-3b-instruct
# optional guardrails
# CF_AI_TIMEOUT_MS=25000
# CF_AI_MAX_REVIEWS=40
# CF_AI_MAX_REVIEW_CHARS=3000
```

The free tier allows 10,000 neurons/day, resetting at 00:00 UTC. The model is an
environment value because Cloudflare retires and re-scopes free models over time.
If a request returns `429`, the cached summary is kept; wait for the daily reset
or switch `CF_AI_MODEL`.

Run `npm run db:migrate` after pulling so `provider_review_summaries` exists, then
open any provider profile with published reviews and press **Summarize reviews**.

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
| api | `CF_ACCOUNT_ID`, `CF_API_TOKEN` | Cloudflare Workers AI credentials |
| api | `CF_AI_MODEL` | `@cf/meta/llama-3.2-3b-instruct` |
| web/admin | `VITE_API_URL` | `http://localhost:4242/api/v1` |
| mobile | `SBMS_API_BASE_URL` | `http://10.0.2.2:4242/api/v1` |

Never commit `.env` files or real credentials.
