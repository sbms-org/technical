---
icon: lucide/wrench
description: Complete service layer reference for the Seller Web App.
---

# Services

Source: `servicebook-web/src/services/`

## Auth Service

Source: `services/auth.js`

| Function | Description |
|----------|-------------|
| `login(credentials)` | Sign in, validate seller role, fetch service provider ID |
| `logout()` | Sign out |
| `forgotPassword(email)` | Send reset email |
| `resetPassword(token, password)` | Update password |
| `verifyToken()` | Get session, validate seller role |

## Service Service

Source: `services/services.js`

| Function | Description |
|----------|-------------|
| `getServices(params)` | List with subscription filter for mobile mode |
| `createService(payload)` | Create with images |
| `updateService(id, payload)` | Update with images |
| `deleteService(id)` | Delete |
| `uploadServiceImages(files)` | Upload to Storage |
| `getBrands()` / CRUD | Brand management |
| `getAttributes()` / CRUD | Variant option management |

## Booking Service

Source: `services/bookings.js`

| Function | Description |
|----------|-------------|
| `getBookings({page, limit, search, status})` | Seller's incoming bookings |
| `getBookingById(id)` | Full detail |
| `updateBookingStatus(id, status, trackingData)` | Change status + log + notify |
| `updateBooking RequestStatus(id, status)` | Verify Rx |

## Dashboard Service

Source: `services/dashboard.js`

| Function | Description |
|----------|-------------|
| `getStats()` | Seller KPI data |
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

## Notification Service

Source: `services/notifications.js`

| Function | Description |
|----------|-------------|
| `getNotifications({limit, unreadOnly})` | User notifications |
| `getUnreadCount()` | Unread count |
| `markAsRead(id)` / `markAllAsRead()` | Read status |
| `createNotification(data)` | Insert notification |
| `subscribeToNotifications(userId, callback)` | Realtime subscription |

## Payment Service

Source: `services/payments.js`

| Function | Description |
|----------|-------------|
| `getTransactions({page, limit, search, status})` | Payment list |
| `getTransactionById(id)` | Single |
| `getPaymentLogs({page, limit})` | Payment logs |
| `updateChapaSettings(settings)` | Save Chapa keys |

## Promotion Service

Source: `services/promotions.js`

| Function | Description |
|----------|-------------|
| `getActivePromotions()` | Currently active |
| `getUpcomingPromotions()` | Future promotions |
| `getPromotionById(id)` | Single promotion |

## Offer Service

Source: `services/offers.js`

| Function | Description |
|----------|-------------|
| `getMyOffers(service providerId)` | Seller's offers |
| `getOffersByPromotion(promotionId, service providerId)` | Offers for a promo |
| `createOffer(payload)` | Create + notify admins |
| `updateOffer(id, payload)` | Edit |
| `deleteOffer(id)` | Delete |
| `toggleOfferActive(id, isActive)` | Toggle active |

## Seller Settings Service

Source: `services/sellerSettings.js`

| Function | Description |
|----------|-------------|
| `getStoreProfile()` | Service Provider + user info |
| `updateStoreProfile(data)` | Update store details |
| `getPaymentInfo()` | Bank account info |
| `updatePaymentInfo(data)` | Update bank details |

## Featured Services Service

Source: `services/featuredServices.js`

| Function | Description |
|----------|-------------|
| `getSellerFeaturedServices(sellerId)` | Seller's boosts |
| `createFeaturedService(payload)` | Create pending |
| `activateFeaturedService(id, start, end)` | Activate |
| `deleteFeaturedService(id)` | Remove |
| `extendFeaturedService(id, days)` | Extend |
| `initializeFeaturedServicePayment(fp, ...)` | Chapa init |

## Subscription Service

Source: `services/service providerSubscription.js`

| Function | Description |
|----------|-------------|
| `getActiveSubscription(service providerId)` | Current active |
| `getMySubscription(service providerId)` | Most recent |
| `createSubscription(payload)` | Create pending |
| `activateSubscription(id, start, end)` | Activate |
| `renewSubscription(service providerId)` | Renew |
| `cancelSubscription(service providerId)` | Cancel auto-renew |
| `updateAutoRenew(service providerId, autoRenew)` | Toggle |

## Report Service

Source: `services/reports.js`

| Function | Description |
|----------|-------------|
| `getSalesReport({startDate, endDate})` | Sales analytics |
| `getServicePerformance({limit, sortBy})` | Service metrics |
| `getServiceAnalytics(id)` | Single service |
| `exportReport(type, params)` | Export |

## Chapa Service

Source: `services/chapa.js`

| Function | Description |
|----------|-------------|
| `setChapaKeys(publicKey, secretKey)` | Set API keys |
| `generateTxRef(prefix)` | Generate reference |
| `openChapaPaymentInNewTab(paymentData)` | Hosted checkout |
| `verifyPayment(txRef)` | Verify payment |
| `isPaymentSuccessful(data)` | Check response |

## CMS Service

Source: `services/cms.js`

| Function | Description |
|----------|-------------|
| `getBanners()` | All banners |
| `getPages()` | Static pages |
| `uploadImage(file, bucket)` | Upload to Storage |
