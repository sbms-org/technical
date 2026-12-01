---
icon: lucide/bar-chart-4
description: Admin dashboard with KPI cards, revenue charts, and recent activity.
---

# Dashboard

Source: `servicebook-admin/src/pages/Dashboard/Dashboard.jsx`

## Overview

The dashboard provides a high-level view of platform metrics with real-time data.

## KPIs

| Metric | Source |
|--------|--------|
| Total Users | `dashboardService.getStats()` |
| Total Sellers (Service Providers) | `dashboardService.getStats()` |
| Total Services | `dashboardService.getStats()` |
| Pending Booking Requests | `dashboardService.getStats()` |
| Revenue Overview | `dashboardService.getStats()` |

Each KPI card shows: current value, trend arrow (up/down), and percentage change.

## Charts

| Chart | Type | Data Source |
|-------|------|-------------|
| Revenue Overview | AreaChart | Latest bookings |
| Sales by Category | PieChart | Booking items by category |
| Daily Sales Volume | BarChart | Booking totals by day |

## Components

| Component | File | Description |
|-----------|------|-------------|
| `StatsCards` | `components/dashboard/StatsCards.jsx` | KPI metric grid |
| `RevenueChart` | `components/dashboard/RevenueChart.jsx` | Revenue area chart |
| `SalesChart` | `components/dashboard/SalesChart.jsx` | Daily sales bar chart |
| `QuickActions` | `components/dashboard/QuickActions.jsx` | Common action shortcuts |
| `RecentActivity` | `components/dashboard/RecentActivity.jsx` | Recent bookings list |

## Data Flow

```jsx
// Dashboard.jsx
useEffect(() => {
  dispatch(fetchDashboardStats());
  dispatch(fetchDashboardOverview());
}, [dispatch]);

const { stats, overview, loading } = useSelector(state => state.dashboard);
```

## Related

- [Reports](../features/reports.md) — Detailed reporting
