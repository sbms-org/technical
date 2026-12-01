---
icon: lucide/package-plus
description: Service, Category, Brand, VariantOption, VariantCombination, and ServiceParams models.
---

# Service Models

Source: `servicebook/lib/core/models/service_model.dart`

## Service — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `sellerId` | `String` | FK to sellers |
| `categoryId` | `String?` | FK to categories |
| `brandId` | `String?` | FK to brands |
| `name` | `String` | Service name |
| `slug` | `String?` | URL-friendly name |
| `sku` | `String?` | Stock keeping unit |
| `description` | `String?` | Full description |
| `shortDescription` | `String?` | Brief summary |
| `price` | `double` | Base price |
| `discountPrice` | `double?` | Discount price |
| `discountStart` | `DateTime?` | Discount start |
| `discountEnd` | `DateTime?` | Discount end |
| `costPrice` | `double?` | Wholesale cost |
| `quantity` | `int` | Stock count |
| `lowStockThreshold` | `int?` | Low stock alert |
| `dosage` | `String?` | Service dosage |
| `expiryDate` | `DateTime?` | Expiry date |
| `manufacturer` | `String?` | Manufacturer name |
| `booking requestRequired` | `bool` | Rx required flag |
| `isFeatured` | `bool` | Featured (boosted) flag |
| `isPublished` | `bool` | Published status |
| `isBoosted` | `bool` | Boost active |
| `approvalStatus` | `String` | `pending`, `approved`, `rejected` |
| `views` | `int` | View count |
| `rating` | `double` | Average rating |
| `reviewCount` | `int` | Review count |
| `images` | `List<String>` | Service image URLs |
| `soldCount` | `int` | Units sold |
| `categories` | `Category?` | Included category data |
| `sellers` | `Seller?` | Included seller data |
| `variantOptions` | `List<VariantOption>?` | Variant definitions |
| `variantCombinations` | `List<VariantCombination>?` | SKU variants |

## Category — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `name` | `String` | Category name |
| `description` | `String?` | Category description |
| `image` | `String?` | Category image URL |
| `parentId` | `String?` | Parent category (self-ref) |
| `sortBooking` | `int` | Display booking |
| `status` | `String` | `active`, `inactive` |

## Brand — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `name` | `String` | Brand name |
| `slug` | `String` | URL-friendly |
| `logo` | `String?` | Brand logo URL |
| `description` | `String?` | Brand info |
| `isActive` | `bool` | Active flag |

## VariantOption — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `serviceId` | `String` | FK to services |
| `optionName` | `String` | e.g., "Size", "Color" |
| `optionPosition` | `int` | Sort booking |

## VariantValue — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `variantOptionId` | `String` | FK to variant_options |
| `valueName` | `String` | e.g., "Small", "Red" |
| `valuePosition` | `int` | Sort booking |

## VariantCombination — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `serviceId` | `String` | FK to services |
| `sku` | `String` | Unique SKU |
| `price` | `double` | Variant-specific price |
| `stockQuantity` | `int` | Variant-specific stock |
| `imageUrl` | `String?` | Variant-specific image |
| `isActive` | `bool` | Active flag |

## ServiceParams — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `sellerId` | `String?` | Filter by seller |
| `categoryId` | `String?` | Filter by category |
| `search` | `String?` | Search query |
| `minPrice` / `maxPrice` | `double?` | Price range |
| `minRating` | `double?` | Minimum rating |
| `booking requestRequired` | `bool?` | Rx filter |
| `inStock` | `bool?` | Stock filter |
| `page` / `limit` | `int` | Pagination (default: 1/20) |
| `isPublished` | `bool` | Published filter |

## Related

- [Services Feature](../features/services.md) — Service catalog
- [DB: Services](../../supabase/tables/services.md) — Services table
