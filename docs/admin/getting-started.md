---
icon: lucide/terminal
description: Run the admin console locally against the SBMS API.
---

# Admin — Getting Started

## Prerequisites

- Node.js 20+
- Running SBMS API on `http://localhost:4242`
- A platform account (`support_agent` or `administrator`)

## Install and run

```bash
cd admin
cp .env.example .env
npm install
npm run dev
```

The dev server prints its URL (typically `http://localhost:5174` or `:3000`).
Add that origin to `CORS_ORIGINS` in `api/.env`.

## Environment

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | API base, e.g. `http://localhost:4242/api/v1` |

## Create the first administrator

Use the API bootstrap script; it reads environment variables and never embeds a
password:

```bash
cd api
BOOTSTRAP_ADMIN_PHONE=+251911000000 \
BOOTSTRAP_ADMIN_NAME="Admin" \
BOOTSTRAP_ADMIN_PASSWORD="at-least-12-chars" \
npm run db:bootstrap-admin
```

Then sign in with that phone and password.

## Grant a support agent

1. Register or create the user.
2. In **Users**, open the user and grant `support_agent`.
3. The user signs in again (or switches role) to receive the new permission set.

## Scripts

| Script | Purpose |
|---|---|
| `npm run dev` | Vite dev server |
| `npm run build` | Production build |
| `npm run preview` | Preview build |
| `npm run lint` | ESLint |

## Troubleshooting

| Symptom | Check |
|---|---|
| Redirected to `/403` | Account role/permissions; re-login after a grant |
| Empty tables | API seeded and reachable |
| Report actions missing | Signed in as `support_agent`; decisions are admin-only |
| CORS error | `CORS_ORIGINS` includes the admin dev origin |
