# excel-sales-retention-dashboard
# Retail Sales & Customer Retention Dashboard (Excel)

An end-to-end **No-Code/Low-Code Business Analytics** project built in **Microsoft Excel** using **Power Query**, **Excel Tables**, **Formulas**, **Pivot Tables**, and **Interactive Slicers** to simulate real-world office reporting.

## Dashboard Preview
![Dashboard Preview](dashboard_preview.png)

## Workflow & Structure
* **Raw Data Entry & Formatting:** Imported 20+ retail sales records (including duplicate orders, inconsistent casing in `Region`, and missing `Units_Sold`) and converted to an Excel Table.
* **Power Query Cleaning (`Clean_Data`):** Standardized `Region` casing (`colombo` -> `Colombo`), removed duplicate `order_id` rows, and imputed missing `Units_Sold` values.
* **KPI Engineering:** Calculated `Total_Revenue`, `Total_Profit`, `Profit_Margin`, and `Customer_Segment` (`New Customer (High Risk)` vs. `Loyal Customer`).
* **Pivot Analysis (`Pivot_Analysis`):** Built four summary tables covering regional revenue/profit, category revenue, monthly sales trends, and churn by tenure segment.
* **Interactive Dashboard (`Dashboard`):** Combined four Pivot Charts with `Region` and `Sales_Channel` Slicers connected via Report Connections.

## Key Business Insights
* **Top Region:** Colombo leads in both revenue and profit, followed by Kandy.
* **Category Leader:** Electronics drives the largest share of revenue.
* **Retention Risk:** Early-tenure customers (<= 6 months) show elevated churn risk, pointing to the need for structured onboarding and loyalty incentives.
