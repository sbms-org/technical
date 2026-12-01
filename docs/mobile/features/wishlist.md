---
icon: lucide/heart
description: Wishlist and bookmark functionality for saving services.
---

# Wishlist

Source: `servicebook/lib/features/public/presentation/pages/wishlist_page.dart`

## Pages

| Page | File | Description |
|------|------|-------------|
| `WishlistPage` | `features/public/presentation/pages/wishlist_page.dart` | Saved services list |

## Provider

Source: `servicebook/lib/core/providers/wishlist_provider.dart`

| Provider | Type | Description |
|----------|------|-------------|
| `wishlistProvider` | `AsyncNotifierProvider<List<Service>>` | Wishlist items |

## API

Source: `servicebook/lib/core/api/wishlist_api.dart`

| Method | Description |
|--------|-------------|
| `fetchWishlist()` | Get wishlist with items |
| `addToWishlist(serviceId)` | Add service |
| `removeFromWishlist(serviceId)` | Remove service |
| `isInWishlist(serviceId)` | Check if already saved |

## Bookmark Provider

Source: `servicebook/lib/core/providers/bookmark_provider.dart`

| Provider | Type | Description |
|----------|------|-------------|
| `bookmarkProvider` | `AsyncNotifierProvider<List<Map<String, dynamic>>>` | Generic bookmarks |

## Related

- [Services](./services.md) — Services that can be wishlisted
- [Cart](./cart.md) — Add wishlist items to cart
