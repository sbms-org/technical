---
icon: lucide/test-tube
description: What is verified today, what is deferred, and how to check the system before release.
---

# Testing

## Current gates

| Project | Gate |
|---|---|
| `api/` | `npm run build`, `npm run lint` |
| `web/` | `npm run lint`, `npm run build` |
| `admin/` | `npm run lint`, `npm run build` |
| `mobile/` | `flutter analyze`, `flutter build apk --debug` |
| `technical/` | `zensical build` |
| `guide-docs/` | `mint broken-links` |

Automated tests are **deferred** until the full system is finalized and built, by
product decision. Build and lint are the meaningful gates in this phase.

## Manual smoke path

1. Register a client and verify the OTP.
2. Grant the provider role; switch role.
3. Create a provider profile and one service.
4. Discover the provider from another client account.
5. Create a booking with an idempotency key.
6. Confirm it as the provider; reschedule once.
7. Generate the arrival code and check in as the client.
8. Generate the completion code and check out.
9. Submit a review with four ratings.
10. Open an issue, reply, close and reopen.
11. As administrator, approve a verification and resolve a report.
12. As support, confirm verification decisions and settings are not available.

## API checks

```bash
curl -s localhost:4242/api/v1/health
curl -s localhost:4242/api/v1/ready
curl -s localhost:4242/api/v1/providers | jq
```

## Database checks

```bash
cd api
npm run db:show
npm run db:revert     # once, against a scratch database
npm run db:migrate
```

## When tests are added

- API: node test runner or Jest for services and RBAC matrix.
- Web/admin: Vitest + Testing Library for guards and forms.
- Mobile: widget tests for auth gate and role shell.
- Migrations: a container that runs the full up/down chain in CI.

## Release checklist

- [ ] All builds and lints pass.
- [ ] `GET /ready` is green.
- [ ] Migration chain round-trips on a scratch database.
- [ ] 18 permissions / 42 grants verified.
- [ ] Smoke path completed on web, admin and mobile.
- [ ] No Supabase or Chapa references in any client.
