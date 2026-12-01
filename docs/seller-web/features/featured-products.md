---
icon: lucide/star
description: Boost services with paid featured placements via Chapa payment.
---

# Featured Services

Source: `servicebook-web/src/pages/Dashboard/`

## Pages

| Page | Route | Description |
|------|-------|-------------|
| `SellerFeaturedServices` | `/featured-services` | Current boosted services |
| `SellerServiceSelection` | `/services/feature` | Select services to boost |
| `FeatureServicePayment` | `/services/feature/payment` | Chapa checkout |
| `FeaturedServiceCallback` | `/services/feature/payment-callback` | Payment verification |

## Flow

```mermaid
sequenceDiagram
    participant S as Seller
    participant FP as Feature Flow
    participant CP as Chapa
    participant DB as Supabase

    S->>FP: Browse services, select
    FP->>S: Show duration & pricing
    S->>FP: Choose 30/90/180/365 days
    FP->>DB: Create pending payment record
    FP->>CP: Initialize Chapa payment
    CP-->>S: Hosted checkout
    S->>CP: Complete payment
    CP-->>FP: Callback URL
    FP->>DB: Verify + activate featured status
    DB-->>FP: Set start/end dates
    FP->>S: Confirmation screen
```

## Pricing

| Duration | Price (ETB) |
|----------|-------------|
| 30 days | 100 |
| 90 days | 300 |
| 180 days | 600 |
| 365 days | 1,200 |

## Services

Source: `servicebook-web/src/services/featuredServices.js`

| Function | Description |
|----------|-------------|
| `getSellerFeaturedServices(sellerId)` | Current boosts |
| `createFeaturedService(payload)` | Create pending record |
| `activateFeaturedService(id, start, end)` | Activate after payment |
| `deleteFeaturedService(id)` | Remove boost |
| `extendFeaturedService(id, days)` | Extend duration |

## Redux Slice

Source: `servicebook-web/src/store/featureServiceSlice.js`

| Action | Description |
|--------|-------------|
| `fetchSellerFeaturedServices(sellerId)` | List seller's boosts |
| `createFeaturedService(payload)` | Create with Chapa init |
| `removeFeaturedService(id)` | Remove boost |
| `extendFeaturedService(id, days)` | Extend |

## Related

- [Payments](./payments.md) — Chapa payment integration
- [Subscriptions](./subscriptions.md) — Service Provider subscription
- [Admin: Featured Services](../../admin-web/features/featured-services.md) — Admin oversight
