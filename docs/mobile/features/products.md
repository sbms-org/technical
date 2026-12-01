---
icon: lucide/pill
description: Service catalog, search, filtering, variants, and detail pages.
---

# Services

Source: `servicebook/lib/features/service provider/` + `servicebook/lib/features/public/`

## Pages

| Page | File | Description |
|------|------|-------------|
| `Service ProviderCatalogPage` | `features/service provider/presentation/pages/service provider_catalog_page.dart` | Services within a service provider |
| `ServiceDetailsPage` | `features/service provider/presentation/pages/service_details_page.dart` | Full service detail with offers |
| `AllFeaturedServicesPage` | `features/public/presentation/pages/all_featured_services_page.dart` | All featured services grid |
| `AdvancedSearchSheet` | `features/public/presentation/widgets/advanced_search_sheet.dart` | Bottom sheet search with filters |

## API

Source: `servicebook/lib/core/api/service_api.dart`

| Method | Description |
|--------|-------------|
| `fetchServices(page, limit, categoryId, search, minPrice, maxPrice, minRating, booking request, inStock)` | Paginated service list with filters |
| `getServiceById(id)` | Full service details with category, brand, seller, variants |
| `searchServices(query)` | Real-time search by name/description |
| `fetchCombinedServices(limit)` | Featured-first service list |
| `getFeaturedServices(limit)` | Subscribed service provider featured services |
| `getServiceVariants(serviceId)` | Variant combinations for a service |

## Providers

| Provider | Type | Description |
|----------|------|-------------|
| `categoriesProvider` | `FutureProvider<List<Category>>` | All categories |
| `servicesProvider` | `FutureProvider.family<ServiceParams>` | Filtered service list |
| `serviceDetailsProvider` | `FutureProvider.family<String>` | Single service detail |
| `featuredServicesProvider` | `FutureProvider<List<Service>>` | Featured services |
| `combinedServicesProvider` | `FutureProvider.family<ServiceParams>` | Featured-first services |
| `searchServicesProvider` | `FutureProvider.family<String>` | Search results |

## Service Detail Page

The `ServiceDetailsPage` includes:

| Section | Details |
|---------|---------|
| Image Carousel | Swipeable service images with `photo_view` zoom |
| Service Info | Name, price, dosage, manufacturer, booking request badge |
| Offer Banner | Discount badge from `activeOffersMapProvider` |
| Variants | Size/color selection with price/stock updates |
| Specifications | Category, brand, expiry, weight, dimensions |
| Seller Card | Service Provider info with rating and chat button |
| Reviews | Rating summary + review list |
| Bottom Bar | Quantity selector + Add to Cart / Buy Now |

## Offer-Aware Pricing

Source: `servicebook/lib/features/service provider/presentation/widgets/service_header_info.dart`

The pricing widget checks `activeOffersMapProvider` for each service:

```dart
final activeOffers = ref.watch(activeOffersMapProvider);
final offer = activeOffers[service.id];
```

If an active offer exists:
- Show **offer price** as the main price (green)
- Show **original price** with strikethrough
- Show **discount badge** (e.g., "-20%")

## Variants

Services can have:
- `VariantOption` (e.g., "Size", "Color")
- `VariantValue` (e.g., "Small", "Red")
- `VariantCombination` (SKU-level price + stock)

The `CombinationsTable` in the admin web app manages these.

## Related

- [Service Providers](./service providers.md) — Service Provider catalog and detail
- [Promotions & Offers](./promotions-offers.md) — Offer pricing details
- [Cart & Checkout](./cart.md) — Adding services to cart
- [DB: Services](../../supabase/tables/services.md) — Services table schema
