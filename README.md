# Olist Sales Dashboard (Excel)

A sales analytics dashboard built in **Microsoft Excel 2007** using summary data from the Olist e-commerce dataset (Brazilian marketplace).

## Data source

Summary tables exported from the Olist **gold layer** (built earlier with a SQL Medallion pipeline: bronze → silver → gold):
monthly revenue (25 rows), category sales (73 rows), late delivery % by state (28 rows), review scores, payment counts.

## Workbook: `revenue.xlsx`

| Sheet | Contents |
|-------|----------|
| `Dashboard` | PivotTables, 3 charts, conditional formatting, KPI cards |
| `monthly_revenue` | Monthly source data + `month_name` / `year` helper columns |
| `data_category` | Category sales (sorted by revenue, highest first) |
| `late` | Late delivery % by state (worst first) |

## Features used

- **PivotTable** — revenue by month, year filter (2017)
- **Line chart** — monthly revenue trend 2017
- **Bar chart** — top categories by revenue
- **Bar chart** — worst states by late %
- **Conditional formatting** — color scale + data bars on late %, Top-10 rule
- **KPI cards** — total revenue and total orders
- **Formulas** — `SUM`, `TEXT`

## Key findings

- **2017 revenue grew ~8.6×** — Jan 138K → Nov 1.19M (peak), Dec 878K
- **Top category:** health & beauty — 1.44M revenue, 9,670 items
- **Late deliveries:** 8.1% overall; worst states **AL 23%**, MA 18.9%, PI 15.4% (North/Northeast pattern)
- **Reviews polarized:** most orders 4–5★; late orders skew toward 1★

## How to open

1. Download `revenue.xlsx`
2. Open in **Excel 2007 or newer**
3. Dashboard sheet = everything in one view

## Built

29–31 Dec 2026 as part of an Excel learning project. Companion work: SQL Medallion pipeline (`ecommerce-project`) and pandas analysis (`olist-analysis`).
