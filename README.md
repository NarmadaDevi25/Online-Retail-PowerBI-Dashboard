# Online Retail Analytics — Power BI Dashboard

End-to-end Power BI dashboard analyzing Online Retail sales trends, quantities, customers, and revenue.

## Filters & Calculated Column
- `[Quantity] > 0`
- `InvoiceDate > 1/1/2011`
- `[UnitPrice] > 0`
- `Revenue = 'Online Retail'[Quantity] * 'Online Retail'[UnitPrice]`

## Files Included
- `*.pbix` — Power BI report and data model
- `Filters.txt` — Data filter conditions and revenue calculation
- `dax_formulas.dax` — DAX calculated column and KPI measures
- `.gitignore` — Excludes temporary Power BI backup/cache files
![Uploading 1_monthly_sales.png…]()
