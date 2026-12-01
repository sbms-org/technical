---
icon: lucide/compass
description: High-level overview of the ServiceBook platform architecture, components, and data flow.
---

# Platform Overview

ServiceBook connects **customers**, **service providers**, and **platform administrators** through a unified ecosystem.

## Business Domains

| Domain | Description |
|--------|-------------|
| **Customer Experience** | Browse services, find nearby service providers, place bookings, track deliveries, chat with service providers |
| **Service Provider Operations** | Manage inventory, process bookings, configure store profile, create promotions, track earnings |
| **Platform Administration** | Manage users, approve service providers/services, configure CMS, review reports, handle payments |

## User Roles

| Role | Access | Description |
|------|--------|-------------|
| `customer` | Mobile App | Browse, booking, review, chat, manage profile |
| `seller` | Mobile App + Seller Web | Manage service provider, services, bookings, promotions |
| `admin` | Admin Web | Full system management, approvals, analytics |

## Data Flow

```mermaid
sequenceDiagram
    participant C as Customer (Mobile)
    participant P as Service Provider (Mobile/Seller Web)
    participant A as Admin (Admin Web)
    participant S as Supabase
    participant CP as Chapa

    C->>S: Browse services, search, filter
    S-->>C: Service data
    C->>S: Add to cart, create booking
    C->>CP: Pay via Chapa
    CP-->>C: Payment callback
    C->>S: Confirm payment
    S-->>P: Notify of new booking
    P->>S: Update booking status
    S-->>C: Real-time booking update
    A->>S: Approve service provider/service
    S-->>P: Notification of approval
```

## Cross-Cutting Concerns

- **Authentication**: Supabase Auth with email/password, OTP, Google OAuth
- **Authorization**: Row-Level Security (RLS) policies on all tables
- **Real-time**: Supabase Realtime for live booking updates, chat, notifications
- **Storage**: Supabase Storage for service images, banners, service provider documents
- **Payments**: Chapa payment gateway with hosted checkout
- **Push Notifications**: Firebase Cloud Messaging (FCM) via mobile app
- **Localization**: English and Amharic (Flutter app via `flutter_localizations` + `intl`)

## Related

- [Architecture](./architecture.md) — Detailed system design
- [Tech Stack](./tech-stack.md) — All technologies and versions
- [Database Schema](./database-schema.md) — Entity-relationship overview
