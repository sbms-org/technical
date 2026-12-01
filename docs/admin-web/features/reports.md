---
icon: lucide/bar-chart-big
description: Reporting — sales reports, service performance, and seller performance analytics.
---

# Reports

Source: `servicebook-admin/src/pages/Reports/Reports.jsx`

## Tabs

| Tab | Component | Description |
|-----|-----------|-------------|
| Sales Report | `SalesReport` | Date-range sales with charts and totals |
| Service Performance | `ServicePerformance` | Top selling, low stock, most viewed |
| Seller Performance | `SellerPerformance` | Top sellers, ratings, commissions |

## Service

Source: `servicebook-admin/src/services/reports.js`

| Function | Description |
|----------|-------------|
| `getSalesReport({startDate, endDate})` | Revenue totals, daily breakdown, chart data |
| `getServicePerformance({limit, sortBy})` | Top/low/most-viewed services |
| `getServiceAnalytics(id)` | Single service: revenue, trend, recent bookings |
| `getSellerPerformance()` | Seller rankings, ratings, global stats |
| `exportReport(type, params)` | Delegate to specific reporter |

## Components

| Component | File | Description |
|-----------|------|-------------|
| `SalesReport` | `components/reports/SalesReport.jsx` | Date picker, chart, summary table |
| `ServicePerformance` | `components/reports/ServicePerformance.jsx` | Top/Low service tables |
| `SellerPerformance` | `components/reports/SellerPerformance.jsx` | Seller ranking table |

## Export

Reports support CSV and PDF export via `ExportButtons`:

- `xlsx` package for spreadsheet export
- `jspdf` + `jspdf-autotable` for PDF export

## Related

- [Dashboard](./dashboard.md) — Overview KPIs
