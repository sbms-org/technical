---
icon: lucide/tag
description: Promotion and OfferService data models for the campaign and discount system.
---

# Promotion Models

Source: `servicebook/lib/core/models/promotion_model.dart`

## Promotion — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `title` | `String` | Campaign name |
| `description` | `String?` | Campaign details |
| `bannerId` | `String?` | FK to banners |
| `status` | `String` | `draft`, `active`, `ended`, `cancelled` |
| `startDate` | `DateTime` | Campaign start |
| `endDate` | `DateTime` | Campaign end |
| `createdBy` | `String?` | Admin who created it |
| `createdAt` | `DateTime?` | Creation timestamp |
| `updatedAt` | `DateTime?` | Last update |

## OfferService — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `serviceId` | `String` | FK to services |
| `promotionId` | `String` | FK to promotions |
| `service providerId` | `String` | FK to sellers |
| `discountType` | `String` | `percentage` or `fixed` |
| `discountValue` | `double` | Discount amount |
| `originalPrice` | `double` | Service price when offer created |
| `offerPrice` | `double` | Computed discounted price |
| `maxQuantity` | `int?` | Max units per customer |
| `isActive` | `bool` | Toggle active/inactive |
| `createdAt` | `DateTime?` | Creation timestamp |
| `updatedAt` | `DateTime?` | Last update |

## Offer Price Calculation

```dart
if (discountType == 'percentage') {
  offerPrice = originalPrice - (originalPrice * discountValue / 100);
} else {
  offerPrice = originalPrice - discountValue;
}
```

## Related

- [Promotions & Offers Feature](../features/promotions-offers.md) — UI integration
- [Admin: Promotions](../../admin-web/features/promotions.md) — Campaign management
- [Seller: Offers](../../seller-web/features/promotions-offers.md) — Offer creation
- [DB: Promotions](../../supabase/tables/promotions.md) — Promotions table
