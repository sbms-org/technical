---
icon: lucide/git-branch
description: Branching, commit conventions, code standards and review expectations.
---

# Contributing

## Repositories

Each project is its own git repository. Commit inside the project you changed;
do not create a repo at the workspace root.

## Branches

`main` is deployable. Work on a short-lived branch:

```
feat/booking-offers
fix/check-in-expiry
docs/revision-2-guides
```

## Commits

[Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>
```

| Type | Use |
|---|---|
| `feat` | New behaviour |
| `fix` | Bug fix |
| `refactor` | No behaviour change |
| `docs` | Documentation |
| `test` | Tests |
| `chore` | Tooling, deps |
| `build` | Build system |

Scopes: `api`, `web`, `admin`, `mobile`, `technical`, `guide-docs`.

## Code standards

### API
- TypeScript strict; no `any` unless justified.
- Router → controller → service layering.
- Validate input; never trust client authorization.
- Parameterised SQL only.
- No secrets in code or logs.

### Web / admin
- TypeScript, functional components, hooks.
- Keep the existing theme tokens; no ad-hoc colours.
- Permission-aware UI, but API remains authoritative.
- Accessibility: labels, focus states, keyboard paths.

### Mobile
- `flutter analyze` clean.
- Shared widgets from `common.dart` over one-off styling.
- No new state-management package; use `ChangeNotifier`.
- Handle loading, empty and error states on every screen.

## Review checklist

- [ ] Requirement or bug is described and linked.
- [ ] No Supabase, Chapa or retired pharmacy code introduced.
- [ ] RBAC uses seeded permissions only.
- [ ] Migrations have a working `down()`.
- [ ] Build and lint pass.
- [ ] Docs updated when behaviour changes.

## What not to do

- Do not edit an applied migration.
- Do not add payment, invoice, fee, payout, broker or company features.
- Do not hardcode API URLs, credentials or role strings outside constants.
- Do not delete frozen legacy property routes; keep them behind the flag.
