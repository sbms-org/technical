---
icon: lucide/play
description: Run the web client locally and connect it to the SBMS API.
---

# Web — Getting Started

## Prerequisites

- Node.js 20+
- npm 10+
- A running SBMS API (`api/`) on `http://localhost:4242`

## Install and run

```bash
cd web
cp .env.example .env
npm install
npm run dev
```

Vite serves the app on `http://localhost:5173` by default.

## Environment

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | API base, e.g. `http://localhost:4242/api/v1` |

Never commit real secrets. The web client only needs the public API URL.

## API CORS

The API allows the origins in `CORS_ORIGINS`. For local web development add
`http://localhost:5173` to `api/.env`.

## First sign-in

1. Register a `client` account in the app.
2. Verify the 6-digit code shown/sent by the API.
3. Log in. The app stores the access token in memory and refreshes through the
   HttpOnly cookie.
4. For provider screens, have an administrator grant the `provider` role, then
   use **Switch role**.

## Scripts

| Script | Purpose |
|---|---|
| `npm run dev` | Vite dev server |
| `npm run build` | Production build |
| `npm run preview` | Preview the build |
| `npm run lint` | ESLint |

## Troubleshooting

| Symptom | Check |
|---|---|
| Requests fail with CORS | `CORS_ORIGINS` in the API |
| 401 loop | API reachable, clock in sync, refresh cookie not blocked |
| Empty discovery | API seeded (`npm run db:seed` in `api/`) |
| Booking rejected | Service exists, provider accepts bookings, date is future |
