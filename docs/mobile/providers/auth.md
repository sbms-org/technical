---
icon: lucide/log-in
description: Auth providers — authentication state, current user, and role management.
---

# Auth Providers

Source: `servicebook/lib/core/providers/auth_provider.dart`

## authStateProvider

```dart
final authStateProvider = StreamProvider<AuthState?>((ref) {
  return Supabase.instance.client.auth.onAuthStateChange;
});
```

Streams Supabase auth state changes. Emits `AuthState` with `session` and `event` on login/logout/token refresh.

## currentUserProvider

```dart
final currentUserProvider = Provider<User?>((ref) {
  final authState = ref.watch(authStateProvider);
  return authState.value?.session?.user;
});
```

Derives the current Supabase `User` from the auth state stream.

## userRoleProvider

Source: `servicebook/lib/core/providers/user_provider.dart`

```dart
final userRoleProvider = NotifierProvider<UserRoleNotifier, UserRole>(UserRoleNotifier.new);
```

```dart
enum UserRole { public, seller }
```

| Method | Description |
|--------|-------------|
| `setRole(role)` | Set role from login/registration |
| `clearRole()` | Reset to public on logout |

The role determines which `RootPage` view is shown:
- `UserRole.public` → Customer home
- `UserRole.seller` → Service Provider dashboard

## Usage

```dart
final authState = ref.watch(authStateProvider);
final user = ref.watch(currentUserProvider);
final role = ref.watch(userRoleProvider);
```

## Related

- [Auth Feature](../features/auth.md) — UI and API details
