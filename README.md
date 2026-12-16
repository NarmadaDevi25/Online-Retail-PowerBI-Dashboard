# Online Retail Analytics — Power BI Dashboard

An end-to-end **Power BI** data analysis and visualization project built on the **Online Retail** transactional dataset. This repository contains four Power BI reports alongside the data-cleaning rules and DAX formulas used to analyze 2011 revenue trends, country-level demand, and top customer performance.

## Repository Contents

- **`01_Monthly_Revenue_Trend_2011.pbix`** — Monthly revenue performance and seasonality analysis across 2011
- **`02_Top_10_Countries_Revenue_Quantity.pbix`** — Comparison of the top 10 countries by total revenue and quantity sold
- **`03_Top_10_Customers_By_Revenue.pbix`** — Customer-level revenue ranking highlighting top buyers
- **`04_Global_Demand_By_Country.pbix`** — Geographic distribution of global product demand across countries
- **`Filters.txt`** — Power Query and report-level data-cleaning filter rules
- **`dax_formulas.dax`** — DAX calculated column (`Revenue`) and core KPI measures
- **`.gitignore`** — Excludes temporary Power BI backup and cache files

## Data Cleaning & Filters (`Filters.txt`)

Before modeling and visualization, invalid and pre-2011 transactions are excluded:

1. **`[Quantity] > 0`** — Removes cancelled orders and product returns
2. **`InvoiceDate > 1/1/2011`** — Focuses the analysis on 2011 sales transactions
3. **`[UnitPrice] > 0`** — Excludes zero-priced or promotional adjustment entries

## DAX Calculations (`dax_formulas.dax`)

### Calculated Column
```dax
Revenue = 'Online Retail'[Quantity] * 'Online Retail'[UnitPrice]

Total Revenue = SUM('Online Retail'[Revenue])
Total Orders = DISTINCTCOUNT('Online Retail'[InvoiceNo])
Total Customers = DISTINCTCOUNT('Online Retail'[CustomerID])
Total Quantity Sold = SUM('Online Retail'[Quantity])
Average Order Value = DIVIDE([Total Revenue], [Total Orders], 0)
```
### 1. Monthly Revenue Trend (2011)
<img width="506" height="323" alt="1_monthly_sales" src="https://github.com/user-attachments/assets/db167370-c91a-4a25-940b-49e6d6d1df0a" />

### 2. Top 10 Countries by Revenue & Quantity!
<img width="514" height="313" alt="2_top10_revenue-quanttity" src="https://github.com/user-attachments/assets/5676bcb6-0b41-4f69-a787-0ae0880546c7" />


### 3. Top 10 Customers by Revenue
<img width="506" height="295" alt="3_top10_cust-revenue" src="https://github.com/user-attachments/assets/19ea1062-afa5-48ad-9f42-c2b26ddca948" />

### 4. Global Demand by Country
<img width="457" height="308" alt="4-2_global_demand" src="https://github.com/user-attachments/assets/32b446c0-bfc9-4161-880a-e2f1faf40cbc" />


<img width="422" height="286" alt="4-1_global-demand" src="https://github.com/user-attachments/assets/9ad51f78-da04-41e7-8f3c-1541a7755348" />

