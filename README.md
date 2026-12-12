# North American Sales and Customer Analytics Dashboard

Two Tableau dashboards that give sales leaders one view of regional performance, category trends, customer profitability and late shipments across four North American regions.

![Sales dashboard](Dashboards/Dashboard.png)

**Tools:** Tableau, Excel, Python (for checking totals)

[View the report](https://cameron-batts.github.io/tableau_sales_dashboard.html) · [PDF export](Reports/Tableau_Sales_Dashboard.pdf) · [Workbooks](Workbooks)

## Questions it answers

- Which regions and categories drive sales and profit?
- How have category sales moved from 2022 to 2025?
- Which customers are the most and least profitable?
- Which products ship later than the delivery target?

## Findings

- **$2.33M in sales and $292K in profit** across 10,194 line items, 5,111 orders and 804 customers (12.6% profit margin).
- **West leads** with $740K in sales, followed by East at $692K.
- **Technology** brought in $272K in 2025.

## What's in the dashboards

- **Sales and customer analytics:** a geographic sales map, category trend lines for 2022 to 2025, customer-level sales and profit, regional drill-downs for West, Central, South and East, and a product shipping tracker that flags items past their delivery target.
- **Executive sales metrics:** a one-page KPI view of customers, orders, sales and profit ratio.

![Executive dashboard](Dashboards/SS%20Dashboard.png)

## Notes

- The data is a practice sales dataset (`Data/2026-Tableau-Hands-On.xlsx`). The executive dashboard is built on Tableau's Sample Superstore data, so its totals differ from the sales dashboard.
- `Analysis/verify_sales.py` recomputes the regional and yearly totals from the spreadsheet (`pip install -r requirements.txt`).

## Files

- [Sales and customer analytics workbook](Workbooks/Sales-Customer-Analytics.twbx)
- [Executive sales metrics workbook](Workbooks/Executive-Sales-Metrics.twbx)
- [Executive dashboard PDF](Reports/SS%20Dashboard.pdf)
- [Workbook notes](Reports/workbook_review.md)

**Author:** Cameron Batts · [Portfolio](https://cameron-batts.github.io)
