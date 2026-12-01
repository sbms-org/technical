---
icon: lucide/map-pin
description: Address data model for user shipping addresses.
---

# Address Model

Source: `servicebook/lib/core/models/address_model.dart`

## Address — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `userId` | `String` | FK to profiles |
| `fullName` | `String` | Recipient name |
| `phoneNumber` | `String` | Contact phone |
| `addressLine1` | `String` | Street address |
| `addressLine2` | `String?` | Apt/suite/landmark |
| `city` | `String` | City |
| `state` | `String?` | Region/state |
| `postalCode` | `String?` | Postal code |
| `country` | `String` | Default: `Ethiopia` |
| `isDefault` | `bool` | Default shipping address |
| `type` | `String` | `shipping`, `billing` |
| `createdAt` | `DateTime?` | Creation timestamp |
| `updatedAt` | `DateTime?` | Last update |

## Related

- [Cart & Checkout](../features/cart.md) — Checkout address selection
- [Profile & Security](../features/profile.md) — Address management
- [DB: Addresses](../../supabase/tables/addresses.md) — Addresses table
