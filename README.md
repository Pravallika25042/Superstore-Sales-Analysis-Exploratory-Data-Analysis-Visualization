# Superstore Sales Analysis — Exploratory Data Analysis & Visualization

An exploratory sales analysis project focused on understanding product performance, sales trends, and category-level contribution using Python and data visualization.

## Table of Contents

- [Project Overview](#project-overview)
- [Objective](#objective)
- [Business Questions](#business-questions)
- [Tools & Technologies](#tools--technologies)
- [Analysis & Visualizations](#analysis--visualizations)
- [Key Insights](#key-insights)
- [Project Workflow](#project-workflow)
## Project Overview

Sales data can contain a large number of transactions, making it difficult to identify important patterns by looking at raw records alone.

This project analyzes Superstore sales data to understand:

- Which products generate the highest sales
- How sales change over time
- How sales are distributed across product categories
- Which areas of the business contribute most to overall sales

The analysis uses exploratory data analysis and visualizations to convert raw sales data into easier-to-understand business insights.

## Objective

The main objective of this project was to explore sales data and answer key business questions through data analysis and visualization.

The analysis focuses on:

- Product-level sales performance
- Monthly sales trends
- Category-level sales contribution
- Identifying patterns that could support business decision-making

## Business Questions

The analysis was designed to answer questions such as:

1. Which are the top-performing products based on sales?
2. How does sales performance change month by month?
3. Which product categories contribute the most to total sales?
4. Are there noticeable patterns or fluctuations in sales over time?
5. How can visual analysis help identify areas of strong and weak performance?

## Tools & Technologies

- **Python**
- **Pandas** — data manipulation and analysis
- **Matplotlib** — data visualization
- **Jupyter Notebook** — analysis and exploration

## Analysis & Visualizations

### 1. Top 5 Products by Sales

A bar chart was used to identify the products generating the highest sales.

This visualization answers:

> Which products are contributing the most to sales?

The analysis shows a clear difference between the highest-selling product and the remaining products, helping identify the products that have the strongest sales contribution.

### 2. Monthly Sales Trend

A line chart was used to examine sales performance across different months.

This visualization answers:

> How do sales change over time?

The monthly trend makes it easier to identify fluctuations, peaks, and lower-performing periods that may require further investigation.

### 3. Sales Distribution by Category

A pie chart was used to understand how total sales are distributed across the major product categories.

The observed distribution was:

| Category | Sales Contribution |
|----------|--------------------|
| Technology | 36.4% |
| Furniture | 32.3% |
| Office Supplies | 31.3% |

This visualization answers:

> Which product categories contribute the most to overall sales?

Technology had the highest contribution at **36.4%**, followed by Furniture at **32.3%** and Office Supplies at **31.3%**.

## Key Insights

- The top-selling product generated approximately **61K in sales**, significantly higher than the other products in the Top 5.
- The remaining top-performing products generated approximately **20K–27K** in sales, showing a noticeable gap between the leading product and the rest.
- **Technology contributed the highest share of sales at 36.4%**, making it the largest category by sales contribution.
- Furniture and Office Supplies contributed **32.3%** and **31.3%**, respectively, resulting in a relatively balanced distribution across the three categories.
- Monthly sales showed considerable fluctuations, with several noticeable peaks and low-performing periods throughout the analyzed timeframe.

## Project Workflow

1. Load the sales dataset
2. Explore the structure and contents of the data
3. Perform basic data preparation and analysis
4. Analyze sales at product and category levels
5. Examine sales trends over time
6. Create visualizations to communicate findings
7. Interpret the results from a business perspective
