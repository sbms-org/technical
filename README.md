# ServiceBook Technical Documentation

Internal developer documentation for the **ServiceBook Management System
(SBMS)** — a verified local-services marketplace. Covers the Express/MySQL API,
the React client/provider portal, the React support/admin console, the Flutter
mobile app, and the operational guides.

Built with [Zensical](https://zensical.com), a MkDocs-style static site
generator.

## Source of truth

The revised **88-page `ServiceBook Management(SBMS) Requirement Analysis and
Design Report-1.pdf`** supersedes the earlier 93-page design. The API's own
`api/docs/` folder holds the requirement extract, role matrix, schema and
contract of record.

## Tech stack

| Technology | Description |
|---|---|
| **Zensical** | Static site generator (`.toml` configuration) |
| **Markdown** | Content written in standard `.md` |
| **Theme** | Zensical default (MkDocs-inspired, dark/light palette) |
| **Extensions** | Admonitions, footnotes, tabs, task lists, Mermaid, code annotations, emoji |
| **Font** | Inter (body), JetBrains Mono (code) |

## Structure

```
docs/
├── index.md                      # Landing page
├── overview/
│   ├── index.md                  # Platform overview
│   ├── architecture.md           # Components and request lifecycle
│   ├── tech-stack.md             # Pinned technology per project
│   ├── database-schema.md        # Domain tables and migration rules
│   └── revision-2.md             # What the revised report changed
├── api/
│   ├── index.md                  # Envelope, headers, endpoint map
│   ├── auth.md                   # Registration, OTP, refresh, sessions
│   ├── bookings.md               # Booking lifecycle and check-in
│   ├── providers.md              # Discovery, profiles, services, verification
│   ├── support.md                # Issues, reports, reviews, support scope
│   └── admin.md                  # Dashboard, decisions, configuration, audit
├── web/
│   ├── index.md                  # Client/provider portal
│   ├── getting-started.md
│   └── features.md
├── admin/
│   ├── index.md                  # Support/administrator console
│   ├── getting-started.md
│   └── features.md
├── mobile/
│   ├── index.md                  # Flutter app for all four roles
│   ├── getting-started.md
│   ├── architecture.md
│   └── features.md
└── guides/
    ├── index.md
    ├── setup-local.md
    ├── database.md
    ├── testing.md
    ├── debugging.md
    ├── deployment.md
    └── contributing.md
```

## Product facts reflected here

- Four roles: `client`, `provider`, `support_agent`, `administrator`.
- 18 permissions, 42 role grants, seeded from the report.
- Providers publish services with `fixed`, `hourly`, `per_item` or `quote`
  pricing.
- Check-in and check-out use provider-generated 6-digit codes valid for 30
  minutes, once.
- Work posts backed by a completed booking require recorded client consent.
- **No in-app payments** — settlement, invoicing, receipts, fees, commissions
  and payouts are out of scope.
- **No Supabase, Prisma or Chapa.** Every client calls `/api/v1`.

## Run locally

```bash
zensical serve      # live reload
zensical build      # static output in site/
```

## Writing rules

- Describe what the code does today, not a roadmap.
- Keep `api/docs/` authoritative for the contract; this site summarises it.
- Do not document retired pharmacy/e-commerce surfaces as current.
- Never include real credentials, tokens or phone numbers.
- Update this site when behaviour changes.

## License

Proprietary — ServiceBook, Alyah Software © 2026
