---
icon: lucide/building-2
description: Deep dive into the seller web app's code structure, Redux store, and routing.
---

# Architecture

## Project Structure

```
src/
├── main.jsx                     # Entry point
├── App.jsx                      # Provider wrappers
├── routes.jsx                   # React Router v6
├── assets/styles/               # Global CSS + MUI theme
├── components/
│   ├── common/                  # DataTable, ErrorBoundary, etc.
│   ├── layouts/                 # Header, Sidebar, MainLayout
│   ├── dashboard/               # Charts, StatsCards
│   ├── services/                # ServiceForm, ServiceList
│   ├── bookings/                  # BookingList, BookingDetails
│   ├── payments/                # TransactionList, ChapaConfig
│   ├── settings/                # StoreProfile, PaymentInfo
│   └── reports/                 # SalesReport, ServicePerformance
├── pages/                       # Lazy-loaded page components
│   ├── Dashboard/               # Dashboard, SellerFeaturedServices, etc.
│   ├── Promotions/              # PromotionsList, CreateOffer, MyOffers
│   └── ...                      # Other feature pages
├── services/                    # 19 service modules
├── store/                       # 8 Redux Toolkit slices
├── hooks/                       # useAuth, useDebounce, useExport, etc.
├── utils/                       # Constants, formatters, helpers
└── test/                        # Integration, accessibility, visual tests
```

## Routing

```jsx
// src/routes.jsx
const router = createBrowserRouter([
  {
    path: '/',
    element: <ProtectedRoute><MainLayout /></ProtectedRoute>,
    children: [
      { index: true, element: <Dashboard /> },
      { path: 'services', element: <Services /> },
      { path: 'bookings', element: <Bookings /> },
      { path: 'payments', element: <Payments /> },
      { path: 'reports', element: <Reports /> },
      { path: 'settings', element: <Settings /> },
      { path: 'featured-services', element: <SellerFeaturedServices /> },
      { path: 'subscription', element: <SellerSubscription /> },
      { path: 'subscription/new', element: <NewSubscription /> },
      { path: 'services/feature', element: <SellerServiceSelection /> },
      { path: 'promotions', element: <PromotionsList /> },
      { path: 'promotions/create-offer/:promotionId', element: <CreateOffer /> },
      { path: 'promotions/my-offers', element: <MyOffers /> },
    ],
  },
  {
    path: '/auth',
    element: <AuthLayout />,
    children: [
      { path: 'login', element: <Login /> },
      { path: 'forgot-password', element: <ForgotPassword /> },
      { path: 'reset-password', element: <ResetPassword /> },
    ],
  },
]);
```

## Sidebar Navigation

| Item | Icon | Path |
|------|------|------|
| Dashboard | `DashboardIcon` | `/` |
| Services | `InventoryIcon` | `/services` |
| Bookings | `ReceiptLongIcon` | `/bookings` |
| Payments | `PaymentIcon` | `/payments` |
| Reports | `AssessmentIcon` | `/reports` |
| Settings | `SettingsIcon` | `/settings` |
| My Featured Services | `StarIcon` | `/featured-services` |
| My Subscription | `LocalService ProviderIcon` | `/subscription` |
| Promotions & Offers | `CampaignIcon` (Offer) | `/promotions` |

## Payment Callback Routes

| Route | Component | Purpose |
|-------|-----------|---------|
| `/subscription/payment-callback` | `SubscriptionCallback` | Verify Chapa payment, activate subscription |
| `/services/feature/payment-callback` | `FeaturedServiceCallback` | Verify Chapa payment, activate featured service |

## Related

- [Features Overview](./features/index.md) — All features
- [Services](./services.md) — Service layer
