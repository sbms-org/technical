---
icon: lucide/list
description: Complete feature index for the ServiceBook Seller Web App.
---

# Features

| Feature | Route | Key Components | Service |
|---------|-------|----------------|---------|
| [Dashboard](./dashboard.md) | `/` | StatsCards, RevenueChart, QuickActions | `dashboard.js` |
| [Services](./services.md) | `/services` | ServiceForm, ServiceList, VariantManager | `services.js` |
| [Bookings](./bookings.md) | `/bookings` | BookingList, BookingDetails, BookingStatusUpdate | `bookings.js` |
| [Payments](./payments.md) | `/payments` | TransactionList, ChapaConfig, PaymentLogs | `payments.js` |
| [Promotions & Offers](./promotions-offers.md) | `/promotions` | PromotionsList, CreateOffer, MyOffers | `promotions.js`, `offers.js` |
| [Settings](./settings.md) | `/settings` | StoreProfile, PaymentInfo, NotificationPreferences | `sellerSettings.js` |
| [Featured Services](./featured-services.md) | `/featured-services` | SellerFeaturedServices, SellerServiceSelection, FeatureServicePayment | `featuredServices.js` |
| [Subscriptions](./subscriptions.md) | `/subscription` | SellerSubscription, NewSubscription | `service providerSubscription.js` |
| [Reports](./reports.md) | `/reports` | SalesReport, ServicePerformance | `reports.js` |

## Related

- [Architecture](../architecture.md) — Code structure
- [Services](../services.md) — Service layer reference
