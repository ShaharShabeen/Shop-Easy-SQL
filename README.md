# ShopEasy SQL Analysis Project

## Project Overview

This project uses SQL to explore product catalogue and order data from a
sample retail database named `shopeasy_db`. The SQL script contains
business-focused questions covering product information, customer
orders, payment methods, order status, revenue, discounts, stock levels,
and delivery performance.

The queries are organised around practical requests from teams such as
Marketing, Finance, Catalogue, Payments, Website Search, Management, and
Operations.

## Database

**Database name:** `shopeasy_db`

**Tables referenced:** - `products` -- product catalogue information,
including product name, category, price, launch date, rating, and stock
quantity. - `orders` -- order information, including customer, city,
order date, payment mode, quantity, status, discount, total amount, and
delivery details.

## Analysis Areas

### 1. Product Catalogue

-   Display product names, categories, and prices with readable column
    headings.
-   Filter products by price range and category.
-   Search product names using keywords such as `Pro` and `Max`.
-   Identify products launched in 2026 without ratings.
-   Find the most expensive products.
-   Sort products by category and price.
-   Summarise product counts, average prices, and total stock by
    category.

### 2. Orders and Customers

-   Retrieve orders for selected cities and date ranges.
-   Filter orders by payment method, quantity, and order status.
-   Identify customers by name pattern.
-   Summarise total orders, revenue, average order value, and order
    value range.
-   Count distinct customers.
-   Analyse customers with repeat purchases and total spending.

### 3. Payments and Revenue

-   Compare payment methods.
-   Calculate order counts and average order value by payment method.
-   Analyse delivered-order revenue by city.
-   Compare revenue across payment methods.
-   Identify high-value delivered orders.

### 4. Delivery Performance

-   Analyse delivered orders by city.
-   Calculate average delivery duration and identify cities with longer
    delivery times.

## SQL Concepts Practised

-   `SELECT` and column aliases
-   `DISTINCT`
-   `WHERE`
-   `AND`, `OR`, `IN`, `BETWEEN`
-   `LIKE`
-   `IS NULL`
-   `ORDER BY`
-   `LIMIT`
-   Aggregate functions: `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`
-   `GROUP BY`
-   `HAVING`
-   Filtering, sorting, and grouping business data

## How to Run

1.  Open your SQL client (for example, MySQL Workbench).
2.  Connect to the database server containing the `shopeasy_db`
    database.
3.  Make sure the `products` and `orders` tables are available.
4.  Open `sql partproject.sql`.
5.  Run the script in sections, checking the output of each query.

## Important Notes

-   This repository contains the SQL query script; the database
    tables/data are not included in this SQL file.
-   Some business questions in the script are written as comments but do
    not yet have completed SQL statements. These include the
    loyal-customer analysis and delivery-duration analysis.
-   A few existing statements may need validation before execution. For
    example, the customer-name pattern for names starting with `S`
    should use `LIKE 'S%'`; cancelled-or-returned status conditions
    should use `IN ('cancelled', 'returned')`; and the discount count
    should count qualifying rows rather than sum discount percentages.
-   The final payment-method query should include the intended
    order-date filter and a numeric `HAVING` condition, such as
    `HAVING SUM(total_amount) > 15000`.
-   SQL syntax and date handling can vary by database system. The script
    appears to use MySQL-style syntax such as `LIMIT`.

## Project Purpose

This project demonstrates how SQL can be used to answer practical retail
business questions, retrieve targeted records, summarise performance,
and support data-driven decisions.

------------------------------------------------------------------------

**Project:** ShopEasy SQL Analysis\
**SQL file:** `sql partproject.sql`\
**Database:** `shopeasy_db`

