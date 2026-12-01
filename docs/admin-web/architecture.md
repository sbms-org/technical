---
icon: lucide/building-2
description: Deep dive into the admin web app's code structure, Redux store, and routing.
---

# Architecture

Source: `servicebook-admin/src/`

## Project Structure

```
src/
├── main.jsx                     # Entry point
├── App.jsx                      # Provider wrappers (Redux, Router, Theme)
├── routes.jsx                   # React Router v6 config
├── assets/styles/               # Global CSS + MUI theme (light/dark)
├── components/
│   ├── common/                  # DataTable, ErrorBoundary, LoadingSpinner, etc.
│   ├── layouts/                 # Header, Sidebar, MainLayout, AuthLayout
│   ├── dashboard/               # Charts, StatsCards, QuickActions
│   ├── services/                # ServiceForm, ServiceList, VariantManager
│   ├── bookings/                  # BookingList, BookingDetails, BookingTimeline
│   ├── users/                   # UserList, ApproveService Providers, DocumentViewer
│   ├── payments/                # TransactionList, ChapaConfig, PaymentLogs
│   ├── cms/                     # Banners, BannerForm, PageEditor
│   ├── reports/                 # SalesReport, ServicePerformance
│   ├── settings/                # GeneralSettings, EmailSettings
│   └── categories/              # CategoryTree, CategoryForm
├── pages/                       # Lazy-loaded page components
├── services/                    # 18 Supabase service modules
├── store/                       # 9 Redux Toolkit slices
├── hooks/                       # usePagination, useInactivityLogout, useTokenManager
├── utils/                       # Constants, formatters, validators, helpers
└── test/                        # Integration, accessibility, visual tests
```

## Routing

```jsx
// src/routes.jsx — createBrowserRouter
const router = createBrowserRouter([
  {
    path: '/',
    element: <ProtectedRoute><MainLayout /></ProtectedRoute>,
    children: [
      { index: true, element: <Dashboard /> },
      { path: 'users', element: <Users /> },
      { path: 'services', element: <Services /> },
      { path: 'bookings', element: <Bookings /> },
      { path: 'payments', element: <Payments /> },
      { path: 'cms', element: <CMS /> },
      { path: 'promotions', element: <Promotions /> },
      { path: 'reports', element: <Reports /> },
      { path: 'settings', element: <Settings /> },
      { path: 'featured-services', element: <AdminFeaturedServices /> },
      { path: 'subscriptions', element: <AdminService ProviderSubscriptions /> },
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

All pages are **lazy-loaded** with `React.lazy()` + `<Suspense>`.

## State Management: Redux Toolkit

9 slices compose the store:

```js
const store = configureStore({
  reducer: {
    auth: authReducer,
    users: userReducer,
    services: serviceReducer,
    bookings: bookingReducer,
    ui: uiReducer,
    dashboard: dashboardReducer,
    categories: categoryReducer,
    featureService: featureServiceReducer,
    service providerSubscription: service providerSubscriptionReducer,
  },
});
```

## Sidebar Navigation

| Item | Icon | Path |
|------|------|------|
| Dashboard | `DashboardIcon` | `/` |
| Users | `PeopleIcon` | `/users` |
| Categories | `CategoryIcon` | `/categories` |
| Services | `InventoryIcon` | `/services` |
| Bookings | `ReceiptLongIcon` | `/bookings` |
| Payments | `PaymentIcon` | `/payments` |
| CMS | `ArticleIcon` | `/cms` |
| Reports | `AssessmentIcon` | `/reports` |
| Settings | `SettingsIcon` | `/settings` |
| Featured Services | `StarIcon` | `/featured-services` |
| Subscriptions | `LocalService ProviderIcon` | `/subscriptions` |
| Promotions | `CampaignIcon` | `/promotions` |

## Data Flow

```mermaid
graph LR
    UI[UI Component] --> |useDispatch| THUNK[Async Thunk]
    THUNK --> |call| SVC[Service Module]
    SVC --> |Supabase query| DB[(PostgreSQL)]
    DB --> |response| SVC
    SVC --> |return data| THUNK
    THUNK --> |dispatch fulfilled| SLICE[Redux Slice]
    SLICE --> |update state| STORE[Redux Store]
    STORE --> |useSelector| UI
    DB --> |Realtime subscription| SLICE
```

## Related

- [Features Overview](./features/index.md) — All features by module
- [Services](./services.md) — Service layer reference
