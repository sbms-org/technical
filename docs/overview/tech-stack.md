---
icon: lucide/cpu
description: Pinned technology choices across the API, web, admin console and mobile app.
---

# Tech Stack

## API (`api/`)

| Concern | Choice |
|---|---|
| Runtime | Node.js 20+, TypeScript 5 strict |
| HTTP | Express 5 |
| ORM | TypeORM 0.3 (`synchronize: false`) |
| Database | MySQL 8.0.17+ |
| Validation | express-validator |
| Auth | `jwt-simple`, bcrypt |
| Realtime | Socket.IO |
| Push | firebase-admin (FCM) |
| Email | nodemailer |
| SMS | SMTP-to-SMS gateway adapter |
| Reports | exceljs, pdfkit |
| Logging | winston + morgan |
| Rate limiting | express-rate-limit |
| Uploads | multer + Cloudinary adapter |
| AI summaries | Cloudflare Workers AI REST (`CF_AI_MODEL`, free daily neurons) |
| Scheduling | node-cron |

## Web (`web/`)

| Concern | Choice |
|---|---|
| Framework | React 18 + TypeScript |
| Build | Vite |
| UI | MUI 5, existing theme tokens retained |
| State | Redux Toolkit + RTK Query-style services |
| Routing | React Router |
| Forms | Formik/Yup where already used |
| API | `VITE_API_URL`, bearer access token, refresh handling |

## Admin (`admin/`)

Same stack as web. Retains the MUI theme and responsive shell. Adds
permission-aware navigation, tables, filters, export and audit views.

## Mobile (`mobile/`)

| Concern | Choice |
|---|---|
| Framework | Flutter `>=3.41.0 <4.0.0`, Dart `^3.9.2` |
| State | `ChangeNotifier` + `InheritedNotifier` |
| HTTP | `http` behind `ApiClient` |
| Sessions | `flutter_secure_storage` |
| Prefs / drafts | `shared_preferences` |
| Push | `firebase_messaging`, `flutter_local_notifications` |
| Location | `geolocator` |
| QR | `mobile_scanner`, `qr_flutter` |
| UI | Material 3, `google_fonts`, `intl` |
| Icons | `cupertino_icons` |

No Supabase, Riverpod, Prisma, Chapa or image-picking dependencies remain.

## Documentation

| Site | Generator |
|---|---|
| `technical/` | Zensical (MkDocs-style) |
| `guide-docs/` | Zensical (MkDocs-style) |

## Deployment assumptions

- MySQL managed instance with automated backups.
- API behind a TLS-terminating reverse proxy; sticky sessions only if Socket.IO
  scaling requires them.
- Static web/admin builds served from a CDN or object storage.
- Mobile builds via Flutter release pipelines.
- Secrets only through environment variables or a secret manager.
