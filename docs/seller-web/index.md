---
icon: lucide/store
description: Complete documentation for the ServiceBook Seller Web App — service provider operations dashboard.
---

# Seller Web App

> **Legacy revision-1 page.** This page describes the earlier pharmacy/e-commerce baseline. For the current product model see [Revision 2 Overview](../overview/revision-2.md); the client rebuild status is summarised there.

The **ServiceBook Seller Web App** is a React SPA for service provider owners to manage their store, services, bookings, promotions, featured services, and subscriptions.

Source: `servicebook-web/`

## App Identity

| Property | Value |
|----------|-------|
| Name | ServiceBook |
| Version | 1.1.0 |
| Stack | React 18 + Vite + MUI 5 + Redux Toolkit + Supabase |
| Port | 5173 (dev) |

## Feature Overview

| Feature | Route | Description |
|---------|-------|-------------|
| [Dashboard](./features/dashboard.md) | `/` | KPI cards, charts, recent bookings |
| [Services](./features/services.md) | `/services` | Service CRUD, inventory |
| [Bookings](./features/bookings.md) | `/bookings` | Incoming booking management |
| [Payments](./features/payments.md) | `/payments` | Payouts, transaction history |
| [Promotions & Offers](./features/promotions-offers.md) | `/promotions` | View promos, create offers, manage offers |
| [Settings](./features/settings.md) | `/settings` | Store profile, payment info, preferences |
| [Featured Services](./features/featured-services.md) | `/featured-services` | Boost services with Chapa payment |
| [Subscriptions](./features/subscriptions.md) | `/subscription` | Subscription plans and management |
| [Reports](./features/reports.md) | `/reports` | Sales and service performance |

## Sections

| Section | Description |
|---------|-------------|
| [Getting Started](./getting-started.md) | Setup, env vars, run |
| [Architecture](./architecture.md) | Code structure |
| [Features](./features/) | All feature documentation |
| [Services](./services.md) | Service layer reference |

## Source Code

Source: `servicebook-web/src/`
