# Advanced Data Analytics Project (SQL)

![SQL Server](https://img.shields.io/badge/SQL-Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Status](https://img.shields.io/badge/status-completed-brightgreen)
![Made with](https://img.shields.io/badge/made%20with-SSMS-blue)

Advanced SQL analysis on a sales data warehouse: time-series trends, cumulative metrics, year-over-year performance, part-to-whole, segmentation, and reusable customer and product report views.

## Objectives
- Track sales trends and growth over time
- Calculate running totals and moving averages
- Benchmark products against their average and previous year
- Find which categories drive overall sales
- Segment customers and products into meaningful groups
- Build reusable report views for BI tools

## Tech Stack
SQL Server | SSMS | GitHub

## Analysis Workflow
| Step | Script | Techniques |
|------|--------|-----------|
| Change over time | `07_change_over_time_analysis.sql` | `DATETRUNC`, `FORMAT`, `GROUP BY` |
| Cumulative analysis | `08_cumulative_analysis.sql` | `SUM() OVER`, `AVG() OVER` |
| Performance analysis | `09_performance_analysis.sql` | `LAG`, `CASE`, CTEs |
| Part-to-whole | `10_part_to_whole_analysis.sql` | `SUM() OVER ()`, `ROUND` |
| Data segmentation | `11_data_segmentation.sql` | `CASE`, `GROUP BY` |
| Customer report | `12_report_customers.sql` | Views, CTEs, KPIs |
| Product report | `13_report_products.sql` | Views, CTEs, KPIs |

## Business Questions Answered
| Question | Script |
|---|---|
| How do sales, customers and quantity change month by month? | `07` |
| What is the running total of sales within each year? | `08` |
| Is each product above or below its average, and up or down vs last year? | `09` |
| Which categories contribute the most to total sales? | `10` |
| How many customers are VIP, Regular or New? | `11` |
| What are each customer's and product's key KPIs? | `12`, `13` |

## Main Queries Used

<details>
<summary>1. Change over time</summary>

```sql
SELECT
    DATETRUNC(month, order_date) AS order_date,
    SUM(sales_amount)            AS total_sales,
    COUNT(DISTINCT customer_key) AS total_customers,
    SUM(quantity)                AS total_quantity
FROM gold.fact_sales
WHERE order_date IS NOT NULL
GROUP BY DATETRUNC(month, order_date)
ORDER BY DATETRUNC(month, order_date);
```
</details>

<details>
<summary>2. Cumulative analysis (running total per year)</summary>

```sql
SELECT
    order_date,
    total_sales,
    SUM(total_sales) OVER (PARTITION BY YEAR(order_date) ORDER BY order_date) AS running_total_sales
FROM (
    SELECT
        DATETRUNC(month, order_date) AS order_date,
        SUM(sales_amount)            AS total_sales
    FROM gold.fact_sales
    WHERE order_date IS NOT NULL
    GROUP BY DATETRUNC(month, order_date)
) t;
```
</details>

<details>
<summary>3. Performance analysis (year-over-year)</summary>

```sql
WITH yearly_product_sales AS (
    SELECT
        YEAR(f.order_date)  AS order_year,
        p.product_name,
        SUM(f.sales_amount) AS current_sales
    FROM gold.fact_sales f
    LEFT JOIN gold.dim_products p ON f.product_key = p.product_key
    WHERE f.order_date IS NOT NULL
    GROUP BY YEAR(f.order_date), p.product_name
)
SELECT
    order_year,
    product_name,
    current_sales,
    AVG(current_sales) OVER (PARTITION BY product_name) AS avg_sales,
    LAG(current_sales) OVER (PARTITION BY product_name ORDER BY order_year) AS py_sales
FROM yearly_product_sales
ORDER BY product_name, order_year;
```
</details>

<details>
<summary>4. Part-to-whole (category contribution)</summary>

```sql
WITH category_sales AS (
    SELECT p.category, SUM(f.sales_amount) AS total_sales
    FROM gold.fact_sales f
    LEFT JOIN gold.dim_products p ON p.product_key = f.product_key
    GROUP BY p.category
)
SELECT
    category,
    total_sales,
    SUM(total_sales) OVER () AS overall_sales,
    ROUND((CAST(total_sales AS FLOAT) / SUM(total_sales) OVER ()) * 100, 2) AS percentage_of_total
FROM category_sales
ORDER BY total_sales DESC;
```
</details>

<details>
<summary>5. Customer segmentation (VIP / Regular / New)</summary>

```sql
WITH customer_spending AS (
    SELECT
        c.customer_key,
        SUM(f.sales_amount) AS total_spending,
        DATEDIFF(month, MIN(order_date), MAX(order_date)) AS lifespan
    FROM gold.fact_sales f
    LEFT JOIN gold.dim_customers c ON f.customer_key = c.customer_key
    GROUP BY c.customer_key
)
SELECT customer_segment, COUNT(customer_key) AS total_customers
FROM (
    SELECT
        customer_key,
        CASE
            WHEN lifespan >= 12 AND total_spending > 5000 THEN 'VIP'
            WHEN lifespan >= 12 AND total_spending <= 5000 THEN 'Regular'
            ELSE 'New'
        END AS customer_segment
    FROM customer_spending
) AS segmented_customers
GROUP BY customer_segment
ORDER BY total_customers DESC;
```
</details>

## Report Views
| View | Contents |
|---|---|
| `gold.report_customers` | Age group, segment, recency, total orders and sales, average order value, average monthly spend |
| `gold.report_products` | Product segment (High / Mid / Low performer), recency, total sales, average order revenue, average monthly revenue |

Both views can be connected directly to Power BI or Excel.

## Key Insights

### 1. Category Contribution
![Category share](docs/category_share.png)
> 🥇 <Bikes contribute 96.46% of total sales>

### 2. Customer Segments
![Customer segments](docs/customer_segments.png)
> 👥 <one line, e.g. X VIP, Y Regular, Z New customers>
## How to Run
1. Clone the repo
2. Update the CSV paths in `scripts/00_init_database.sql` and run it
3. Run the scripts in numbered order (07 to 13)

## Credits
Based on the Data With Baraa SQL bootcamp project by Baraa Khatib Salkini.

## About Me
**Sravan** | Aspiring Data Analyst
[LinkedIn](https://linkedin.com/in/sravana-satya-kumar-katta-29b262239)
