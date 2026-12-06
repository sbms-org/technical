---
icon: lucide/book-open
description: Local setup, database, testing, debugging and deployment for the SBMS projects.
---

# Guides

<div class="grid cards" markdown>

-   :fontawesome-solid-laptop-code: [**Local Setup**](./setup-local.md)
    Run the API, web, admin and mobile projects together

-   :fontawesome-solid-database: [**Database**](./database.md)
    MySQL, migrations, seeds and readiness

-   :fontawesome-solid-vial: [**Testing**](./testing.md)
    Current gates and the deferred test plan

-   :fontawesome-solid-bug: [**Debugging**](./debugging.md)
    Common failures and how to trace them

-   :fontawesome-solid-rocket: [**Deployment**](./deployment.md)
    Build and release each project

-   :fontawesome-solid-code-branch: [**Contributing**](./contributing.md)
    Branching, commits and review rules

</div>

## Repository layout

| Path | Repo | Purpose |
|---|---|---|
| `api/` | own git | Express API |
| `web/` | own git | Client/provider portal |
| `admin/` | own git | Support/admin console |
| `mobile/` | own git | Flutter app |
| `technical/` | own git | This site |
| `guide-docs/` | own git | End-user help center |

There is no root workspace, lockfile or shared package. Change one repo at a
time and commit there.
