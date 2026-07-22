# Sales-and-Financial-MIS-Dashboard
# 📊 Sales & Financial Performance Dashboard
### Excel + Power BI | Microsoft Financial Sample Dataset

---

## 📌 Project Overview

This project simulates a real-world **MIS (Management Information System) reporting workflow** used by finance and business teams. Starting from raw data cleaning in Excel, through pivot analysis, to a 3-page interactive Power BI dashboard — this project covers the full data analytics pipeline.

**Tools Used:** Microsoft Excel | Power BI Desktop  
**Dataset:** Microsoft Financial Sample Dataset (700 rows, 16 columns)  
**Domain:** Sales & Financial Analytics  

---

## 🎯 Business Questions Answered

- Which country generates the highest revenue and profit?
- Which product is the most profitable?
- How do monthly sales trend across 16 months?
- Which customer segment drives the most revenue?
- Does offering higher discounts lead to better profitability?
- How does 2013 performance compare to 2014?

---

## 🗂️ Project Structure

```
📁 Sales-Financial-MIS-Dashboard/
│
├── 📄 Financial_Sample_Raw_Messy.xlsx     # Raw dataset with data quality issues
├── 📄 Financial_Sample_Cleaned.xlsx       # Cleaned dataset + MIS Summary + Pivots + Dashboard
├── 📄 Sales_Financial_MIS_Dashboard.pbix  # Power BI Dashboard (3 pages)
└── 📄 README.md
```

---

## 🧹 Data Cleaning (Excel)

The raw dataset was intentionally made messy to simulate real-world data quality issues. The following issues were identified and resolved:

| Issue | Action Taken |
|---|---|
| 15 duplicate rows | Removed using Excel's Remove Duplicates |
| Blank values in Segment, Country, Product | Deleted rows — critical fields cannot be imputed |
| Blank Discount Band values | Filled with `None` (0 discount = no band) |
| Blank Profit values | Calculated using `Sales - COGS` formula |
| Inconsistent text casing (germany, FRANCE) | Standardized using `=PROPER()` formula |
| Negative Units Sold (-999, -500) | Removed — impossible values |
| Negative Gross Sales values | Removed — invalid entries |
| Invalid Year values (2099, 1900, 9999) | Removed — out of range |
| Decimal Units Sold (2521.5) | Rounded using `=ROUND()` formula |
| Inconsistent Date formats | Standardized to uniform date format |

**Final clean dataset: 675 rows**

---

## 📋 Excel Workbook Structure

### Sheet 1 — Cleaned Data
Raw cleaned dataset with all 16 columns ready for analysis.

### Sheet 2 — MIS Summary
Monthly P&L style summary table built using `SUMIFS` formulas covering 16 months (Sep 2013 — Dec 2014):

| Column | Formula Used |
|---|---|
| Gross Sales | `SUMIFS` by Month + Year |
| Discounts | `SUMIFS` by Month + Year |
| Net Sales | `SUMIFS` by Month + Year |
| COGS | `SUMIFS` by Month + Year |
| Profit | `SUMIFS` by Month + Year |
| Profit Margin % | `= Profit / Net Sales` |
| MoM Sales Change % | `= (This Month - Last Month) / Last Month` |

Conditional formatting applied:
- 🟢 Green = High profit margin / Positive MoM growth
- 🔴 Red = Low profit margin / Negative MoM growth

### Sheet 3 — Pivot Analysis
4 Pivot Tables analyzing performance across dimensions:

1. **Sales & Profit by Country**
2. **Sales & Profit by Segment**
3. **Sales & Profit by Product**
4. **Sales & Profit by Discount Band**

### Sheet 4 — Excel Dashboard
- 4 KPI boxes: Total Sales, Total Profit, Best Country, Best Product
- Line chart: Monthly Net Sales Trend
- Bar chart: Sales by Country
- Column chart: Sales & Profit by Product

---

## 📊 Power BI Dashboard (3 Pages)

### Page 1 — Executive Summary
- KPI Cards: Total Sales, Total Profit, Total Units Sold, Total Gross Sales
- Line chart: Monthly Sales Trend (Jan–Dec)
- Bar chart: Sales by Country
- Donut chart: Sales by Segment
- Slicers: Filter by Year and Country

### Page 2 — MIS Report
- Matrix table: Month vs Year — Sales & Profit comparison (2013 vs 2014)
- Line chart: Monthly Profit Trend
- Bar chart: Gross Sales vs Net Sales by Month
- Slicers: Filter by Year and Country

### Page 3 — Product & Profitability Analysis
- Scatter plot: Sales vs Profit by Product
- Treemap: Revenue contribution by Segment
- Bar chart: Sales ranking by Product
- Slicers: Filter by Year and Country

---

## 💡 Key Business Insights

1. **Canada is the top performing country** — highest sales (44M) and profit (6.4M) across all markets
2. **Paseo is the best selling product** — 32M in sales, leading all 6 products
3. **Government segment dominates revenue** — contributing 42% of total sales (50M)
4. **Enterprise segment has negative profit (-580K)** despite 18M in sales — pricing strategy issue
5. **High discounts hurt profitability** — Low discount band generates better profit (5.9M) than High discount band (3.3M) despite similar sales volumes
6. **October and December are peak months** — consistent sales spikes across both years
7. **November shows consistent dip** — MoM drop of -55.7% in 2014, suggesting seasonal demand drop

---

## 🛠️ Skills Demonstrated

- Data cleaning and quality issue resolution in Excel
- SUMIFS, PROPER, ROUND, INDEX-MATCH formulas
- MIS report building with MoM trend analysis
- Pivot table analysis across multiple dimensions
- Conditional formatting for visual MIS reporting
- Power BI dashboard design with slicers
- Business insight generation and storytelling

---

## 👩‍💼 About

**Mehwish Nisha Khan**  
Data Analyst | BBA in Accountancy, Taxation & Auditing  
[GitHub](https://github.com/mehwishkhn-tech) | mehwishkhn115@gmail.com
