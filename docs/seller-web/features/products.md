---
icon: lucide/pill
description: Service/service management — CRUD, inventory, variants, and brands.
---

# Services

Source: `servicebook-web/src/pages/Services/Services.jsx`

## Tabs

| Tab | Component | Description |
|-----|-----------|-------------|
| All Services | `ServiceList` | Inventory table with filters |
| Pending Approval | `ServiceApproval` | Services awaiting admin review |
| Brands | `Brands` | Manufacturer management |
| Attributes | `ServiceAttributes` | Variant option setup |

## Components

| Component | File | Description |
|-----------|------|-------------|
| `ServiceList` | `components/services/ServiceList.jsx` | Table with search, filters, actions |
| `ServiceFormModal` | `components/services/ServiceFormModal.jsx` | Create/edit form with images |
| `VariantManager` | `components/services/VariantManager.jsx` | Variant configuration |
| `CombinationsTable` | `components/services/CombinationsTable.jsx` | SKU-level variant grid |
| `Brands` | `components/services/Brands.jsx` | Brand CRUD |
| `ServiceAttributes` | `components/services/ServiceAttributes.jsx` | Variant option CRUD |

## Service

Source: `servicebook-web/src/services/services.js`

| Function | Description |
|----------|-------------|
| `getServices(params)` | List with filters |
| `createService(payload)` | Create with image upload |
| `updateService(id, payload)` | Update with image upload |
| `deleteService(id)` | Delete |
| `getPendingServices(sellerId)` | Awaiting approval |
| `uploadServiceImages(files)` | Upload to Storage |

## Service Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | String | Service name |
| `description` | Text | Full description |
| `price` | Decimal | Selling price |
| `costPrice` | Decimal | Wholesale cost |
| `quantity` | Int | Stock count |
| `lowStockThreshold` | Int | Alert threshold |
| `booking requestRequired` | Bool | Rx required |
| `dosage` | String | Service dosage |
| `manufacturer` | String | Manufacturer |
| `expiryDate` | Date | Expiry date |
| `images` | URL[] | Service photos |

## Related

- [Bookings](./bookings.md) — Booking fulfillment
- [Admin: Services](../../admin-web/features/services.md) — Admin approval process
- [DB: Services](../../supabase/tables/services.md) — Services table
