# 📊 Power BI Dashboard – Superstore-Sales-Analysis

## 📌 Project Overview

This project focuses on building an interactive Power BI dashboard to analyze Superstore sales performance, profitability, customer segments, product categories, and regional business performance.

The dashboard transforms raw sales data into meaningful visual insights that help understand business trends and support data-driven decision-making.

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Visualization
- Interactive Slicers
- Data Modeling

## 📈 Key Performance Indicators (KPIs)

The dashboard includes the following key metrics:

| KPI | Value |
|---|---:|
| Total Sales | 2.30M |
| Total Profit | 286.41K |
| Total Quantity | 38K |
| Total Orders | 5.01K |
| Profit Margin | 12.47% |

## 📊 Dashboard Visualizations

The dashboard includes the following visualizations:

1. **Top 10 Products** – Identifies the top-performing products based on sales.
2. **Region Performance** – Compares sales and profit across different regions.
3. **Profit by Segment** – Analyzes profitability across customer segments.
4. **State-wise Profit** – Displays geographical profit distribution across states.
5. **Monthly Sales Trend** – Tracks monthly sales performance from 2014 to 2017.
6. **Profit by Sub-Category** – Identifies profitable and loss-making sub-categories.
7. **Category Performance** – Compares sales and profit across product categories.

## 🎛️ Interactive Filters

The dashboard provides interactive slicers for:

- Region (Central, East, South, West)
- Category (Furniture, Office Supplies, Technology)
- Year (2014, 2015, 2016, 2017)

These filters allow users to explore business performance from different perspectives.

## 🧮 DAX Measures

The following DAX measures were used to calculate key performance indicators:

- Total Sales
- Total Profit
- Total Quantity
- Total Orders
- Profit Margin %

### Profit Margin Calculation

```DAX
Profit Margin % =
DIVIDE(
    SUM(superstore_orders[Profit]),
    SUM(superstore_orders[Sales]),
    0
)
```

## 🎯 Project Objectives

- Analyze overall sales and profitability.
- Identify top-performing products.
- Compare regional and category performance.
- Understand customer segment profitability.
- Track monthly sales trends.
- Identify loss-making product sub-categories.
- Build an interactive business dashboard.

## 💡 Key Skills Demonstrated

- Data Visualization
- DAX Calculations
- KPI Development
- Interactive Dashboard Design
- Business Intelligence
- Sales and Profitability Analysis
- Data-driven Decision Making

## 🚀 Project Status

**Power BI Dashboard: Completed**

This project demonstrates practical Power BI skills through interactive visualizations, business performance metrics, and sales analysis.


## 📊 Power BI Dashboard Preview

<p align="center">
  <img src="Superstore%20Power%20Bi%20Dashboard.png"
       alt="Superstore Power BI Dashboard"
       width="100%">
</p>
