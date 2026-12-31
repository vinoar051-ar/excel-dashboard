# Olist Sales Dashboard (Excel)

A sales analytics dashboard built in **Microsoft Excel 2007** using summary data from the Olist e-commerce dataset (Brazilian marketplace).

## Data source

Summary CSVs exported from the Olist **gold layer** (built earlier with a SQL Medallion pipeline: bronze → silver → gold).

| File | Rows | Purpose |
|------|------|---------|
| `monthly_revenue.csv` | 25 | Orders, revenue, avg review score by month |
| `category_sales.csv` | 73 | Revenue, items, avg price by product category |
| `late_by_state.csv` | 28 | Orders, late deliveries, late % by state |
| `review_scores.csv` | 5 | Order count per review score (1–5) |
| `payment_count.csv` | 20 | Orders by number of payment installments |

## Workbook: `revenue.xlsx`

| Sheet | Contents |
|-------|----------|
| `Dashboard` | PivotTables, 3 charts, conditional formatting, KPI cards |
| `monthly_revenue` | Monthly source data + `month_name` / `year` helper formulas |
| `data_category` | Category sales (sorted revenue descending) |
| `late` | Late delivery % by state (worst first) |

## Features used

- **PivotTable** — revenue by month, year filter (2017)
- **Line chart** — monthly revenue trend 2017
- **Bar chart** — top categories by revenue
- **Bar chart** — worst states by late %
- **Conditional formatting** — color scale + data bars on late %, Top-10 rule
- **KPI cards** — `=SUM()` total revenue / total orders
- **Formulas** — `SUM`, `SUMIF`, `TEXT`, `DATEVALUE`, `RANK`, `SUBSTITUTE`

## Key findings

- **2017 revenue grew ~8.6×** — Jan ₹138K → Nov ₹1.19M (peak), Dec ₹878K
- **Top category:** health & beauty — 1.44M revenue, 9,670 items
- **Late deliveries:** 8.1% overall; worst states **AL 23%**, MA 18.9%, PI 15.4% (North/Northeast pattern)
- **Reviews polarized:** most orders 4–5★; late orders skew toward 1★

## How to open

1. Download `revenue.xlsx`
2. Open in **Excel 2007 or newer** (row limit: use modern Excel for full data)
3. Dashboard sheet = everything in one view

## Built

29–31 Dec 2026 as part of an Excel learning project. Companion work: SQL Medallion pipeline (`ecommerce-project`) and pandas analysis (`olist-analysis`).
