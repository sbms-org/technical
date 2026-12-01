---
icon: lucide/pill
description: Service-related providers — categories, service list, details, search, and featured.
---

# Services Providers

Source: `servicebook/lib/core/providers/service_provider.dart`

## Provider Reference

| Provider | Type | Description |
|----------|------|-------------|
| `categoriesProvider` | `FutureProvider<List<Category>>` | All categories |
| `servicesProvider` | `FutureProvider.family<Map<String, dynamic>, ServiceParams>` | Filtered service list |
| `serviceDetailsProvider` | `FutureProvider.family<Service, String>` | Single service with full data |
| `featuredServicesProvider` | `FutureProvider<List<Service>>` | Featured services |
| `combinedServicesProvider` | `FutureProvider.family<List<ServiceWithFlag>, ServiceParams>` | Featured-first service list |
| `searchServicesProvider` | `FutureProvider.family<List<Service>, String>` | Search results |

## Usage Examples

```dart
// Fetch categories
final categories = ref.watch(categoriesProvider);

// Fetch services with filters
final params = ServiceParams(categoryId: catId, page: 1, limit: 20);
final services = ref.watch(servicesProvider(params));

// Get service details
final service = ref.watch(serviceDetailsProvider(serviceId));

// Search
final results = ref.watch(searchServicesProvider('aspirin'));

// Combined (featured first)
final combined = ref.watch(combinedServicesProvider(ServiceParams(limit: 10)));
```

## Related

- [Services Feature](../features/services.md) — UI and API
- [Service Model](../models/service.md) — Data model fields
