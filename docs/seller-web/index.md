---
icon: lucide/store
description: Complete documentation for the PharmaNet Seller Web App — pharmacy operations dashboard.
---

# Seller Web App

The **PharmaNet Seller Web App** is a React SPA for pharmacy owners to manage their store, products, orders, promotions, featured products, and subscriptions.

Source: `pharmanet-web/`

## App Identity

| Property | Value |
|----------|-------|
| Name | PharmaNet |
| Version | 1.1.0 |
| Stack | React 18 + Vite + MUI 5 + Redux Toolkit + Supabase |
| Port | 5173 (dev) |

## Feature Overview

| Feature | Route | Description |
|---------|-------|-------------|
| [Dashboard](./features/dashboard.md) | `/` | KPI cards, charts, recent orders |
| [Products](./features/products.md) | `/products` | Medication CRUD, inventory |
| [Orders](./features/orders.md) | `/orders` | Incoming order management |
| [Payments](./features/payments.md) | `/payments` | Payouts, transaction history |
| [Promotions & Offers](./features/promotions-offers.md) | `/promotions` | View promos, create offers, manage offers |
| [Settings](./features/settings.md) | `/settings` | Store profile, payment info, preferences |
| [Featured Products](./features/featured-products.md) | `/featured-products` | Boost products with Chapa payment |
| [Subscriptions](./features/subscriptions.md) | `/subscription` | Subscription plans and management |
| [Reports](./features/reports.md) | `/reports` | Sales and product performance |

## Sections

| Section | Description |
|---------|-------------|
| [Getting Started](./getting-started.md) | Setup, env vars, run |
| [Architecture](./architecture.md) | Code structure |
| [Features](./features/) | All feature documentation |
| [Services](./services.md) | Service layer reference |

## Source Code

Source: `pharmanet-web/src/`
