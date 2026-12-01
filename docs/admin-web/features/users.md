---
icon: lucide/users
description: User management — list, edit, activate/deactivate, and service provider approval workflow.
---

# Users

Source: `servicebook-admin/src/pages/Users/Users.jsx`

## Tabs

| Tab | Component | Description |
|-----|-----------|-------------|
| All Users | `UserList` | Search, filter, paginate all profiles |
| Pending Service Providers | `ApproveService Providers` | Review and approve/reject service provider registrations |

## Redux Slice

Source: `servicebook-admin/src/store/userSlice.js`

| State | Type |
|-------|------|
| `users[]` | Array of profiles |
| `pendingService Providers[]` | Service Provider registrations awaiting review |
| `filters` | `{ role, status, search }` |
| `pagination` | `{ page, limit, total }` |

| Action | Description |
|--------|-------------|
| `fetchUsers(params)` | Paginated user list |
| `fetchPendingService Providers()` | Pending approvals |
| `updateUser({id, data})` | Edit user |
| `updateUserStatus({id, status})` | Activate/deactivate |
| `deleteUser(id)` | Delete user |
| `approveService Provider({id, data})` | Approve + set role to `seller` |
| `rejectService Provider({id, reason})` | Reject with reason |

## Components

| Component | File | Description |
|-----------|------|-------------|
| `UserList` | `components/users/UserList.jsx` | Table with search, filters, pagination |
| `UserDetailsModal` | `components/users/UserDetailsModal.jsx` | Full profile view |
| `UserEditDialog` | `components/users/UserEditDialog.jsx` | Edit user form |
| `ApproveService Providers` | `components/users/ApproveService Providers.jsx` | Registration review cards |
| `DocumentViewerModal` | `components/users/DocumentViewerModal.jsx` | License/ID document preview |
| `Service ProviderDetailsModal` | `components/users/Service ProviderDetailsModal.jsx` | Full service provider info |
| `RejectionModal` | `components/users/RejectionModal.jsx` | Reason input dialog |

## Service Provider Approval Flow

1. Service Provider registers via mobile app → `sellers.approval_status = 'pending'`
2. Admin sees new entry in Pending Service Providers tab
3. Admin reviews documents (business license, service provider license, ID)
4. Admin chooses **Approve** (sets role → `seller`, sends notification) or **Reject** (sends reason notification)
5. Service Provider receives push notification with result

## Related

- [Services](./services.md) — Service approval by admins
- [DB: Sellers](../../supabase/tables/sellers.md) — Sellers table schema
