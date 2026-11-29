---
icon: lucide/list
description: Complete feature index for the PharmaNet Flutter mobile app.
---

# Features

The mobile app is organized into feature modules under `lib/features/`. Each module contains presentation pages, widgets, and (optionally) providers and models.

| Module | Pages | Source Directory | Key Providers |
|--------|-------|-----------------|---------------|
| [Authentication](./auth.md) | 2 | `features/auth/` | `authStateProvider`, `currentUserProvider` |
| [Onboarding](./onboarding.md) | 1 | `features/onboarding/` | `onboardingService` |
| [Home](./home.md) | 3 | `features/public/` | `cmsProvider`, `featuredProductsProvider` |
| [Products](./products.md) | 3 | `features/pharmacy/` + `public/` | `productsProvider`, `categoriesProvider` |
| [Pharmacies](./pharmacies.md) | 3 | `features/pharmacy/` | `pharmaciesProvider`, `nearbyPharmaciesProvider` |
| [Cart & Checkout](./cart.md) | 2 | `features/cart/` | `cartProvider`, `addressProvider` |
| [Orders](./orders.md) | 5 | `features/orders/` + `public/` | `ordersProvider`, `orderDetailsProvider` |
| [Payments](./payments.md) | 4 | `features/cart/` + `orders/` | `paymentService` |
| [Promotions & Offers](./promotions-offers.md) | — | Shared widgets | `activeOffersMapProvider` |
| [Notifications](./notifications.md) | 2 | `features/public/` | `notificationsProvider`, `unreadCountProvider` |
| [Profile & Security](./profile.md) | 17 | `features/profile/` | `profileProvider`, `securitySettingsProvider` |
| [Wishlist](./wishlist.md) | 1 | `features/public/` | `wishlistProvider` |
| [Chat & Messenger](./chat.md) | 3 | `features/pharmacist/` | `chatRoomsStreamProvider` |
| [Reviews](./reviews.md) | — | Shared widgets | `productReviewsProvider` |
| [Pharmacist Dashboard](./pharmacist.md) | 16 | `features/pharmacist/` | `pharmacistProvider` |
| [Featured & Subscriptions](./featured-subscriptions.md) | — | `core/providers/` | `subscriptionServiceProvider` |

## Shared Widgets

18 reusable widgets live in `lib/widgets/shared/`:

| Widget | File | Purpose |
|--------|------|---------|
| `AppToast` | `app_toast.dart` | Toast notifications |
| `CustomButton` | `custom_button.dart` | Styled buttons |
| `CustomCard` | `custom_card.dart` | Reusable cards |
| `CurvedHeader` | `curved_header.dart` | Decorative headers |
| `EmptyState` | `empty_state.dart` | Empty state placeholders |
| `LoadingIndicator` | `loading_indicator.dart` | Loading spinners |
| `ProductCard` | `product_card.dart` | Product grid items |
| `QuickActionItem` | `quick_action_item.dart` | Home quick action buttons |
| `ResponsiveLayout` | `responsive_layout.dart` | Adaptive layouts |
| `SplashPage` | `splash_page.dart` | App splash screen |
| `StatCard` | `stat_card.dart` | KPI statistic cards |
| `LoginPromptModal` | `login_prompt_modal.dart` | Guest → login prompts |
| `ModernDropdown` | `modern_dropdown.dart` | Custom dropdowns |
| `LanguageSelectionDialog` | `language_selection_dialog.dart` | Language picker |
| `AppDialogs` | `app_dialogs.dart` | Reusable dialogs |
| `AppLoadingScreen` | `app_loading_screen.dart` | Full-screen loading |

## Related

- [Architecture](../architecture.md) — Code structure and patterns
- [Providers](../providers/) — Riverpod state management
- [Models](../models/) — Data models
