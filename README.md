# Customer Behavior Data Analysis

An end-to-end data analysis project using **Python (pandas)**, **PostgreSQL**, and **Power BI**.
The goal is to understand how customers shop, who spends more, and which groups bring the most revenue.

![Customer Behavior Dashboard](images/dashboard.png)

---

## 1. Project Summary

A customer shopping dataset with 3,900 rows and 18 columns (37 missing values in `Review Rating`) was analyzed. First, the data was cleaned and prepared with pandas. Then it was loaded into PostgreSQL, and 10 business questions were answered with SQL. Finally, an interactive dashboard was built in Power BI.

**Tools:** Python (pandas, SQLAlchemy), PostgreSQL (pgAdmin), Power BI

*Credit: this project follows the tutorial ["COMPLETE Data Analytics Portfolio Project in 6 EASY Steps"](https://www.youtube.com/watch?v=5PrZvPeUw60) by Amlan Mohanty.*

---

## 2. Business Questions

- How much revenue do male and female customers generate?
- Do subscribed customers spend more than non-subscribed customers?
- Which products have the best ratings?
- Which products are bought most with discounts?
- How do customers differ by age group, shipping type, and category?
- Are repeat buyers more likely to subscribe?

---

## 3. Data Preparation (pandas)

| Step | What was done | Why |
|------|-----------|-----|
| Missing values | Filled missing `Review Rating` values with the **median of each category** | Ratings can differ by category, so a category median is fairer than one overall value |
| Column names | Changed to lowercase with underscores; renamed `purchase_amount_(usd)` to `purchase_amount` | Easier to use in SQL |
| Age groups | Created `age_group` with `pd.qcut` (4 equal-sized groups): Young Adult, Adult, Middle-aged, Senior | Makes age analysis simple |
| Purchase frequency | Converted text values (Weekly, Monthly, Quarterly, ...) into days in `purchase_frequency_days` | Numbers are easier to compare |
| Duplicate column | Dropped `promo_code_used` after checking it was identical to `discount_applied` | Removes repeated information |

After cleaning, the data was loaded into PostgreSQL with SQLAlchemy:

```python
from getpass import getpass
from sqlalchemy import create_engine

password = getpass("PostgreSQL password: ")

engine = create_engine(
    f"postgresql+psycopg2://postgres:{password}@localhost:5432/customer_behavior"
)

df.to_sql("customer", engine, if_exists="replace", index=False)
```

> Note: the database password is typed when the code runs, so it is not stored in the code.

---

## 4. SQL Analysis (PostgreSQL)

10 questions were answered using `GROUP BY`, subqueries, `CASE WHEN`, CTEs, and window functions (`ROW_NUMBER`).

| # | Question | SQL techniques |
|---|----------|----------------|
| 1 | Revenue by gender | `GROUP BY`, `SUM` |
| 2 | Customers who used a discount but spent more than average | Subquery |
| 3 | Top 5 products by average rating | `AVG`, `ORDER BY`, `LIMIT` |
| 4 | Standard vs. Express shipping: average spend | `WHERE IN`, `AVG` |
| 5 | Subscribers vs. non-subscribers: spend and revenue | `COUNT`, `AVG`, `SUM` |
| 6 | Top 5 products by discount rate | `CASE WHEN` |
| 7 | Customer segments: New, Returning, Loyal | CTE, `CASE WHEN` |
| 8 | Top 3 products in each category | CTE, `ROW_NUMBER() OVER (PARTITION BY ...)` |
| 9 | Do repeat buyers subscribe? | `WHERE`, `GROUP BY` |
| 10 | Revenue by age group | `GROUP BY` |

The full queries are in [`sql/analysis.sql`](sql/analysis.sql).

Example: customer segments

```sql
WITH customer_type AS (
    SELECT customer_id, previous_purchases,
    CASE
        WHEN previous_purchases = 1 THEN 'New'
        WHEN previous_purchases BETWEEN 2 AND 10 THEN 'Returning'
        ELSE 'Loyal'
    END AS customer_segment
    FROM customer
)
SELECT customer_segment, COUNT(*) AS "Number of Customers"
FROM customer_type
GROUP BY customer_segment;
```

---

## 5. Dashboard (Power BI)

The dashboard has these filters: **Subscription Status, Gender, Category, Shipping Type**.

**Key numbers**
- Customers: about 3.9K
- Average purchase amount: **$59.76**
- Average review rating: **3.75**

**Charts**
- % of customers by subscription status
- Revenue by category
- Sales by category
- Sales by age group
- Revenue by age group

---

## 6. Key Findings

Total revenue in the dataset is $233,081.

- **Gender:** Male customers brought $157,890 and female customers $75,191. But men are 68% of all customers (2,652 of 3,900), and the average spend per customer is almost the same for both groups (about $60). The gap comes from the number of customers, not from how much each one spends.
- **Subscription:** Only 27% of customers are subscribed. Subscribers spend $59.49 on average and non-subscribers $59.87, so subscription does not increase spending per purchase. Non-subscribers bring 73% of the revenue ($170,436 vs. $62,645) because there are more of them.
- **Customer segments:** 3,116 customers (80%) are Loyal (more than 10 previous purchases), 701 are Returning, and only 83 are New.
- **Repeat buyers and subscription:** Among customers with more than 5 previous purchases, 958 are subscribed and 2,518 are not (28% subscribed). This is close to the overall rate, so buying often does not mean subscribing.
- **Categories:** Clothing is the top category for revenue and sales, followed by Accessories, Footwear, and Outerwear. The most purchased products are Blouse (Clothing), Jewelry (Accessories), Sandals (Footwear), and Jacket (Outerwear).
- **Age groups:** Young Adults bring the most revenue ($62,143) and Seniors the least ($55,763). The difference is only about 11%.
- **Shipping:** Express shipping has a slightly higher average purchase ($60.48) than Standard ($58.46).
- **Ratings and discounts:** The best-rated products are Gloves (3.86), Sandals, Boots, Hat, and Skirt, but ratings are very close to each other. About half of the purchases of Hat, Sneakers, Coat, Sweater, and Pants used a discount (47-50%).

---

## 7. Recommendations

- **Make subscription more valuable.** Subscribers do not spend more per purchase, so offer benefits that raise order value or purchase frequency (for example, free shipping above a certain amount), and test if it works.
- **Grow the Returning segment.** 80% of customers are already Loyal. Reward the 701 Returning customers so they move to Loyal, and keep Loyal customers active.
- **Review the discount policy.** Around half of the purchases of some products (Hat, Sneakers, Coat) use a discount. Check if these discounts are needed or if they reduce margin.
- **Promote best-selling and top-rated products** in campaigns, such as Blouse, Jewelry, Sandals, Jacket, and Gloves.
- **Do not rely only on age or shipping type for targeting.** The differences between age groups and between Express and Standard shipping are small.
- **Attract more female customers.** Their spending per customer is the same as men's, but they are only 32% of the customers.

---

## 8. Repository Structure

```
├── data/        # customer_shopping_behavior.csv
├── notebooks/   # pandas data cleaning
├── sql/         # SQL queries
├── images/      # dashboard screenshot
├── dashboard/   # Power BI file (.pbix)
└── README.md
```

---

## 9. Author

**Dilara Kizar** · Industrial Engineer · Aspiring Business / Data Analyst
[LinkedIn](https://www.linkedin.com/in/dilarakizar/) · [GitHub](https://github.com/dilarakzr)
