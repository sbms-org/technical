---
icon: lucide/credit-card
description: Payment management — transactions, logs, and Chapa gateway configuration.
---

# Payments

Source: `servicebook-admin/src/pages/Payments/Payments.jsx`

## Tabs

| Tab | Component | Description |
|-----|-----------|-------------|
| Transactions | `TransactionList` | All payment records with search/filters |
| Payment Logs | `PaymentLogs` | Payment event log |
| Chapa Configuration | `ChapaConfig` | Chapa API key management |

## Service

Source: `servicebook-admin/src/services/payments.js`

| Function | Description |
|----------|-------------|
| `getTransactions({page, limit, search, status})` | Payment list with booking/customer info |
| `getTransactionById(id)` | Single payment with booking |
| `getPaymentLogs({page, limit})` | Payment log entries |
| `updateChapaSettings(settings)` | Save Chapa keys to settings table |

## Chapa Configuration

Source: `servicebook-admin/src/components/payments/ChapaConfig.jsx`

| Setting | Description |
|---------|-------------|
| Public Key | Client-side identifier |
| Secret Key | Server-side authentication |
| Webhook URL | Callback URL for payment status |

## Related

- [Bookings](./bookings.md) — Booking-payment relationship
- [Mobile: Payments](../../mobile/features/payments.md) — Customer payment flow
- [Seller Web: Payments](../../seller-web/features/payments.md) — Seller payment view
