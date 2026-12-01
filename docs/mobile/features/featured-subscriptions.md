---
icon: lucide/crown
description: Featured service placements (paid boosts) and service provider subscription plans.
---

# Featured Services & Subscriptions

Source: `servicebook/lib/core/providers/featured_service_provider.dart` + `subscription_service.dart`

## Overview

ServiceBook offers two monetization features for service providers:

| Feature | Purpose | Pricing |
|---------|---------|---------|
| **Featured Services** | Boost individual services in search/category results | Per-service, time-based |
| **Service Provider Subscriptions** | Enable visibility in nearby service provider discovery | Monthly / Yearly |

## Featured Services

### Providers

Source: `servicebook/lib/core/providers/featured_service_provider.dart`

| Provider | Type | Description |
|----------|------|-------------|
| `subscriptionServiceProvider` | `Provider<SubscriptionService>` | Singleton service |
| `subscriptionStatusProvider` | `FutureProvider.family<String>` | Active subscription status |
| `isService ProviderSubscribedProvider` | `FutureProvider.family<String>` | Boolean check |
| `sellerFeaturedServicesProvider` | `FutureProvider.family<String>` | Seller's featured services |
| `activeFeaturedCountProvider` | `FutureProvider.family<String>` | Count of active featured |
| `featuredServicePricingProvider` | `Provider<List<Map<String, dynamic>>>` | Pricing plans |

### Pricing Plans

| Duration | Price (ETB) |
|----------|-------------|
| 30 days | 100 |
| 90 days | 300 |
| 180 days | 600 |
| 365 days | 1,200 |

### Payment Flow

```mermaid
sequenceDiagram
    participant S as Seller
    participant FP as Boost Flow
    participant CP as Chapa
    participant DB as Supabase

    S->>FP: Select service(s) + duration
    FP->>DB: Create pending payment record
    FP->>S: Show Chapa checkout
    S->>CP: Complete payment
    CP-->>FP: Callback (success)
    FP->>DB: Activate featured status
    DB-->>FP: Set start/end dates
    FP->>S: Confirmation
```

## Service Provider Subscriptions

### Service

Source: `servicebook/lib/core/services/subscription_service.dart`

| Method | Description |
|--------|-------------|
| `getActiveSubscription(service providerId)` | Current active subscription |
| `getCurrentSubscription(service providerId)` | Most recent subscription |
| `createSubscription(service providerId, type, amount, txRef, autoRenew)` | Create new subscription |
| `activateSubscription(id, startDate, endDate)` | Activate after payment |
| `isService ProviderSubscribed(service providerId)` | Boolean visibility check |
| `getSubscriptionHistory(service providerId)` | All past subscriptions |
| `cancelSubscription(id)` | Cancel auto-renew |
| `updateAutoRenew(id, autoRenew)` | Toggle auto-renew |

### Plans

| Plan | Price (ETB) | Features |
|------|-------------|----------|
| Monthly | 500 | Full visibility in nearby/service provider search |
| Yearly | 5,000 | Full visibility + featured placement |

### Subscription Enforcement

- **Nearby Service Providers**: Only subscribed service providers appear
- **Service Provider Catalog**: Only subscribed service providers visible in search
- **Service Visibility**: Services from unsubscribed service providers hidden from customers

## Related

- [Service Provider Dashboard](./service provider.md) — Boost services from dashboard
- [Seller Web: Subscriptions](../../seller-web/features/subscriptions.md) — Web subscription management
- [Admin: Subscriptions](../../admin-web/features/subscriptions.md) — Subscription oversight
- [DB: Subscriptions](../../supabase/tables/subscriptions.md) — Subscriptions table
