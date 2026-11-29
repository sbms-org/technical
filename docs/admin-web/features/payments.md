---
icon: lucide/credit-card
description: Payment management — transactions, logs, and Chapa gateway configuration.
---

# Payments

Source: `pharmanet-admin/src/pages/Payments/Payments.jsx`

## Tabs

| Tab | Component | Description |
|-----|-----------|-------------|
| Transactions | `TransactionList` | All payment records with search/filters |
| Payment Logs | `PaymentLogs` | Payment event log |
| Chapa Configuration | `ChapaConfig` | Chapa API key management |

## Service

Source: `pharmanet-admin/src/services/payments.js`

| Function | Description |
|----------|-------------|
| `getTransactions({page, limit, search, status})` | Payment list with order/customer info |
| `getTransactionById(id)` | Single payment with order |
| `getPaymentLogs({page, limit})` | Payment log entries |
| `updateChapaSettings(settings)` | Save Chapa keys to settings table |

## Chapa Configuration

Source: `pharmanet-admin/src/components/payments/ChapaConfig.jsx`

| Setting | Description |
|---------|-------------|
| Public Key | Client-side identifier |
| Secret Key | Server-side authentication |
| Webhook URL | Callback URL for payment status |

## Related

- [Orders](./orders.md) — Order-payment relationship
- [Mobile: Payments](../../mobile/features/payments.md) — Customer payment flow
- [Seller Web: Payments](../../seller-web/features/payments.md) — Seller payment view
