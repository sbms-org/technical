---
icon: lucide/bar-chart-big
description: Seller reports — sales analytics and service performance.
---

# Reports

Source: `servicebook-web/src/pages/Reports/Reports.jsx`

## Tabs

| Tab | Component | Description |
|-----|-----------|-------------|
| Sales Report | `SalesReport` | Date-range sales with chart and summary |
| Service Performance | `ServicePerformance` | Top selling, low stock, most viewed |

## Service

Source: `servicebook-web/src/services/reports.js`

| Function | Description |
|----------|-------------|
| `getSalesReport({startDate, endDate})` | Sales totals, daily breakdown, chart data |
| `getServicePerformance({limit, sortBy})` | Service metrics (top/low/most viewed) |
| `getServiceAnalytics(id)` | Single service: revenue, trend, recent bookings |
| `exportReport(type, params)` | Export to CSV/PDF |

## Components

| Component | File | Description |
|-----------|------|-------------|
| `SalesReport` | `components/reports/SalesReport.jsx` | Date picker, chart, totals |
| `ServicePerformance` | `components/reports/ServicePerformance.jsx` | Service ranking tables |

## Related

- [Dashboard](./dashboard.md) — Overview KPIs
- [Admin: Reports](../../admin-web/features/reports.md) — Admin reporting
