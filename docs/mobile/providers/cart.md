---
icon: lucide/shopping-cart
description: Cart provider — local state synced with Supabase.
---

# Cart Provider

Source: `servicebook/lib/core/providers/cart_provider.dart`

## Provider Reference

| Provider | Type | Description |
|----------|------|-------------|
| `cartProvider` | `NotifierProvider<CartNotifier, List<CartItem>>` | Cart items with actions |

## Notifier Actions

| Method | Description |
|--------|-------------|
| `addItem(service, quantity)` | Add or increment quantity |
| `removeItem(serviceId)` | Remove from cart |
| `updateQuantity(serviceId, quantity)` | Set quantity |
| `clearCart()` | Empty cart |
| `loadCart()` | Sync from Supabase on app start |

The notifier keeps the Supabase `cart_items` table in sync with every mutation.

## CartItem Model

```dart
@freezed
class CartItem with _$CartItem {
  const factory CartItem({
    required Service service,
    @Default(1) int quantity,
  }) = _CartItem;
}
```

## Usage

```dart
final cart = ref.watch(cartProvider);
final cartNotifier = ref.read(cartProvider.notifier);

// Add to cart
cartNotifier.addItem(service, 1);

// Get total items
final itemCount = cart.fold<int>(0, (sum, item) => sum + item.quantity);
```

## Related

- [Cart & Checkout Feature](../features/cart.md) — UI
- [Cart Model](../models/cart.md) — Data model
