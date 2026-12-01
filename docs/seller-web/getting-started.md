---
icon: lucide/rocket
description: Prerequisites and setup instructions for the ServiceBook Seller Web App.
---

# Getting Started

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Node.js | 18+ | Runtime |
| npm | 9+ | Package manager |
| Supabase Project | Active | Backend |

## Setup

### 1. Clone and install

```bash
git clone https://github.com/anomalyco/servicebook.git
cd servicebook/servicebook-web
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
```

Required variables in `.env`:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

### 3. Push Prisma schema

```bash
npx prisma db push
```

### 4. Run the app

```bash
npm run dev
# Opens at http://localhost:5173
```

### 5. Login

Use seller credentials (email/password). The app validates the `seller` role and loads the associated service provider profile on login.

## Scripts

| Script | Command |
|--------|---------|
| `npm run dev` | Development server |
| `npm run build` | Serviceion build |
| `npm run preview` | Preview serviceion build |
| `npm run lint` | ESLint check |
| `npm test` | Vitest |
| `npm run db:push` | Push Prisma schema |

## Related

- [Architecture](./architecture.md) — App structure
- [Admin Web: Getting Started](../admin-web/getting-started.md) — Admin app setup
