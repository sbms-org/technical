---
icon: lucide/layout-dashboard
description: Support agent and administrator console — permissions, pages and API usage.
---

# Admin Console

`admin/` is the React 18 + TypeScript + Vite console for **support agents** and
**administrators**. It keeps the existing MUI theme and responsive shell.

## Access model

- Sign-in requires a platform role (`support_agent` or `administrator`).
- The sidebar, header actions and routes are filtered by the permission list
  returned at login/switch-role.
- The API re-checks every request; hiding a button is never the only control.

| Capability | Support | Administrator |
|---|---|---|
| Dashboard | yes | yes |
| Verification queue (read) | yes | yes |
| Verification decision | no | yes |
| Reports (read) | yes | yes |
| Report outcome/export | no | yes |
| Issues | yes | yes |
| Users and roles | limited (client/provider) | any |
| Categories, meeting places | no | yes |
| Settings, flags, localization | no | yes |
| Activity log | limited | full |

## Pages

| Route | Purpose |
|---|---|
| `/signin` | Login |
| `/` | Dashboard metrics |
| `/verifications` | Verification queue and detail |
| `/users` | User list, roles, activation |
| `/categories` | Categories |
| `/meeting-places` | Meeting place catalogue |
| `/reports` | Trust/safety reports |
| `/issues`, `/issues/:id` | Issue queue and thread |
| `/messages` | Support inbox (same `/issues` data) |
| `/trust` | Trust signals |
| `/platform-settings` | Platform settings |
| `/feature-flags` | Feature flags |
| `/notification-templates` | Templates |
| `/localization` | Localization strings |
| `/activity-log` | Audit trail |
| `/settings` | Console settings |
| `/403`, `*` | Forbidden / not found |

## Services

All calls go through `src/services/` to `/api/v1`:

- `GET /admin/dashboard`
- `GET /admin/verifications`, `POST /admin/verifications/:id/approve|reject`
- `GET /admin/users`, `POST /admin/users`, `PATCH /admin/users/:id`,
  `POST /admin/users/:id/suspend|unsuspend`, `PUT /admin/users/:id/roles`
- `GET /issues`, `PATCH /issues/:id`, `GET|POST /issues/:id/messages`,
  `PATCH|DELETE /issues/:id/messages/:messageId`, `POST /issues/:id/resolve`
- `GET /admin/reports`, `PATCH /admin/reports/:id`
- `GET /admin/settings`, `/admin/feature-flags`, `/admin/localization-strings`
- `GET /admin/activity-logs`

## UX rules

- Show explicit read-only banners where support can view but not act.
- Confirm destructive actions (deactivate user, reject verification, disable
  category).
- Surface API error codes verbatim alongside a human message.
- Keep tables keyboard accessible and responsive.

## Quality gates

```bash
npm install
npm run lint
npm run build
```

Tests are deferred until the full system is finalized.

## Related

- [Getting started](./getting-started.md)
- [Features](./features.md)
- [Platform administration API](../api/admin.md)
