# Retail Sales Analysis (SQL, MySQL)

Exploratory and business analysis of 2,000 retail transactions (Jan 2022 to Dec 2023) using MySQL.

The project started from the [Zero Analyst](https://www.youtube.com/@zero_analyst) beginner SQL tutorial. I ported it from PostgreSQL to MySQL, rebuilt the data import after finding silent data loss, made my own decisions on missing values, and checked each business question against the data instead of taking the original wording at face value. The notes below explain those decisions.

## Dataset

One table, `retail_sales`, one row per transaction:

| Column | Type | Description |
| --- | --- | --- |
| transaction_id | INT, PK | Transaction identifier |
| sale_date | DATE | Date of sale |
| sale_time | TIME | Time of sale |
| customer_id | INT | Customer identifier |
| gender | VARCHAR | Customer gender |
| age | INT | Customer age |
| category | VARCHAR | Clothing, Beauty or Electronics |
| quantity | INT | Units sold (1 to 4) |
| price_per_unit | FLOAT | Unit price |
| cogs | FLOAT | Cost of goods sold |
| total_sale | FLOAT | quantity × price_per_unit |

2,000 transactions, 155 customers, 3 categories.

## Repository

| File | What it does |
| --- | --- |
| `retail_sales_setup.sql` | Creates the database and table and loads all 2,000 rows |
| `sql_query_p1.sql` | Data cleaning, exploration and the business questions |

To run: open `retail_sales_setup.sql` in MySQL Workbench and execute it, then run the queries in `sql_query_p1.sql`.

## Data import: catching silent row loss

The first import through MySQL Workbench's Table Data Import Wizard returned **1,987 rows instead of 2,000**, with no error message. The wizard typed the numeric columns as `INT` and skipped every row with an empty cell.

Fix: I loaded the data through an SQL script, inserting empty cells as `NULL`. Row count after loading: 2,000.

Lesson kept for future projects: always compare row counts against the source after an import.

## Data cleaning decisions

13 rows contain missing values, and they are not all the same kind of problem:

| Rows | What is missing | Decision |
| --- | --- | --- |
| 10 | `age` only | **Kept.** The sale itself is complete. Deleting them would remove real revenue. They are excluded automatically from the average age calculation, since `AVG` ignores `NULL`. |
| 3 | `quantity`, `price_per_unit`, `cogs`, `total_sale` | **Deleted.** With no quantity or amount, the row is not a usable sale. |

The original tutorial deletes all rows with any `NULL`. I chose not to, so revenue figures stay complete.

Rows after cleaning: **1,997**. Total revenue: **911,720**.

## PostgreSQL to MySQL changes

| Original (PostgreSQL) | MySQL version | Reason |
| --- | --- | --- |
| `TO_CHAR(sale_date, 'YYYY-MM')` | `DATE_FORMAT(sale_date, '%Y-%m')` | `TO_CHAR` does not exist in MySQL |
| alias `rank` | alias `rnk` | `RANK` is a reserved word in MySQL 8 |
| month filter on formatted text | `sale_date >= '2022-11-01' AND sale_date < '2022-12-01'` | Compares dates directly, so an index on `sale_date` could be used |

## Business questions and findings

**1. All sales made on 2022-11-05.**

```sql
SELECT * FROM retail_sales
WHERE sale_date = '2022-11-05';
```

**2. Clothing transactions in November 2022 with quantity of 4 or more.**

```sql
SELECT * FROM retail_sales
WHERE category = 'Clothing'
  AND sale_date >= '2022-11-01'
  AND sale_date <  '2022-12-01'
  AND quantity >= 4;
```

Result: 17 transactions.

The original question says "more than 4", but the maximum quantity in the whole dataset is 4, so `quantity > 4` returns nothing. I used `>= 4`, which is what the question most likely intends.

**3. Total sales per category.**

```sql
SELECT category,
       SUM(total_sale) AS net_sale,
       COUNT(*) AS total_orders
FROM retail_sales
GROUP BY category
ORDER BY net_sale DESC;
```

| Category | Revenue | Orders |
| --- | --- | --- |
| Electronics | 313,810 | 684 |
| Clothing | 311,070 | 701 |
| Beauty | 286,840 | 612 |

Revenue is spread almost evenly across categories. Electronics leads with fewer orders than Clothing.

**4. Average age of Beauty customers.**

```sql
SELECT ROUND(AVG(age), 2) AS avg_age
FROM retail_sales
WHERE category = 'Beauty';
```

Result: 40.42 (based on 611 of 612 Beauty transactions; one has no age recorded).

**5. Transactions with total_sale above 1,000.**

```sql
SELECT * FROM retail_sales
WHERE total_sale > 1000;
```

Result: 306 transactions.

**6. Number of transactions by gender in each category.**

```sql
SELECT category, gender, COUNT(*) AS total_trans
FROM retail_sales
GROUP BY category, gender
ORDER BY category, gender;
```

| Category | Female | Male |
| --- | --- | --- |
| Beauty | 330 | 282 |
| Clothing | 347 | 354 |
| Electronics | 340 | 344 |

Beauty is the only category with a clear gender difference.

**7. Best selling month in each year.**

```sql
SELECT year, month, avg_sale
FROM (
    SELECT YEAR(sale_date)  AS year,
           MONTH(sale_date) AS month,
           ROUND(AVG(total_sale), 2) AS avg_sale,
           RANK() OVER (PARTITION BY YEAR(sale_date)
                        ORDER BY AVG(total_sale) DESC) AS rnk
    FROM retail_sales
    GROUP BY YEAR(sale_date), MONTH(sale_date)
) AS t
WHERE rnk = 1;
```

"Best selling" depends on the metric, and here the two answers differ:

| Year | Highest average sale per transaction | Highest total revenue |
| --- | --- | --- |
| 2022 | July (541.34) | December (72,880) |
| 2023 | February (535.53) | December (69,145) |

The original query ranks by average transaction value. By total revenue, December is the best month in both years, which matches a holiday peak. For a business question about sales volume, total revenue is the more useful metric.

**8. Top 5 customers by total sales.**

```sql
SELECT customer_id, SUM(total_sale) AS total_sales
FROM retail_sales
GROUP BY customer_id
ORDER BY total_sales DESC
LIMIT 5;
```

| customer_id | Total sales |
| --- | --- |
| 3 | 38,440 |
| 1 | 30,750 |
| 5 | 30,405 |
| 2 | 25,295 |
| 4 | 23,580 |

These 5 customers (out of 155) account for 16.3% of total revenue.

**9. Unique customers per category.**

```sql
SELECT category, COUNT(DISTINCT customer_id) AS unique_customers
FROM retail_sales
GROUP BY category;
```

| Category | Unique customers |
| --- | --- |
| Clothing | 149 |
| Electronics | 144 |
| Beauty | 141 |

Most customers buy across all three categories.

**10. Orders per shift (Morning before 12, Afternoon 12 to 17, Evening after 17).**

```sql
WITH hourly_sale AS (
    SELECT *,
        CASE
            WHEN HOUR(sale_time) < 12 THEN 'Morning'
            WHEN HOUR(sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
            ELSE 'Evening'
        END AS shift
    FROM retail_sales
)
SELECT shift, COUNT(*) AS total_orders
FROM hourly_sale
GROUP BY shift;
```

| Shift | Orders |
| --- | --- |
| Morning | 558 |
| Afternoon | 377 |
| Evening | 1,062 |

The boundary matters. `HOUR()` drops the minutes, so a sale at 17:45 counts as hour 17 and lands in Afternoon. 213 sales happen in the 17:00 hour alone. If Afternoon ends at 17:00 sharp (`BETWEEN 12 AND 16`), Afternoon drops to 164 orders and Evening rises to 1,275. Either way, the evening is the busiest period by a wide margin.

## Summary

- Revenue is balanced across the three categories, around 290k to 315k each.
- December is the strongest month by total revenue in both years.
- The evening shift brings in more orders than morning and afternoon combined.
- A small group of customers drives a noticeable share of revenue: the top 5 bring in 16.3%.

## Tools

MySQL 8, MySQL Workbench, Git.

## Author

Bianca Rasinar 
https://www.linkedin.com/in/bianca-rasinar-b58b38283/
