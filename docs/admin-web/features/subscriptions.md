---
icon: lucide/building
description: Admin oversight of service provider subscription plans.
---

# Service Provider Subscriptions

Source: `servicebook-admin/src/pages/Dashboard/AdminService ProviderSubscriptions.jsx`

## Overview

Admins manage the subscription system that controls service provider visibility in the mobile app's nearby service provider discovery.

## Features

- **Stat cards**: Active, Pending, Expiring counts + revenue
- **Filterable table**: Status, type (monthly/yearly), sort, search
- **Expiry alerts**: Subscriptions expiring within 7 days
- **Detail dialog**: Service Provider info, payment history, dates

## Redux Slice

Source: `servicebook-admin/src/store/service providerSubscriptionSlice.js`

| Action | Description |
|--------|-------------|
| `fetchService ProviderSubscriptions(filters)` | List all subscriptions with service provider data |
| `createSubscription(payload)` | Create new subscription |
| `fetchSubscriptionAnalytics()` | Aggregate metrics |

## Plans

| Plan | Price (ETB) | Features |
|------|-------------|----------|
| Monthly | 500 | Full visibility |
| Yearly | 5,000 | Full visibility + priority |

## Related

- [Featured Services](./featured-services.md) — Service-level boosting
- [Seller: Subscriptions](../../seller-web/features/subscriptions.md) — Seller purchase flow
- [DB: Subscriptions](../../supabase/tables/subscriptions.md) — Subscriptions table
