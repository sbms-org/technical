---
icon: lucide/pill
description: Service management — CRUD, approval workflow, variants, brands, and attributes.
---

# Services

Source: `servicebook-admin/src/pages/Services/Services.jsx`

## Tabs

| Tab | Component | Description |
|-----|-----------|-------------|
| All Services | `ServiceList` | Table with filters, search, pagination |
| Pending Approval | `ServiceApproval` | Approve/reject queue |
| Brands | `Brands` | Manufacturer CRUD |
| Attributes | `ServiceAttributes` | Variant option management |

## Redux Slice

Source: `servicebook-admin/src/store/serviceSlice.js`

| Action | Description |
|--------|-------------|
| `fetchServices()` | Service list with filters |
| `fetchPendingServices()` | Approval queue |
| `approveService(id)` | Set status to approved |
| `rejectService(id, reason)` | Reject with reason |
| `createService(payload)` | New service |
| `updateService(id, payload)` | Edit service |
| `deleteService(id)` | Delete service |
| `toggleFeatured(id)` | Toggle featured flag |

## Service

Source: `servicebook-admin/src/services/services.js`

| Function | Description |
|----------|-------------|
| `getServices(params)` | List with filters and subscription filter for mobile |
| `uploadServiceImages(files)` | Upload to Supabase Storage |
| `createService(payload)` | Handles FormData with images |
| `updateService(id, payload)` | Handles FormData with images |
| `approveService(id)` | Approve + send notification to seller |
| `rejectService(id, reason)` | Reject + send notification |

## Components

| Component | File | Description |
|-----------|------|-------------|
| `ServiceList` | `components/services/ServiceList.jsx` | Table with filters, actions |
| `ServiceFormModal` | `components/services/ServiceFormModal.jsx` | Create/edit form with image upload |
| `ServiceApproval` | `components/services/ServiceApproval.jsx` | Review queue |
| `Brands` | `components/services/Brands.jsx` | Brand CRUD |
| `ServiceAttributes` | `components/services/ServiceAttributes.jsx` | Variant option CRUD |
| `VariantManager` | `components/services/VariantManager.jsx` | Variant configuration |
| `CombinationsTable` | `components/services/CombinationsTable.jsx` | SKU-level variant grid |

## Service Analytics

Route: `/services/:id/analytics`

Source: `servicebook-admin/src/pages/Services/ServiceAnalytics.jsx`

Shows:
- Service info card
- Stats: Revenue, Units Sold, Bookings, Avg Booking Value
- 30-day sales trend chart
- Recent bookings table for the service

## Related

- [Users](./users.md) — User management, service provider approval
- [Categories](./categories.md) — Category tree management
- [DB: Services](../../supabase/tables/services.md) — Services table
