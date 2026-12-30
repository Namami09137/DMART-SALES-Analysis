# DMart Sales Analysis (Excel Dashboard)

An interactive Microsoft Excel sales analysis project covering revenue, profitability, discounting, order volume, regional performance, payment modes, and monthly trends for DMart.

> **Verification Note:** This README is grounded in the provided dashboard screenshot (`Screenshot 2026-12-30 195527.png`) and the attached `Dmart_dataset.xlsx` file. Because raw cell-level formulas and sheet internals inside the workbook could not be directly parsed in this environment, only metrics and UI elements visible in the dashboard capture are cited below.

## Project Overview

This project presents an end-to-end retail sales summary designed for quick executive scanning and interactive filtering. The visual layer pairs five top-level KPI cards with five breakdown charts and slicer controls for region and product category.

## Objectives

- Consolidate retail sales performance into high-level KPIs (sales, profit, average discount, units sold, and orders).
- Compare revenue contribution across product categories, regions, cities, and payment methods.
- Track seasonality and month-over-month movement across a full 12-month cycle.
- Provide interactive filtering and sheet navigation (`DATA` and `PIVOT` controls) for exploratory analysis.

## Dataset Description

- **Source Attachment:** `Dmart_dataset.xlsx` (intended to back the `Raw Data` sheet in your multi-sheet workbook).
- **Dimensions Visible in Dashboard Filters & Charts:**
  - **Region:** East, North, South, West
  - **Category:** Clothing, Electronics, Grocery, Home Care, Personal Care
  - **Payment Mode:** Card, Cash, UPI
  - **Timeframe:** Monthly (Jan through Dec)
  - **Cities Shown:** Chennai, Delhi, Mumbai

## Tools and Techniques Used

- **Microsoft Excel**
- **Pivot Tables** (referenced via the project structure and `PIVOT` navigation button)
- **Slicers & Interactive Filtering** (`region` and `category` filter panels)
- **KPI Cards & Data Visualizations** (column charts, donut chart, trend line chart, and data labels)
- **Navigation Controls** (button layout for `DATA` and `PIVOT` views)

## Key Features

- **Executive KPI Strip:** At-a-glance cards for Total Sales, Total Profit, Avg Disc %, Units Sold, and Total Orders.
- **Interactive Slicers:** Filter views by `region` and `category`.
- **Multi-Dimensional Breakdowns:** Side-by-side comparison of category, regional, payment mode, city, and monthly sales performance.
- **Workbook Architecture (as described):** Designed around `Raw Data`, `Pivot Tables`, and `Dashboard` sheets.

## Dashboard Highlights

### Headline KPIs
- **Total Sales:** 29.39M
- **Total Profit:** 6.87M
- **Average Discount:** 25.04%
- **Units Sold:** 76.83K
- **Total Orders:** 15.35K

### Key Visual Takeaways
- **Category Revenue:** Electronics leads at `5.98M`, followed closely by Personal Care (`5.96M`), Home Care (`5.94M`), Grocery (`5.79M`), and Clothing (`5.73M`).
- **Regional Distribution:** North is highest at `7.61M`, followed by South (`7.35M`), West (`7.31M`), and East (`7.12M`).
- **Payment Modes:** Revenue is fairly balanced across Card (`9.83M`), Cash (`9.80M`), and UPI (`9.76M`).
- **Monthly Trend:** Peaks in January (`2.60M`) and July (`2.59M`), with a secondary lift in October (`2.55M`) and a low in April (`2.32M`).
- **Top Cities Shown:** Chennai (`1164.84K`) edges out Delhi (`1158.78K`) and Mumbai (`1158.16K`).

## How to Use This Project

1. Clone or download the repository containing `Dmart_dataset.xlsx` and your three-sheet Excel workbook (`Raw Data`, `Pivot Tables`, `Dashboard`).
2. Open the workbook in Microsoft Excel (enable editing/content if prompted).
3. Use the **region** and **category** slicers on the left panel to filter the KPIs and charts.
4. Use the **DATA** and **PIVOT** buttons (or bottom sheet tabs) to inspect the underlying records and summary tables.
5. If you update `Dmart_dataset.xlsx`, refresh all Pivot Tables (`Data` > `Refresh All`) before sharing updated screenshots.

## Suggested Repository Structure

```text
dmart-sales-analysis/
├── README.md
├── Dmart_dataset.xlsx
├── DMart_Sales_Dashboard.xlsx   # Workbook with Raw Data, Pivot Tables, and Dashboard sheets
└── assets/
    └── dashboard-preview.png
```
