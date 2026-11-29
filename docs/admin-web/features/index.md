---
icon: lucide/list
description: Complete feature index for the PharmaNet Admin Web App.
---

# Features

| Feature | Route | Pages | Key Components | Service |
|---------|-------|-------|----------------|---------|
| [Dashboard](./dashboard.md) | `/` | 1 | StatsCards, RevenueChart, QuickActions | `dashboard.js` |
| [Users](./users.md) | `/users` | 1 | UserList, ApprovePharmacies, DocumentViewer | `users.js` |
| [Products](./products.md) | `/products` | 2 | ProductList, ProductForm, VariantManager, Brands | `products.js` |
| [Categories](./categories.md) | `/categories` | 1 | CategoryTree, CategoryForm | `categories.js` |
| [Orders](./orders.md) | `/orders` | 1 | OrderList, OrderDetails, OrderTimeline | `orders.js` |
| [Payments](./payments.md) | `/payments` | 1 | TransactionList, ChapaConfig, PaymentLogs | `payments.js` |
| [CMS](./cms.md) | `/cms/banners`, `/cms/pages` | 2 | Banners, BannerForm, PageEditor | `cms.js` |
| [Promotions](./promotions.md) | `/promotions` | 1 | Promotion cards, create/edit dialog | `promotions.js` |
| [Reports](./reports.md) | `/reports` | 1 | SalesReport, ProductPerformance | `reports.js` |
| [Settings](./settings.md) | `/settings` | 1 | GeneralSettings, PaymentSettings | `settings.js` |
| [Featured Products](./featured-products.md) | `/featured-products` | 1 | FeatureProductCard, detail dialog | `featuredProducts.js` |
| [Subscriptions](./subscriptions.md) | `/subscriptions` | 1 | Subscription list, analytics | `pharmacySubscription.js` |

## Common Components

| Component | File | Purpose |
|-----------|------|---------|
| `DataTable` | `components/common/DataTable.jsx` | Sortable, paginated data table |
| `ConfirmationModal` | `components/common/ConfirmationModal.jsx` | Generic confirm/cancel dialog |
| `ErrorBoundary` | `components/common/ErrorBoundary.jsx` | React error boundary |
| `ExportButtons` | `components/common/ExportButtons.jsx` | CSV/PDF/Excel export |
| `LoadingSpinner` | `components/common/LoadingSpinner.jsx` | Loading indicator |
| `StatusBadge` | `components/common/StatusBadge.jsx` | Colored status chip |
| `ProtectedRoute` | `components/common/ProtectedRoute.jsx` | Auth guard |
| `PageTitle` | `components/common/PageTitle.jsx` | Page header |
| `OptimizedImage` | `components/common/OptimizedImage.jsx` | Lazy-loaded image |
| `SkeletonLoader` | `components/common/SkeletonLoader.jsx` | Skeleton placeholder |

## Related

- [Architecture](../architecture.md) — Code structure
- [Services](../services.md) — Service layer
