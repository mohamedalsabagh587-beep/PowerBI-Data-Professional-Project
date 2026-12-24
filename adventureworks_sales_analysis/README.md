# AdventureWorks2022 Sales, Pricing & Discount Analysis

An end-to-end data analytics project built with **SQL Server (T-SQL)** and **Power BI Desktop** using the `AdventureWorks2022` sample database (`Sales.SalesOrderDetail` and `Production.Product`).

## Business Questions Answered
1. **Top Products by Revenue:** Which specific products generate the highest total sales (`LineTotal`)?
   - **Finding:** `Mountain-200 Black, 38` leads at **$4.40M**, followed by `Mountain-200 Black, 42` (**$4.01M**) and `Mountain-200 Silver, 38` (**$3.69M**), with `Mountain-200` variants holding the top 6 spots.
2. **Color & Pricing Performance:** How do product colors and unit margins (`ListPrice` vs. `StandardCost`) compare across total sales?
   - **Finding:** **Black** leads overall revenue (**$38M**), followed by **Red** (**$22M**), **Silver** (**$20M**), **Yellow** (**$19M**), and **Blue** (**$10M**), while **Silver** hits the highest average unit margin peak.
3. **Discount Effectiveness:** Do discounted items drive higher average order quantities than non-discounted items?
   - **Finding:** Discounted line items average **10.3 units**, compared to **2.0 units** for non-discounted line items.

## SQL Tables Created (`AdventureWorks2022`)
- `dbo.top_10_products_by_sales`
- `dbo.product_color_margin`
- `dbo.discount_impact`

## Dashboard Preview
![AdventureWorks2022 Sales Dashboard](dashboard_preview.png)
