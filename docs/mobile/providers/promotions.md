---
icon: lucide/tag
description: Promotion and offer providers — active promotions, offers map, and service-level offer lookups.
---

# Promotions Providers

Source: `servicebook/lib/core/providers/promotion_provider.dart`

## Provider Reference

| Provider | Type | Description |
|----------|------|-------------|
| `activePromotionsProvider` | `FutureProvider<List<Promotion>>` | Currently active promotions |
| `promotionDetailsProvider` | `FutureProvider.family<Promotion, String>` | Single promotion detail |
| `activeOffersProvider` | `FutureProvider<List<OfferService>>` | All active offers |
| `activeOffersMapProvider` | `Provider<Map<String, OfferService>>` | **Key provider** — serviceId → offer lookup map |
| `offersByPromotionProvider` | `FutureProvider.family<List<OfferService>, String>` | Offers for a promotion |
| `offersByServiceProvider` | `FutureProvider.family<List<OfferService>, String>` | Offers for a service |

## activeOffersMapProvider (Key Provider)

```dart
final activeOffersMapProvider = Provider<Map<String, OfferService>>((ref) {
  final offersAsync = ref.watch(activeOffersProvider);
  return offersAsync.valueOrNull?.fold({}, (map, offer) {
    map[offer.serviceId] = offer;
    return map;
  }) ?? {};
});
```

This provider is consumed by `ServiceCard`, `ServiceHeaderInfo`, and `ServiceDetailsPage` to show offer pricing on any service display.

## Usage

```dart
// Get best offer for a service
final offersMap = ref.watch(activeOffersMapProvider);
final offer = offersMap[service.id];

if (offer != null) {
  // Show offer price with strikethrough
  Text('${offer.offerPrice} ETB', style: TextStyle(color: Colors.green));
  Text('${offer.originalPrice} ETB', style: TextStyle(decoration: TextDecoration.lineThrough));
}
```

## Related

- [Promotions & Offers Feature](../features/promotions-offers.md) — UI integration
- [Promotion Model](../models/promotion.md) — Data model
