---
icon: lucide/bar-chart-4
description: Seller dashboard with KPI cards, revenue charts, and booking activity.
---

# Dashboard

Source: `servicebook-web/src/pages/Dashboard/Dashboard.jsx`

## Overview

Service Provider-level KPIs and analytics for the seller.

## KPIs

| Metric | Source |
|--------|--------|
| Total Services | `dashboardService.getStats()` |
| Total Bookings | `dashboardService.getStats()` |
| Total Revenue (ETB) | `dashboardService.getStats()` |
| Pending Booking Requests | `dashboardService.getStats()` |

Each KPI shows: current value, trend arrow, and percentage change.

## Charts

| Chart | Type | Data Source |
|-------|------|-------------|
| Revenue Overview | AreaChart + LineChart | Recent bookings |
| Sales by Category | PieChart | Booking items |
| Daily Sales Volume | BarChart | Daily totals |

## Components

| Component | File | Description |
|-----------|------|-------------|
| `StatsCards` | `components/dashboard/StatsCards.jsx` | KPI grid |
| `RevenueChart` | `components/dashboard/RevenueChart.jsx` | Revenue area chart |
| `SalesChart` | `components/dashboard/SalesChart.jsx` | Sales bar chart |
| `QuickActions` | `components/dashboard/QuickActions.jsx` | Common tasks |
| `RecentActivity` | `components/dashboard/RecentActivity.jsx` | Recent bookings |

## Data Flow

```jsx
useEffect(() => {
  dispatch(fetchDashboardStats());
  dispatch(fetchDashboardOverview());
}, [dispatch]);
```

## Related

- [Services](./services.md) — Inventory management
- [Bookings](./bookings.md) — Booking processing
- [Reports](./reports.md) — Detailed analytics
