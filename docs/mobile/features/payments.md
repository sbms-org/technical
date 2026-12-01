---
icon: lucide/credit-card
description: Chapa payment gateway integration for booking checkout and featured service purchases.
---

# Payments

Source: `servicebook/lib/core/services/payment_service.dart`

## Integration

ServiceBook uses **Chapa** as its primary payment gateway for Ethiopian Birr (ETB) transactions.

## Payment Use Cases

| Use Case | Flow | Location |
|----------|------|----------|
| Booking Payment | Hosted checkout → callback → confirm | `CheckoutPage` → `PaymentSuccessPage` |
| Featured Service | Hosted checkout → callback → activate | `SellerServiceSelection` (web) |
| Subscription | Hosted checkout → callback → activate | `NewSubscription` (web) |

## ChapaService

Source: `servicebook/lib/core/services/payment_service.dart`

| Method | Description |
|--------|-------------|
| `initializePayment(amount, currency, email, firstName, lastName, txRef, callbackUrl, returnUrl)` | Create Chapa checkout session |
| `verifyPayment(txRef)` | Verify payment status |

## Payment Flow

```mermaid
sequenceDiagram
    participant App as Flutter App
    participant CP as Chapa API
    participant S as Supabase

    App->>S: Create booking (status: pending)
    S-->>App: Booking ID
    App->>App: Generate tx_ref
    App->>CP: Initialize payment
    CP-->>App: Checkout URL
    App->>App: Open URL in WebView/browser
    User->>CP: Complete payment
    CP-->>App: Redirect to callback URL
    App->>S: Update payment + booking status
    App->>App: Navigate to success page
```

## Transaction Reference

TxRef format: `{prefix}_{timestamp}_{random}`

```dart
// From chapa.js (web) / ChapaService (mobile)
const txRef = `PHARMA_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
```

## Payment Statuses

| Status | Description |
|--------|-------------|
| `pending` | Awaiting payment |
| `success` | Payment confirmed |
| `failed` | Payment declined |
| `cancelled` | User cancelled |

## API

Source: `servicebook/lib/core/api/booking_api.dart`

| Method | Description |
|--------|-------------|
| `updatePaymentStatus(bookingId, status)` | Update after Chapa callback |

## Related

- [Cart & Checkout](./cart.md) — Checkout flow
- [Bookings](./bookings.md) — Post-payment booking management
- [Admin: Payments](../../admin-web/features/payments.md) — Admin transaction management
