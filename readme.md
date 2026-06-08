# Week 3 - SQL Advanced Analysis

## Objective
Analyze Superstore sales data using SQL Subqueries, CTEs, and Window Functions to solve business problems and generate insights.

## Dataset
Sample - Superstore Dataset

## Tools Used
- MySQL Workbench
- SQL
- Visual Studio Code
- GitHub

## Tasks Performed

### Data Setup
- Imported Superstore dataset into `superstore_raw`
- Created `customers`, `orders`, and `products` tables
- Inserted data using `SELECT DISTINCT`

### SQL Concepts Used
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- JOIN Operations
- Ranking Functions

### Business Queries Solved
- Orders above average sales
- Highest sales order per customer
- Total sales per customer
- Customers above average sales
- Customer ranking using `RANK()`
- Row numbering using `ROW_NUMBER()`
- Top 5 customers
- Bottom 5 customers
- Customers with only one order

### Final Combined Query
Displayed:
- Customer Name
- Total Sales
- Customer Rank

Using JOIN + CTE + Window Functions.

## Project Structure

dataset/
screenshots/
SQL Scripts/
README.md

## Key Insights
1. Some customers contribute significantly higher sales than the average customer.
2. Customer sales distribution is uneven, with a few customers generating a large share of total revenue.
3. Several customers have only one order, indicating opportunities for customer retention strategies.
4. Top-ranked customers can be targeted for loyalty programs and premium offers.
5. Customers with above-average sales contribute strongly to overall business performance.
6. Product and customer data were normalized into separate tables for efficient analysis.