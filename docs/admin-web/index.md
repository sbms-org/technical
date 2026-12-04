---
icon: lucide/shield
description: Complete documentation for the ServiceBook Admin Web App — platform management dashboard.
---

# Admin Web App

> **Legacy revision-1 page.** This page describes the earlier pharmacy/e-commerce baseline. For the current product model see [Revision 2 Overview](../overview/revision-2.md); the client rebuild status is summarised there.

The **ServiceBook Admin Web App** is a React SPA for platform administrators to manage users, services, bookings, payments, CMS content, promotions, and system settings.

Source: `servicebook-admin/`

---

## App Identity

| Property | Value |
|----------|-------|
| Name | ServiceBook |
| Version | 1.1.0 |
| Stack | React 18 + Vite + MUI 5 + Redux Toolkit + Supabase |
| Port | 5173 (dev) |

---

## Feature Overview

| Feature | Route | Description |
|---------|-------|-------------|
| [Dashboard](./features/dashboard.md) | `/` | KPI cards, charts, recent activity |
| [Users](./features/users.md) | `/users` | User management, service provider approval |
| [Services](./features/services.md) | `/services` | Service CRUD, approval, variants, brands |
| [Categories](./features/categories.md) | `/categories` | Category tree with drag-and-drop |
| [Bookings](./features/bookings.md) | `/bookings` | Booking management, status updates |
| [Payments](./features/payments.md) | `/payments` | Transactions, Chapa config, logs |
| [CMS](./features/cms.md) | `/cms/banners`, `/cms/pages` | Banners, static pages |
| [Promotions](./features/promotions.md) | `/promotions` | Campaign CRUD, activate/end |
| [Reports](./features/reports.md) | `/reports` | Sales, service, seller performance |
| [Settings](./features/settings.md) | `/settings` | General, payment, email config |
| [Featured Services](./features/featured-services.md) | `/featured-services` | Manage boosted services |
| [Subscriptions](./features/subscriptions.md) | `/subscriptions` | Service Provider subscription oversight |

---

## Architecture

```mermaid
graph TB
    subgraph "Admin Web App"
        R["React Router v6<br/>Lazy-loaded pages"]
        RTK["Redux Toolkit<br/>9 slices"]
        MUI["MUI 5 Component Library"]
        SVC["Service Layer<br/>18 modules"]
    end
    subgraph "Supabase"
        PG[(PostgreSQL)]
        SA[Auth]
        SR[Realtime]
        SS[Storage]
    end
    R --> SVC
    RTK --> SVC
    SVC --> PG
    SVC --> SA
    SVC --> SS
    SR --> RTK
```

---

## Redux Slices

| Slice | State Shape | Key Actions |
|-------|-------------|-------------|
| `auth` | user, isAuthenticated, loading | login, verifyToken, logout |
| `users` | users[], pendingService Providers[], filters | fetchUsers, approveService Provider |
| `services` | services[], brands[], attributes[], filters | fetchServices, approveService |
| `bookings` | bookings[], filters, pagination | fetchBookings, subscribeToBookings |
| `ui` | sidebarOpen, darkMode, modals, notifications | toggleSidebar, toggleDarkMode |
| `dashboard` | stats, overview | fetchDashboardStats |
| `categories` | categories[], selectedCategory | fetchCategories, rebookingCategories |
| `featureService` | featured_services[], filters | fetchFeaturedServices |
| `service providerSubscription` | subscriptions[], analytics | fetchService ProviderSubscriptions |

---

## Service Modules

| Module | File | Key Functions |
|--------|------|---------------|
| Auth | `services/auth.js` | login, logout, verifyToken |
| Users | `services/users.js` | getUsers, approveService Provider, rejectService Provider |
| Services | `services/services.js` | getServices, createService, approveService |
| Bookings | `services/bookings.js` | getBookings, updateBookingStatus |
| Payments | `services/payments.js` | getTransactions, updateChapaSettings |
| Dashboard | `services/dashboard.js` | getStats, getOverview |
| Categories | `services/categories.js` | getCategories, rebookingCategories |
| CMS | `services/cms.js` | getBanners, createBanner, getPages |
| Promotions | `services/promotions.js` | getPromotions, activatePromotion, endPromotion |
| Notifications | `services/notifications.js` | getNotifications, createNotification, subscribeToNotifications |
| Reports | `services/reports.js` | getSalesReport, getServicePerformance |
| Settings | `services/settings.js` | getSettings, updateSettings |
| Chapa | `services/chapa.js` | initializeChapaKeys, verifyPayment |
| Featured Services | `services/featuredServices.js` | getFeaturedServices, activateFeaturedService |
| Subscriptions | `services/service providerSubscription.js` | getService ProviderSubscriptions, activateSubscription |

---

## Sections

| Section | Description |
|---------|-------------|
| [Getting Started](./getting-started.md) | Setup, env vars, run |
| [Architecture](./architecture.md) | Code structure deep-dive |
| [Features](./features/) | All feature documentation |
| [Services](./services.md) | Service layer reference |

---

## Source Code

Source: `servicebook-admin/src/`
