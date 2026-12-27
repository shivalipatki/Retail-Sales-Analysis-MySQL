# Retail-Sales-Analysis-MySQL


An end-to-end SQL data analysis project using MySQL (via MySQL Workbench) to inspect, clean, validate, and analyze retail transaction data. The project answers practical business questions across sales performance, product categories, customer demographics, monthly revenue trends, and transaction timing.

Table of Contents

Project Objectives

Dataset Schema

Data Cleaning & Validation

Business Questions & Analysis

Key Findings

Business Value

How to Run

Project Objectives

Inspect the structure and completeness of the retail sales dataset.

Standardize gender values and identify/remove records with missing information.

Measure sales and transaction activity by product category and customer group.

Identify high-value transactions, top-spending customers, and best-selling months.

Summarize transaction activity by time-of-day shift.

Dataset Schema

The retail_sales table stores transaction-level retail data:

Column

Type

Description

transaction_id

INT (PK)

Unique identifier for each transaction

sale_date

DATE

Date on which the transaction took place

sale_time

TIME

Time at which the transaction took place

customer_id

INT

Identifier for the customer

gender

VARCHAR(15)

Customer gender (standardized from M/F to Male/Female)

age

INT

Customer age, where available

category

VARCHAR(15)

Product category (Clothing, Beauty, Electronics)

price_per_unit

FLOAT

Price charged per unit

quantity

INT

Number of units in the transaction

cogs

FLOAT

Cost of goods sold

total_sale

FLOAT

Total sale amount recorded

CREATE TABLE retail_sales (
    transaction_id INT PRIMARY KEY,
    sale_date DATE,
    sale_time TIME,
    customer_id INT,
    gender VARCHAR(15),
    age INT,
    category VARCHAR(15),
    price_per_unit FLOAT,
    quantity INT,
    cogs FLOAT,
    total_sale FLOAT
);


Data Cleaning & Validation

Null Handling: Checked for and deleted rows containing NULL values across all columns (using SET SQL_SAFE_UPDATES = 0; in MySQL Workbench).

Standardization: Updated gender values from 'M' / 'F' to 'Male' / 'Female'.

Validation: Verified total record counts, overall sales revenue, and checked for duplicate transaction_id values.

Business Questions & Analysis

Sales on a Specific Date: Retrieved all transactions recorded on November 5, 2022 (11 rows).

Filtered Category Sales: Examined Clothing transactions with quantity > 2 in November 2022 (29 rows).

Revenue by Category: Calculated net sales and transaction counts per product category.

Customer Demographics: Calculated the average age of Beauty customers.

High-Value Transactions: Identified transactions with total sales exceeding 1,000.

Gender & Category Breakdown: Counted transactions grouped by gender and category.

Best-Selling Months: Used a CTE with YEAR(), MONTH(), and RANK() to identify the highest-selling month in each year.

Top Customers: Ranked the top 5 customers by cumulative total_sale.

Unique Customers: Counted distinct customer_id values per category.

Sales by Time-of-Day Shift: Grouped transactions into MORNING (before 12:00:00), AFTERNOON (12:00:00–17:59:59), and EVENING (18:00:00 onward).

Key Findings

Metric

Summary

Sales by Category

Electronics: 313,810 (684 orders) | Clothing: 311,070 (701 orders) | Beauty: 286,840 (612 orders)

Beauty Avg. Customer Age

40.39 years

Top-Spending Customers

Customer 3: 38,440 | Customer 1: 30,750 | Customer 5: 30,405 | Customer 2: 25,295 | Customer 4: 23,580

Best-Selling Month

December 2022: 72,880 | December 2023: 69,145

Transactions by Shift

Evening: 1,062 | Morning: 558 | Afternoon: 377

Unique Customers

Clothing: 149 | Electronics: 144 | Beauty: 141

Gender-Based Patterns

Female/Electronics: 354 transactions | Male/Clothing: 353 transactions

Business Value

Sales & Inventory: Comparing category revenue and recurring December sales peaks supports inventory planning and year-end promotions.

Marketing & Retention: Demographic profiles and top-spender rankings enable targeted campaigns and loyalty initiatives.

Operations: High evening transaction volume highlights staffing and checkout needs during peak hours.

Customer Reach: Unique customer counts identify opportunities to grow reach in lower-performing categories.

How to Run

Open MySQL Workbench and connect to your MySQL server instance.

Execute the table creation script to build the retail_sales schema.

Import the retail sales source dataset into the retail_sales table.

Run the data cleaning (SET SQL_SAFE_UPDATES = 0; if required), analysis, and validation queries.
