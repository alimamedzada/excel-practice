# Superstore Sales Performance Dashboard (Excel)

An interactive sales performance dashboard built in Microsoft Excel on U.S. Superstore retail data (2014–2017). The project covers data cleaning, Pivot Table modeling, interactive filtering with slicers, and formula-based KPI reporting.

## Dashboard Preview

![Superstore Sales Dashboard](images/dashboard_preview.png)

## Dataset & Data Cleaning (`sprstore`)

- **Raw records:** 9,724 rows
- **Cleaned records:** 9,366 valid sales line items across **4,799 unique orders**
- **Cleaning steps performed:**
  - Removed 358 invalid records with zero sales/quantity (including 88 rows with missing location and product fields)
  - Repaired decimal-shifted `Profit` values and replaced broken text-cleaning formulas with clean numeric values
  - Standardized `CustomerID` casing, `CustomerName` capitalization, and cleaned extra quotes/whitespace in `ProductName`
  - Added `OrderDateMonth` (`Jan`–`Dec`), `OrderDateYear`, and a `UniqueOrder` flag to calculate distinct order counts dynamically in Pivot Tables

## Workbook Structure

| Sheet | Description |
| :--- | :--- |
| `REPORT` | Main interactive dashboard with 4 dynamic KPI cards (`GETPIVOTDATA`), 7 PivotCharts, 3 connected slicers (`Year`, `Region`, `Segment`), and a regional KPI summary table (`SUMIFS`, `COUNTIFS`, `AVERAGEIFS`). |
| `PivotTables` | Calculation engine containing 11 Pivot Tables built on a single shared Pivot Cache. |
| `sprstore` | Cleaned transactional dataset (2014–2017, 24 columns). |

## Key Findings (2014–2017)

- **Overall Performance:** **$2.50M** in total sales, **$259.5K** in total profit (**10.4%** profit margin), **35,501** units sold across **4,799** unique orders.
- **Regional Breakdown:** **West** leads revenue at **$755.3K (30.2%)**, followed closely by **East** at **$737.7K (29.5%)**, which also achieves the highest margin (**12.3%**). **South** trails in both sales (**$426.3K**) and margin (**7.1%**).
- **Category Profitability:** **Office Supplies** generates **40.9%** of revenue (**$1.02M**, **14.5%** margin) and **Technology** generates **30.0%** (**$749.3K**, **12.9%** margin). **Furniture** accounts for **29.1%** of sales (**$728.3K**) but only a **2.0%** margin, largely pulled down by **Tables** (**-$14.1K** net loss).
- **Customer & Shipping Mix:** **Consumer** represents **49.9%** of total sales (**$1.25M**), and **Standard Class** accounts for **59.3%** of revenue (**$1.48M**).
- **Geography & Seasonality:** The top 10 states generate **70.5%** of total sales, led by **California ($477.3K)** and **New York ($317.7K)**. Revenue is strongly seasonal, peaking in Q4 with **November ($387.2K)** as the highest month and **February ($63.8K)** as the lowest.

## How to Use

1. Download `Superstore_Sales_Dashboard.xlsx` and open it in Microsoft Excel (2016 or later recommended).
2. Navigate to the `REPORT` sheet.
3. Use the **Year**, **Region**, and **Segment** slicers on the right panel to filter all KPI cards and charts dynamically.

## Tools & Features Used

- Microsoft Excel (Pivot Tables, PivotCharts, Slicers)
- Formulas: `GETPIVOTDATA`, `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `IFERROR`, `TEXT`, `YEAR`
