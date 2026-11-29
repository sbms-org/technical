---
icon: lucide/list
description: Complete feature index for the PharmaNet Seller Web App.
---

# Features

| Feature | Route | Key Components | Service |
|---------|-------|----------------|---------|
| [Dashboard](./dashboard.md) | `/` | StatsCards, RevenueChart, QuickActions | `dashboard.js` |
| [Products](./products.md) | `/products` | ProductForm, ProductList, VariantManager | `products.js` |
| [Orders](./orders.md) | `/orders` | OrderList, OrderDetails, OrderStatusUpdate | `orders.js` |
| [Payments](./payments.md) | `/payments` | TransactionList, ChapaConfig, PaymentLogs | `payments.js` |
| [Promotions & Offers](./promotions-offers.md) | `/promotions` | PromotionsList, CreateOffer, MyOffers | `promotions.js`, `offers.js` |
| [Settings](./settings.md) | `/settings` | StoreProfile, PaymentInfo, NotificationPreferences | `sellerSettings.js` |
| [Featured Products](./featured-products.md) | `/featured-products` | SellerFeaturedProducts, SellerProductSelection, FeatureProductPayment | `featuredProducts.js` |
| [Subscriptions](./subscriptions.md) | `/subscription` | SellerSubscription, NewSubscription | `pharmacySubscription.js` |
| [Reports](./reports.md) | `/reports` | SalesReport, ProductPerformance | `reports.js` |

## Related

- [Architecture](../architecture.md) — Code structure
- [Services](../services.md) — Service layer reference
