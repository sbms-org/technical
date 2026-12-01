---
icon: lucide/tag
description: Promotion campaigns, offer-based discount pricing, and hot deals on the mobile app.
---

# Promotions & Offers

Source: Various widget and provider files across the Flutter app.

## Overview

The promotions system allows **admins** to create campaign timelines and **sellers** to submit discount offers on specific services. The mobile app displays these offers as discounted pricing on service cards and detail pages.

## Data Flow

```mermaid
sequenceDiagram
    participant A as Admin (Web)
    participant S as Seller (Web)
    participant DB as Supabase
    participant M as Mobile App

    A->>DB: Create promotion (draft → active)
    S->>DB: Create offer (service + discount)
    DB-->>DB: Offer computed with offerPrice
    M->>DB: Fetch active promotions
    M->>DB: Fetch active offers
    DB-->>M: Promotion + Offer data
    M->>M: Build activeOffersMap (serviceId → offer)
    M->>M: Display offer pricing with strikethrough
```

## APIs

Source: `servicebook/lib/core/api/promotion_api.dart`

| Method | Description |
|--------|-------------|
| `fetchActivePromotions()` | Current active promotions |
| `getPromotionById(id)` | Single promotion detail |
| `getPromotionBanners(promotionId)` | Banners for a promotion |

Source: `servicebook/lib/core/api/offer_api.dart`

| Method | Description |
|--------|-------------|
| `fetchActiveOffers()` | All active offer services |
| `getOffersByPromotion(promotionId)` | Offers for a specific promotion |
| `getOffersByService(serviceId)` | Offers for a specific service |

## Providers

Source: `servicebook/lib/core/providers/promotion_provider.dart`

| Provider | Type | Description |
|----------|------|-------------|
| `activePromotionsProvider` | `FutureProvider<List<Promotion>>` | Active promotions for Hot Deals carousel |
| `promotionDetailsProvider` | `FutureProvider.family<String>` | Single promotion detail |
| `activeOffersProvider` | `FutureProvider<List<OfferService>>` | All active offer services |
| `activeOffersMapProvider` | `Provider<Map<String, OfferService>>` | **serviceId → best offer** (computed) |
| `offersByPromotionProvider` | `FutureProvider.family<String>` | Offers for a promotion |
| `offersByServiceProvider` | `FutureProvider.family<String>` | Offers for a service |

## Offer Price Calculation

```dart
// In offer creation (CreateOffer.jsx):
if (discountType === 'percentage') {
  offerPrice = originalPrice - (originalPrice * discountValue / 100);
} else {
  offerPrice = originalPrice - discountValue;
}
```

## UI Integration Points

| Location | Component | File |
|----------|-----------|------|
| Home screen | Hot Deals carousel | `features/public/presentation/pages/home_tab.dart` |
| Service card | Striketrhough pricing | `widgets/shared/service_card.dart` |
| Service detail | Discount badge + offer price | `features/service provider/presentation/widgets/service_header_info.dart` |
| Service detail | Offer banner section | `features/service provider/presentation/pages/service_details_page.dart` |

## Related

- [Services](./services.md) — Offer pricing on service display
- [Home](./home.md) — Hot Deals carousel
- [Admin: Promotions](../../admin-web/features/promotions.md) — Promotion management
- [Seller: Offers](../../seller-web/features/promotions-offers.md) — Offer creation
