# Task 7 – Sales Summary Using Python and SQLite

## Objective
Connect Python to a SQLite database, run an SQL query to calculate total quantity sold
and total revenue per product, and visualize the results using a bar chart.

## Tools Used
- Python
- SQLite (`sales_data.db`)
- Pandas
- Matplotlib

## SQL Query Used
```sql
SELECT 
    product, 
    SUM(quantity) AS total_quantity,
    SUM(quantity * price) AS total_revenue
FROM sales
GROUP BY product
ORDER BY total_revenue DESC;
