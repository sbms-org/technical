---
icon: lucide/rocket
description: Build and release the API, web, admin and mobile projects.
---

# Deployment

## API

```bash
cd api
npm ci
npm run build
NODE_ENV=production npm run start:prod
```

- Set every value from `.env.example` through the environment or a secret manager.
- Keep `LEGACY_PM_ENABLED`, `SBMS_PAYMENTS_ENABLED`, `SBMS_BROKER_ENABLED` and
  `SBMS_COMPANIES_ENABLED` false.
- Run `npm run db:migrate` as a release step, never on boot. Migration `0024`
  creates `provider_review_summaries`, so run it before enabling review summaries.
- For AI review summaries set `CF_ACCOUNT_ID`, `CF_API_TOKEN` and optionally
  `CF_AI_MODEL`. Without them the profile still works and summary generation
  returns `AI_NOT_CONFIGURED`.
- Gate traffic on `GET /ready`.
- Terminate TLS at the proxy and forward `X-Forwarded-*`.
- Socket.IO needs sticky sessions if you run more than one instance.

## Web

```bash
cd web
npm ci
npm run build
```

Publish `dist/` to the CDN or static host. Configure SPA fallback to
`index.html` and set `VITE_API_URL` at build time.

## Admin

```bash
cd admin
npm ci
npm run build
```

Same hosting model as web, ideally on a restricted hostname or behind SSO/VPN
because it exposes moderation tooling.

## Mobile

```bash
cd mobile
flutter pub get
flutter build appbundle --release   # Play Store
flutter build ipa --release         # App Store
```

The GitHub release workflow builds a debug-signed APK for prereleases and reads
the version from `pubspec.yaml`. Tags must start with `v<version>`.

## Documentation

```bash
cd technical && zensical build
cd guide-docs && zensical build
```

## Release order

1. Database backup.
2. API migrations.
3. API deploy and readiness check.
4. Web and admin deploy.
5. Mobile rollout.
6. Post-deploy smoke path from [Testing](./testing.md).

## Rollback

- API: redeploy the previous build; revert the last migration only if it is
  backward compatible with the previous code.
- Web/admin: redeploy the previous `dist/`.
- Mobile: halt the staged rollout; ship a forward fix.

## Secrets

Never bake secrets into client bundles. Web and admin receive only the public API
URL. Mobile receives only `SBMS_API_BASE_URL`. Server secrets stay in the API
environment.
