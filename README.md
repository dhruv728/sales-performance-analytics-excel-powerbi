# 📊 Sales & Profit Performance Analytics (Excel to Power BI)

An end-to-end data analytics project demonstrating data extraction, data cleaning, advanced spreadsheet modeling, and interactive business intelligence dashboarding.

---

## 📸 Dashboard Preview

<img width="1305" height="729" alt="dashboard_overview (1)" src="https://github.com/user-attachments/assets/793ed7d9-ff21-43b9-a0a6-3828f31268bf" />

Ahmedabad city performance
<img width="1307" height="731" alt="dashboard_overview (2)" src="https://github.com/user-attachments/assets/87ebb418-cd88-45df-8116-896db71a0e1e" />


---

## 🚀 Project Overview

The objective was to transform messy, unformatted e-commerce transaction logs into structured business insights to track revenue trends, category profitability, and delivery status performance.

### 🛠️ Tech Stack & Skills
* **Microsoft Excel:** Data Cleaning (`TRIM`, `PROPER`), Duplicate Removal, Tables, Lookups (`XLOOKUP`, `VLOOKUP`), Multi-Condition Logic (`IFS`), Summary Metrics (`SUMIFS`, `COUNTIFS`), Pivot Tables & Slicers.
* **Power Query:** Applied ETL transformations, removed unwanted metadata rows, promoted column headers, and data type casting.
* **Power BI & DAX:** Star-schema preparation, calculated business metrics (`SUM`, `DIVIDE`, Profit Margins), interactive visualization layout (Line, Bar, Donut, KPI Cards, Cross-Filtering Slicers).

---

## 📂 Project Architecture & Workflow

1. **Data Cleaning & Standardization (Excel):**
   * Cleaned messy strings (casing & leading/trailing whitespace) using `=PROPER(TRIM())`.
   * Normalized transaction IDs by eliminating duplicates via `Data > Remove Duplicates`.
   * Enriched base transactions with product and customer master dimensions using dynamic `XLOOKUP` functions.
   * Calculated financial metrics: `Total Revenue`, `Total Cost`, `Net Profit`, and `Profit Margin %`.

2. **Exploratory Aggregation (Pivot Tables):**
   * Built interactive multi-dimensional Pivot Tables comparing sales performance by category and order fulfillment status.

3. **ETL & Data Modeling (Power Query & DAX):**
   * Handled headers and table cleaning using Power Query Editor.
   * Created key DAX measures:
     ```dax
     Total Revenue = SUM(Messy_Raw_Data[Total_Revenue])
     Total Profit = SUM(Messy_Raw_Data[Net_Profit])
     Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)
     ```

4. **Executive Dashboarding:**
   * Designed KPI cards displaying top-level business figures.
   * Created trend analysis across order dates and regional delivery breakdown.
   * Added dynamic categorical and geographical slicers.

---

## 📈 Key Insights
* **Top Revenue Driver:** Furniture and Electronics generated the largest share of total revenue.
* **Order Fulfillment:** Delivered orders maintained strong margin contribution, with low cancellation rates.
* **Regional Distribution:** Highest volume concentration identified across key Gujarat hubs (Ahmedabad, Surat, Vadodara, Rajkot).
