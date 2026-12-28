# Retail Profitability Analysis – Power BI Dashboard

## Project Overview

This project explores retail business performance using the Sample Superstore dataset. The objective is to analyse sales, profitability and regional performance, identify areas of strong and weak performance, and present actionable business insights through an interactive Power BI dashboard.

The project originated as part of my Data Analyst training at Future Connect and was subsequently developed further as part of my independent portfolio work and PL-300 preparation.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Visualisation
- Business Intelligence

## Dashboard Structure

### 1. Executive Overview
Provides a high-level view of business performance through key performance indicators (KPIs) and visualisations.

- Total Sales
- Total Profit
- Profit Margin
- Total Quantity
- Profit distribution by Category, Region and Segment

### 2. Profitability Analysis
Examines profitability across products and business segments.

- Profit by Category and Sub-Category
- Discount vs Profit analysis
- Identification of loss-making product categories
- Comparison of profitability across business segments

### 3. Geographic Analysis
Explores regional and state-level business performance.

- Profit by Region
- Profit Margin by Region
- State-level profitability
- Geographic performance visualisation

## Key Business Insights

- The West region demonstrates the strongest overall profitability.
- The Central region has the lowest profit margin (7.92%), indicating an area requiring further investigation.
- California is the strongest individual state in terms of profit contribution.
- Tables, Bookcases and Supplies show negative profitability in the category-level analysis.
- Discount levels and profitability do not always move in the same direction, highlighting the importance of analysing discount strategies at product level.

## DAX Measures

The project uses DAX measures to calculate key business metrics, including:

- Total Sales
- Total Profit
- Profit Margin
- Total Quantity

Profit Margin is calculated using:

```dax
Profit Margin = DIVIDE([Total Profit], [Total Sales])
```

## Project Objectives & Learning Outcomes

- Building interactive Power BI reports.
- Creating and formatting business KPIs.
- Developing DAX measures.
- Analysing profitability and discount performance.
- Identifying regional and product-level trends.
- Translating data into meaningful business insights.
- Applying data visualisation techniques to support business decision-making.

## Files

- Power BI dashboard (.pbix)
- Dashboard screenshots
- Dataset (where redistribution is permitted)

## Author

**George Kyriazis**

Aspiring Data Analyst | Business Intelligence | Power BI | SQL | Python

[GitHub Profile](https://github.com/Kyriazis-George)