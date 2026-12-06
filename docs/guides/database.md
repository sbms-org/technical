---
icon: lucide/database
description: Migration, seed and readiness workflow for the SBMS MySQL database.
---

# Database

## Rules

1. MySQL 8.0.17+ (TiDB compatible), `utf8mb4`.
2. `synchronize: false` in every environment.
3. Schema changes only through versioned TypeORM migrations.
4. Every migration has a working `down()`.
5. RBAC seed data lives inside migrations so permissions cannot drift from code.

## Commands

```bash
cd api
npm run db:migrate        # apply pending migrations
npm run db:revert         # revert one migration
npm run db:revert:all     # revert everything
npm run db:show           # list applied/pending
npm run db:seed           # seed categories and demo data
npm run db:reset          # revert all, migrate, seed (local only)
npm run db:privileges     # apply DB grants
```

## Migration set

`0001`–`0019` build SBMS. `0020-revision2-rbac-verification` applies the revised
report:

- `users.verification_level`, `verifications.level_granted`;
- final 18 permissions and 42 grants;
- retired broker/company roles and grants;
- renamed permissions;
- issue/report state and priority mapping;
- payment surfaces gated off.

## Readiness

`GET /ready` returns non-200 when the database is unreachable or migrations are
pending. Use it as the deployment and container health gate. `GET /health` is a
liveness check only.

## Backups

- Take a logical backup before running migrations in production.
- Restore into staging and run `db:migrate` to prove the chain.
- Keep the last verified backup for each released migration number.

## Local reset

```bash
cd api
npm run db:reset
```

This drops and rebuilds local data. Never run it against a shared database.

## Verifying the 42-grant matrix

```sql
SELECT r.code, COUNT(*) AS grants
FROM role_permissions rp
JOIN roles r ON r.id = rp.role_id
GROUP BY r.code;
```

Expected roles: `client`, `provider`, `support_agent`, `administrator`; total 42
grants across 18 permissions.

## Known gap

A full `0001`–`0020` up/down round trip still needs a MySQL/TiDB instance. Run it
before a production release.
