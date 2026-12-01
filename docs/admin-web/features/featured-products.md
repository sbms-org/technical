---
icon: lucide/star
description: Admin management of service provider featured service placements.
---

# Featured Services

Source: `servicebook-admin/src/pages/Dashboard/AdminFeaturedServices.jsx`

## Overview

Admins oversee all service provider-purchased featured service placements. Service Providers pay to boost service visibility in search results and category listings.

## Features

- **Stat cards**: Total, Active, Pending, Expiring counts
- **Filterable table**: Status, sort, duration, search
- **Expiry alerts**: Services expiring within 7 days
- **Detail dialog**: Payment info, dates, service provider details

## Redux Slice

Source: `servicebook-admin/src/store/featureServiceSlice.js`

| Action | Description |
|--------|-------------|
| `fetchFeaturedServices(filters)` | List all featured service payments |
| `fetchFeaturedServiceById(id)` | Single payment detail |
| `createFeaturedService(payload)` | Create new featured placement |
| `removeFeaturedService(id)` | Remove featured status |

## Related

- [Subscriptions](./subscriptions.md) — Service Provider subscription management
- [Seller: Featured Services](../../seller-web/features/featured-services.md) — Seller purchase flow
