---
icon: lucide/settings
description: Store profile management, payment/bank info, and notification preferences.
---

# Settings

Source: `servicebook-web/src/pages/Settings/Settings.jsx`

## Tabs

| Tab | Component | Description |
|-----|-----------|-------------|
| Store Profile | `StoreProfile` | Service Provider name, logo, description, contact |
| Payment Info | `PaymentInfo` | Bank account details for payouts |
| Notifications | `NotificationPreferences` | Push notification toggles |

## Services

Source: `servicebook-web/src/services/sellerSettings.js`

| Function | Description |
|----------|-------------|
| `getStoreProfile()` | Service Provider profile with user info |
| `updateStoreProfile(data)` | Update store name, description, logo, contact, address |
| `getPaymentInfo()` | Bank account info |
| `updatePaymentInfo(data)` | Update bank details |

### Store Profile Fields

| Field | Type | Description |
|-------|------|-------------|
| `storeName` | String | Service Provider name |
| `storeLogo` | File/URL | Logo image |
| `storeBanner` | File/URL | Banner image |
| `storeDescription` | Text | About the service provider |
| `operatingHours` | JSON | Daily hours |
| `businessAddress` | Text | Physical address |
| `businessPhone` | String | Contact number |
| `businessEmail` | String | Contact email |

### Payment Info Fields

| Field | Type | Description |
|-------|------|-------------|
| `bankName` | String | Bank name |
| `bankAccountName` | String | Account holder name |
| `bankAccountNumber` | String | Account number |
| `bankBranchCode` | String | Branch code |

## Related

- [Dashboard](./dashboard.md) — Store KPIs
- [Admin: Settings](../../admin-web/features/settings.md) — System settings
