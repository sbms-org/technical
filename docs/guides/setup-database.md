---
icon: lucide/database
description: Setting up and configuring Supabase for local and serviceion environments.
---

# Database Setup

## Supabase Cloud (Serviceion)

1. Create a Supabase project at [supabase.com](https://supabase.com)
2. Run the migration SQL:

```bash
# Option A: Supabase SQL Editor
# Open Dashboard → SQL Editor → paste supabase_complete_migration.sql

# Option B: psql
psql "$SUPABASE_DB_URL" -f supabase_complete_migration.sql
```

3. Enable Realtime for required tables:
   - Go to Database → Replication
   - Ensure `bookings`, `notifications`, `messages` are in the publication

4. Run Prisma migrations for web apps:

```bash
cd servicebook-admin
npx prisma generate
npx prisma db push

cd servicebook-web
npx prisma generate
npx prisma db push
```

## Supabase Local (Development)

```bash
# Start local Supabase
supabase start

# Get local credentials
supabase status

# Run migration
psql "postgresql://postgres:postgres@localhost:54322/postgres" \
  -f supabase_complete_migration.sql
```

## Prisma Schema Location

Both web apps maintain their Prisma schema at:

- `servicebook-admin/prisma/schema.prisma`
- `servicebook-web/prisma/schema.prisma`

Changes should be made in both schemas and the migration SQL to stay in sync.

## Related

- [Schema](../supabase/schema.md) — Complete table reference
- [Migrations](../supabase/migrations.md) — Migration file index
- [Local Setup](./setup-local.md) — Environment variables
