---
icon: lucide/map-pin
description: Location provider — GPS position and state management.
---

# Location Provider

Source: `servicebook/lib/core/providers/location_provider.dart`

## Provider Reference

| Provider | Type | Description |
|----------|------|-------------|
| `locationProvider` | `StateNotifierProvider<LocationNotifier, LocationState>` | GPS position state |

## LocationState

```dart
class LocationState {
  final LatLng? position;
  final bool isLoading;
  final String? error;
}
```

## Notifier Actions

| Method | Description |
|--------|-------------|
| `requestLocation()` | Request GPS permission and get position |
| `setLocation(LatLng)` | Manually set position (from map picker) |
| `clearLocation()` | Reset state |

## Dependencies

- `geolocator` — GPS positioning
- `geocoding` — Reverse geocode (address from coordinates)
- `LocationService` — Distance calculation, address autocomplete via MapTiler

## Usage

```dart
final locationState = ref.watch(locationProvider);
final currentPosition = locationState.position;

// Nearby service providers use this location
final nearby = ref.watch(nearbyService ProvidersProvider);
```

## Related

- [Service Providers Feature](../features/service providers.md) — Nearby service provider discovery
- [Location Service](../architecture.md) — Service layer
