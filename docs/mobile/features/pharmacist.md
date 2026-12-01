---
icon: lucide/bar-chart-3
description: Service Provider (seller) dashboard — service management, booking processing, analytics, and earnings.
---

# Service Provider Dashboard

Source: `servicebook/lib/features/service provider/`

## Pages

| Page | File | Description |
|------|------|-------------|
| `DashboardPage` | `features/service provider/presentation/pages/dashboard_page.dart` | KPI cards, charts, recent activity |
| `ServiceListPage` | `features/service provider/presentation/pages/service_list_page.dart` | Service inventory |
| `AddEditServicePage` | `features/service provider/presentation/pages/add_edit_service_page.dart` | Create/edit service |
| `BookingListPage` | `features/service provider/presentation/pages/booking_list_page.dart` | Incoming bookings |
| `BookingDetailPage` | `features/service provider/presentation/pages/booking_detail_page.dart` | Booking processing |
| `RegistrationPage` | `features/service provider/presentation/pages/registration_page.dart` | Apply as service provider |
| `Service ProviderProfilePage` | `features/service provider/presentation/pages/service provider_profile_page.dart` | Store profile |
| `EditService ProviderProfilePage` | `features/service provider/presentation/pages/edit_service provider_profile_page.dart` | Edit store info |
| `AnalyticsPage` | `features/service provider/presentation/pages/analytics_page.dart` | Sales analytics |
| `TransactionsPage` | `features/service provider/presentation/pages/transactions_page.dart` | Earnings & payouts |
| `BoostServicePage` | `features/service provider/presentation/pages/boost_service_page.dart` | Feature a service |
| `ChatsPage` | `features/service provider/presentation/pages/chats_page.dart` | Customer messages |
| `ChatDetailPage` | `features/service provider/presentation/pages/chat_detail_page.dart` | Individual chat |
| `ChatbotPage` | `features/service provider/presentation/pages/chatbot_page.dart` | AI assistant |
| `PendingPage` | `features/service provider/presentation/pages/pending_page.dart` | Awaiting approval |
| `ChatSettingsPage` | `features/service provider/presentation/pages/chat_settings_page.dart` | Chat preferences |

## Providers

Source: `servicebook/lib/core/providers/service provider_provider.dart`

| Provider | Type | Description |
|----------|------|-------------|
| `service providerServiceProvider` | `Provider<Service ProviderService>` | Singleton service |
| `service providerProvider` | `NotifierProvider<Service ProviderState>` | Service Provider profile state |
| `service providerBookingsStreamProvider` | `StreamProvider<List<Booking>>` | Real-time booking updates |

## Service

Source: `servicebook/lib/core/services/service provider_service.dart`

| Method | Description |
|--------|-------------|
| `getService ProviderProfile()` | Current service provider profile |
| `updateService ProviderProfile(data)` | Update store info |
| `uploadLogo(file)` | Upload store logo |
| `getDashboardStats()` | Dashboard KPI data |
| `getService ProviderServices(page, limit, search, category, status)` | Service list with filters |
| `createService(data, images)` | Create service |
| `updateService(id, data, images)` | Update service |
| `deleteService(id)` | Delete service |
| `getService ProviderBookings(page, limit, status)` | Booking list |
| `updateBooking(bookingId, updates)` | Update booking (status, etc.) |
| `updateBookingStatus(bookingId, status, notes)` | Change status with history |
| `getEarnings()` | Calculate total earnings |

## Dashboard KPIs

The service provider dashboard shows:
- **Total Services** — Inventory count
- **Total Bookings** — Incoming booking count
- **Total Revenue** — Cumulative earnings
- **Pending Booking Requests** — Awaiting verification

Each KPI has a trend indicator (up/down percentage).

## Related

- [Services](./services.md) — Service management
- [Bookings](./bookings.md) — Booking processing
- [Chat](./chat.md) — Customer messaging
- [Featured & Subscriptions](./featured-subscriptions.md) — Boost services, subscriptions
