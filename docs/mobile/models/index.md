---
icon: lucide/database
description: Overview of all Freezed data models used in the Flutter app.
---

# Models (Flutter)

All data models use **Freezed** for immutable data classes with `copyWith`, `==` override, JSON serialization, and union types.

Source: `pharmanet/lib/core/models/`

## Model Inventory

| Model | File | Freezed? | Key Purpose |
|-------|------|----------|-------------|
| [User](./user.md) | `api_models.dart` | No | Auth user (mobile, email, role) |
| [Profile](./user.md) | `profile_model.dart` | Yes | Full user profile with settings |
| [Seller](./user.md) | `profile_model.dart` | Yes | Pharmacy/seller profile |
| [Product](./product.md) | `product_model.dart` | Yes | Product with variants, pricing |
| [Category](./product.md) | `product_model.dart` | Yes | Product category |
| [Brand](./product.md) | `product_model.dart` | Yes | Manufacturer |
| [Order](./order.md) | `order_model.dart` | Yes | Order with items, payment |
| [Payment](./order.md) | `order_model.dart` | Yes | Chapa transaction record |
| [Promotion](./promotion.md) | `promotion_model.dart` | Yes | Campaign timeline |
| [OfferProduct](./promotion.md) | `promotion_model.dart` | Yes | Seller discount offer |
| [AppNotification](./notification.md) | `notification_model.dart` | Yes | User notification |
| [CartItem](./cart.md) | `cart_model.dart` | Yes | Cart entry |
| [Address](./address.md) | `address_model.dart` | Yes | User shipping address |
| [ChatRoom](./chat.md) | `chat_model.dart` | Yes | Chat conversation |
| [ChatMessage](./chat.md) | `chat_model.dart` | Yes | Chat message |
| [Review](./review.md) | `review_model.dart` | Yes | Product review |
| [SecuritySettings](./user.md) | `security_settings_model.dart` | Yes | Security preferences |

## Code Generation

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

This generates:
- `.freezed.dart` — Freezed implementation
- `.g.dart` — JSON serialization

## Related

- [Architecture](../architecture.md) — App structure
- [Providers](../providers/) — Riverpod state management
- [Supabase Schema](../../supabase/schema.md) — Database tables
