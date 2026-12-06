---
icon: lucide/bug
description: Diagnose common API, web, admin and mobile failures.
---

# Debugging

## API

| Symptom | Check |
|---|---|
| Server exits on boot | `.env` values, especially `JWT_SECRET` and `DB_*` |
| `503` from `/ready` | MySQL reachable; pending migrations |
| `401` on every route | Token expired; refresh failing; `X-Device-ID` missing |
| `403` on a valid action | Role missing the permission; re-login after a grant |
| `429` on login | Rate limit; wait for `Retry-After` |
| Unique constraint on booking | Duplicate `Idempotency-Key` or overlapping slot |

Logs include the request ID returned in the response. Use it to find the matching
log line.

```bash
cd api
npm run db:show
npm run dev
```

## Web and admin

| Symptom | Check |
|---|---|
| CORS error | `CORS_ORIGINS` includes the dev origin |
| 401 loop | API URL, clock skew, refresh cookie blocked by the browser |
| Page redirects to `/403` | Permission list from the current login |
| Stale role | Sign out and in, or switch role |
| Blank table | API returns `data` vs `items`; check the service mapping |
| Build fails on types | `npm run build` shows the exact file |

```bash
cd web && npm run lint && npm run build
cd admin && npm run lint && npm run build
```

## Mobile

| Symptom | Check |
|---|---|
| Network error on emulator | `10.0.2.2` instead of `localhost` |
| 401 during refresh | Secure storage has both tokens; device id stable |
| QR scanner black | Camera permission; restart after granting |
| Check-in fails | Code expired (30 min), wrong type, wrong booking state |
| No push | Firebase config in app and API; notification permission |
| Draft missing | Same service/issue key; storage cleared on success |

```bash
cd mobile
flutter clean
flutter pub get
flutter analyze
flutter run --dart-define=SBMS_API_BASE_URL=http://10.0.2.2:4242/api/v1
```

## Database

```sql
SHOW FULL PROCESSLIST;
SELECT * FROM migrations ORDER BY id DESC LIMIT 5;
SELECT r.code, COUNT(*) FROM role_permissions rp
JOIN roles r ON r.id = rp.role_id GROUP BY r.code;
```

## Getting help

Collect the request ID, the exact route, the client platform and the time of the
failure. Never paste access tokens, refresh tokens, passwords or OTP codes.
