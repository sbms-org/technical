---
icon: lucide/store
description: Service Provider discovery with map view, nearby search, and store details.
---

# Service Providers

Source: `servicebook/lib/features/service provider/`

## Pages

| Page | File | Description |
|------|------|-------------|
| `Service ProviderDetailPage` | `features/service provider/presentation/pages/service provider_detail_page.dart` | Full service provider profile |
| `Service ProviderCatalogPage` | `features/service provider/presentation/pages/service provider_catalog_page.dart` | Service Provider's service listing |
| `Service ProvidersMapPage` | `features/service provider/presentation/pages/service providers_map_page.dart` | Map view of nearby service providers |

## APIs

Source: `servicebook/lib/core/api/service provider_api.dart`

| Method | Description |
|--------|-------------|
| `fetchAllService Providers()` | All approved service providers |
| `getService ProviderById(id)` | Single service provider detail |
| `fetchNearbyService Providers(lat, lng, radius)` | Subscribed service providers within radius |
| `fetchService ProviderServices()` | Current service provider's services (seller) |
| `getService ProviderDashboard()` | Dashboard stats (seller) |
| `registerService Provider(...)` | Apply as a service provider |
| `updateService ProviderProfile(data)` | Update store profile |
| `updateLocation(lat, lng)` | Update user's location |

## Providers

| Provider | Type | Description |
|----------|------|-------------|
| `service providersProvider` | `FutureProvider<List<Service Provider>>` | All approved service providers |
| `nearbyService ProvidersProvider` | `FutureProvider<List<Service Provider>>` | Nearby subscribed service providers |
| `service providerDetailsProvider` | `FutureProvider.family<String>` | Single service provider details |
| `locationProvider` | `StateNotifierProvider<LocationState>` | Current GPS position |

## Nearby Service Provider Filtering

Service Providers are **filtered by subscription status**:

- Only service providers with an **active subscription** appear in the nearby list
- A DB view `service provider_subscription_status` computes visibility
- Non-subscribed service providers are hidden from customer discovery
- This incentivizes service provider subscription purchases

## Map Integration

The `Service ProvidersMapPage` uses `flutter_map` with OpenStreetMap tiles:

```dart
import 'package:flutter_map/flutter_map.dart';
import 'package:latlong2/latlong.dart';

MapController mapController = MapController();
// Markers from nearbyService ProvidersProvider
// Current location marker from locationProvider
```

## Service Provider Detail

The detail page shows:
- Store banner + logo
- Store name, description, rating
- Operating hours (if configured)
- Contact info (phone, email, address)
- Service Provider license info
- "Chat" button to start conversation
- Services tab (catalog)

## Related

- [Services](./services.md) — Service Provider catalog per store
- [Chat](./chat.md) — In-app messaging with service providers
- [Home](./home.md) — Nearby service providers on home screen
