---
icon: lucide/home
description: Home screen with banners, featured services, categories, hot deals, nearby service providers, and quick actions.
---

# Home

Source: `servicebook/lib/features/public/presentation/pages/`

## Pages

| Page | File | Description |
|------|------|-------------|
| `PublicHomePage` | `public/presentation/pages/public_home_page.dart` | Main customer home with `HomeTab` |
| `HomeTab` | `public/presentation/pages/home_tab.dart` | Full home screen content |
| `AllCategoriesPage` | `public/presentation/pages/all_categories_page.dart` | Full category grid |
| `AllFeaturedServicesPage` | `public/presentation/pages/all_featured_services_page.dart` | All featured services |

## HomeTab Sections (top to bottom)

| Section | Widget/Provider | Description |
|---------|----------------|-------------|
| Notification Bell | `unreadCountProvider` | Icon badge with unread count |
| Main Banner Carousel | `bannersProvider` (position: `home_main`) | Auto-scrolling banner rotator |
| Quick Actions | `QuickActionItem` | Alerts, Bookings, Wallet, Language (alerts badge from `unreadCountProvider`) |
| Categories Grid | `categoriesProvider` | Top categories row with "See All" |
| Hot Deals Carousel | `activePromotionsProvider` | Active promotion cards with discount info |
| Featured Services | `combinedServicesProvider` (featured-first) | Service grid with offer pricing |
| Nearby Service Providers | `nearbyService ProvidersProvider` (subscribed only) | Horizontal service provider cards |

## Cursor-Based Data Flow

```dart
// HomeTab fetches data in parallel:
final bannersAsync = ref.watch(bannersProvider('home_main'));
final categoriesAsync = ref.watch(categoriesProvider);
final promotionsAsync = ref.watch(activePromotionsProvider);
final servicesAsync = ref.watch(combinedServicesProvider(ServiceParams(limit: 10)));
final service providersAsync = ref.watch(nearbyService ProvidersProvider);
```

## Key Widgets

| Widget | File | Purpose |
|--------|------|---------|
| `ServiceCard` | `widgets/shared/service_card.dart` | Service grid item with offer-aware pricing |
| `QuickActionItem` | `widgets/shared/quick_action_item.dart` | Icon + label action buttons |
| `NearbyService Providers` | `widgets/home/nearby_service providers.dart` | Horizontal service provider scroll |
| `AdvancedSearchSheet` | `public/presentation/widgets/advanced_search_sheet.dart` | Search bottom sheet with filters |

## Related

- [Services](./services.md) — Service search and listing
- [Service Providers](./service providers.md) — Service Provider detail and map
- [Promotions & Offers](./promotions-offers.md) — Hot deals and discount pricing
- [Notifications](./notifications.md) — Notification list and management
