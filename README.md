# 📊 Superstore Sales Analysis

<p align="center">
  <b>End-to-End Data Analytics Project using Microsoft Excel, PostgreSQL & Power BI</b>
</p>

## 📌 Project Overview

The **Superstore Sales Analysis** project focuses on analyzing retail sales data to identify business trends, evaluate profitability, understand customer behavior, and measure regional and product performance.

This project involves data cleaning and analysis using Microsoft Excel, business query analysis using PostgreSQL, and interactive dashboard development using Power BI.

The main objective is to transform raw sales data into meaningful business insights that support better data-driven decisions.

---

## 🛠️ Tools & Technologies

- **Microsoft Excel** – Data Cleaning, Pivot Tables, Pivot Charts & Dashboard Development
- **PostgreSQL** – SQL Queries and Business Data Analysis
- **pgAdmin 4** – PostgreSQL Database Management
- **Microsoft Power BI** – Interactive Dashboard Development
- **DAX** – Calculated Measures and KPI Development
- **Power Query** – Data Transformation

---

## 📂 Dataset Information

- **Dataset:** Superstore Sales Dataset
- **Source:** Kaggle
- **Data Type:** Retail Sales and Transactional Data

### Dataset Columns

- Row ID
- Order ID
- Order Date
- Ship Date
- Ship Mode
- Customer ID
- Customer Name
- Segment
- Country
- City
- State
- Postal Code
- Region
- Product ID
- Category
- Sub-Category
- Product Name
- Sales
- Quantity
- Discount
- Profit

---

# 1️⃣ Microsoft Excel Analysis

## 🧹 Data Cleaning

The raw dataset was cleaned and prepared for analysis using Microsoft Excel.

The following data cleaning operations were performed:

- Removed duplicate records.
- Handled blank and missing values.
- Corrected date formats.
- Standardized inconsistent entries.
- Used the TRIM function to remove extra spaces.
- Converted the dataset into an Excel Table.
- Checked numerical columns for unusual values.
- Applied proper alignment and formatting.
- Validated data types and values.

## 📊 Pivot Table Analysis

Pivot Tables and Pivot Charts were created to analyze different aspects of business performance.

The following analyses were performed:

1. Sub-Category Profit Analysis
2. Regional Performance Analysis
3. Category Performance Analysis
4. Customer Segment Analysis
5. Ship Mode Analysis
6. State-wise Sales Analysis
7. Top 10 Products Analysis
8. Top 10 Customers Analysis
9. Discount Analysis
10. Monthly Sales Trend Analysis

## 📈 Excel Dashboard

An interactive Excel dashboard was developed using Pivot Charts, KPI Cards, and interactive filters.

### Dashboard Highlights

- Total Sales
- Total Profit
- Total Orders
- Total Quantity
- Profit Margin
- Monthly Sales Trends
- Category Performance
- Regional Performance
- Top 10 Products
- Profit by Sub-Category
- Discount Analysis

### Excel Dashboard Preview

<p align="center">
  <img src="MS%20Excel/Excel%20Dashboard.png" width="100%" alt="Superstore Excel Dashboard">
</p>

---

# 2️⃣ PostgreSQL Analysis

## 🗄️ Database & SQL Analysis

PostgreSQL was used to perform business-oriented data analysis on the cleaned Superstore dataset.

**Database Table:** `superstore_orders`

A total of 10 business questions were explored using SQL.

### Business Questions

1. What are the total sales, total profit, total unique orders, and total quantity?
2. What are the sales and profit by region, sorted by sales in descending order?
3. What are the sales and profit by category?
4. Which sub-categories are making a loss?
5. Who are the top 10 customers by sales?
6. What are the sales and profit for each year (2014–2017)?
7. What is the profit margin percentage of each region?
8. Which 5 states have the highest total loss?
9. What is the average profit at each discount level?
10. What is the total profit across different discount bands (No Discount, Low Discount, High Discount)?

## 💻 SQL Concepts Used

- SELECT
- WHERE
- GROUP BY
- ORDER BY
- HAVING
- DISTINCT
- LIMIT
- Aggregate Functions (SUM, AVG, COUNT)
- CASE Statement
- EXTRACT()
- ROUND()
- NULLIF()
- Conditional Filtering
- Data Aggregation

### SQL Project File

The SQL folder contains the complete SQL analysis documentation and the PDF file with SQL queries.

---

# 3️⃣ Microsoft Power BI Dashboard

## 📊 Interactive Dashboard Development

An interactive Power BI dashboard was developed to visualize Superstore business performance through charts, KPI cards, maps, and interactive slicers.

## 📌 Key Performance Indicators (KPIs)

| KPI | Value |
|---|---:|
| Total Sales | 2.30M |
| Total Profit | 286.41K |
| Total Quantity | 38K |
| Total Orders | 5.01K |
| Profit Margin | 12.47% |

## 📈 Dashboard Visualizations

The Power BI dashboard includes:

1. Top 10 Products Analysis
2. Region Performance
3. Profit by Segment
4. State-wise Profit Analysis
5. Monthly Sales Trend
6. Profit by Sub-Category
7. Category Performance

## 🎛️ Interactive Filters

The dashboard includes slicers for:

- Region
- Category
- Year (2014, 2015, 2016, 2017)

These filters allow users to interact with the dashboard and explore different business dimensions.

## 🧮 DAX Measure

**Profit Margin %**

```DAX
Profit Margin % =
DIVIDE(
    SUM(superstore_orders[Profit]),
    SUM(superstore_orders[Sales]),
    0
)
```

### Power BI Dashboard Preview

<p align="center">
  <img src="Power%20Bi/Superstore%20Power%20Bi%20Dashboard.png" width="100%" alt="Superstore Power BI Dashboard">
</p>

---

## 🎯 Project Objectives

- Understand and clean raw sales data.
- Analyze sales and profitability trends.
- Identify top-performing products and customers.
- Evaluate regional and category performance.
- Identify loss-making sub-categories and states.
- Understand the impact of discounts on profitability.
- Develop interactive dashboards.
- Extract meaningful business insights using Excel, SQL, and Power BI.

---

## 📚 Skills Demonstrated

- Data Cleaning & Data Preparation
- Exploratory Data Analysis (EDA)
- Microsoft Excel
- Pivot Tables & Pivot Charts
- PostgreSQL
- SQL Query Writing
- Data Aggregation
- DAX Measures
- Power BI Dashboard Development
- KPI Development
- Data Visualization
- Business Intelligence

---

## 📁 Repository Structure

```text
Superstore-Sales-Analysis/
│
├── Data/
│   ├── Readme.md
│   └── raw_superstore_data.csv
│
├── MS Excel/
│   ├── Excel Dashboard.png
│   ├── Readme.md
│   ├── cleaned_superstore_data.xlsx
│   └── superstore_dashboard.xlsx
│
├── Power Bi/
│   ├── Readme.md
│   ├── Superstore Power Bi Dashboard.png
│   └── Superstore Sales Dashboard.pbix
│
├── SQL/
│   ├── Readme.md
│   └── Superstore SQL Queries.pdf
│
└── README.md
```

---

## 🚀 Project Status

- **Excel Analysis:** Completed
- **PostgreSQL Analysis:** Completed
- **Power BI Dashboard:** Completed

This project demonstrates an end-to-end data analytics workflow, from raw data cleaning and SQL analysis to interactive dashboard development.

---

<p align="center">
  <b>Turning Raw Data into Meaningful Insights! 📊</b>
</p>
