# Northwind Sales Analysis (SQL)

## Objective
Analyse Northwind's order data to find what drives revenue, which customers
matter most and how reliably orders are shipped.

## Tools Used
- Microsoft SQL Server (SSMS)
- Northwind Sample Database

## Business Questions
1. How has revenue changed by month and year?
2. Who are the top customers and how much do they contribute?
3. Which customers have never ordered?
4. Which shipping partner has the fewest late shipments?
5. Which countries bring in the most revenue?

## Key Findings
- April 1998 was the highest revenue month, at about 123,799
- The top 5 customers contribute 33.2% of net revenue, one third of the total
- 2 customers have never placed an order
- Federal Shipping has the lowest late-shipment rate, at 3.6%
- USA (19.4%) and Germany (18.2%) together contribute 37.6% of revenue

## Recommendations
- Retain the top 5 customers with loyalty benefits and regular follow-ups
- Grow sales among other customers to reduce dependence on a few
- Send a first-order offer to the customers who have never ordered
- Consider Federal Shipping for time-sensitive orders, after comparing costs
- Protect the USA and German markets while testing growth in other countries

## SQL Skills Used
- Joins (INNER, LEFT)
- Aggregations and GROUP BY
- TOP and date functions
- CASE expressions
- Common Table Expressions (CTEs)
- Window functions (ROW_NUMBER, SUM OVER)

## Notes
- Net revenue is calculated after discounts
- The data covers only part of 1996 and 1998, so yearly totals
  are not directly comparable

## Files
- `SQL_Ecommerce_Project.sql`: SQL queries used for the analysis

## Author
Preksha
