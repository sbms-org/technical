---
icon: lucide/wrench
description: Complete service layer reference for the Admin Web App.
---

# Services

Source: `servicebook-admin/src/services/`

All services use `@supabase/supabase-js` for database operations. The shared `supabase.js` exports the client and an error-handling wrapper.

## Auth Service

Source: `services/auth.js`

| Function | Description |
|----------|-------------|
| `login(credentials)` | Sign in, validate admin role, return `{user, profile}` |
| `logout()` | Sign out |
| `forgotPassword(email)` | Send reset email |
| `resetPassword(token, password)` | Update password |
| `verifyToken()` | Get session, validate admin role |

## User Service

Source: `services/users.js`

| Function | Description |
|----------|-------------|
| `getUsers({page, limit, search, role, is_active})` | Paginated user list |
| `getUserById(id)` | Single user |
| `updateUser(id, data)` | Edit user |
| `updateUserStatus(id, status)` | Activate/deactivate |
| `deleteUser(id)` | Delete |
| `getPendingService Providers()` | Pending service provider registrations |
| `approveService Provider(id, data)` | Approve + send notification |
| `rejectService Provider(id, reason)` | Reject + send notification |

## Service Service

Source: `services/services.js`

| Function | Description |
|----------|-------------|
| `getServices(params)` | List with filters |
| `uploadServiceImages(files)` | Upload to Storage |
| `createService(payload)` | Create with images |
| `updateService(id, payload)` | Update with images |
| `getPendingServices()` | Awaiting approval |
| `approveService(id)` | Approve + notify seller |
| `rejectService(id, reason)` | Reject + notify seller |
| `toggleFeatured(id, featured)` | Toggle flag |
| `deleteService(id)` | Delete |
| `getBrands()` / CRUD | Brand management |
| `getAttributes()` / CRUD | Variant option management |

## Booking Service

Source: `services/bookings.js`

| Function | Description |
|----------|-------------|
| `getBookings({page, limit, search, status})` | List with customer info |
| `getBookingById(id)` | Full detail |
| `updateBookingStatus(id, status, trackingData)` | Change status + log + notify |
| `updateBooking RequestStatus(id, status)` | Verify booking request |

## Payment Service

Source: `services/payments.js`

| Function | Description |
|----------|-------------|
| `getTransactions({page, limit, search, status})` | Payment list |
| `getTransactionById(id)` | Single transaction |
| `getPaymentLogs({page, limit})` | Payment logs |
| `updateChapaSettings(settings)` | Save Chapa keys |

## Dashboard Service

Source: `services/dashboard.js`

| Function | Description |
|----------|-------------|
| `getStats()` | System-wide KPI data |
| `getOverview()` | Recent bookings, latest services |

## Category Service

Source: `services/categories.js`

| Function | Description |
|----------|-------------|
| `getCategories()` | All categories sorted |
| `createCategory(payload)` | Create with image |
| `updateCategory(id, payload)` | Update with image |
| `deleteCategory(id)` | Delete |
| `rebookingCategories(booking)` | Bulk sort booking |

## CMS Service

Source: `services/cms.js`

| Function | Description |
|----------|-------------|
| `getBanners()` | All banners |
| `createBanner(payload)` | Create with image |
| `updateBanner(id, payload)` | Update with image |
| `deleteBanner(id)` | Delete |
| `rebookingBanners(booking)` | Bulk sort booking |
| `getPages()` | Static pages |
| `getPageById(id)` / `updatePage(id, data)` | Page management |

## Promotion Service

Source: `services/promotions.js`

| Function | Description |
|----------|-------------|
| `getPromotions({status, search, page, limit})` | Paginated list |
| `getPromotionById(id)` | Single promotion |
| `createPromotion(payload)` | Create |
| `updatePromotion(id, payload)` | Edit |
| `deletePromotion(id)` | Delete |
| `activatePromotion(id)` | Activate + broadcast notification |
| `endPromotion(id)` | End campaign |
| `getPromotionOffers(promotionId)` | View seller offers |
| `getActivePromotions()` | Currently active |

## Notification Service

Source: `services/notifications.js`

| Function | Description |
|----------|-------------|
| `getNotifications({limit, unreadOnly})` | User notifications |
| `getUnreadCount()` | Unread count |
| `markAsRead(id)` | Mark single read |
| `markAllAsRead()` | Mark all read |
| `createNotification(data)` | Insert notification |
| `createNotificationForAllCustomers(data)` | Broadcast to all customers |
| `subscribeToNotifications(userId, callback)` | Realtime subscription |

## Report Service

Source: `services/reports.js`

| Function | Description |
|----------|-------------|
| `getSalesReport({startDate, endDate})` | Sales analytics |
| `getServicePerformance({limit, sortBy})` | Service metrics |
| `getServiceAnalytics(id)` | Single service analytics |
| `getSellerPerformance()` | Seller rankings |
| `exportReport(type, params)` | Export to CSV/PDF |

## Settings Service

Source: `services/settings.js`

| Function | Description |
|----------|-------------|
| `getSettings()` | All settings KV |
| `updateSettings(payload)` | Upsert settings |

## Chapa Service

Source: `services/chapa.js`

| Function | Description |
|----------|-------------|
| `setChapaKeys(publicKey, secretKey)` | Set API keys |
| `generateTxRef(prefix)` | Generate reference |
| `verifyPayment(txRef)` | Verify payment |
| `initializeChapaKeys()` | Load from localStorage |

## Featured Services Service

Source: `services/featuredServices.js`

| Function | Description |
|----------|-------------|
| `getFeaturedServices(filters)` | List all |
| `getFeaturedServiceById(id)` | Single |
| `createFeaturedService(payload)` | Create |
| `deleteFeaturedService(id)` | Remove |
| `activateFeaturedService(id, startDate, endDate)` | Activate |

## Subscription Service

Source: `services/service providerSubscription.js`

| Function | Description |
|----------|-------------|
| `getService ProviderSubscriptions(filters)` | List all |
| `createSubscription(payload)` | Create |
| `getSubscriptionAnalytics()` | Aggregate metrics |
| `getActiveSubscription(service providerId)` | Active for service provider |
| `activateSubscription(id, startDate, endDate)` | Activate |
