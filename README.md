# Power BI Assignment – E-commerce Data Analysis

## Project Title

E-commerce Sales and Customer Data Analysis using Power BI

## Project Overview

This project focuses on analyzing an e-commerce dataset using Power BI to generate meaningful business insights through data cleaning, transformation, data modeling, and interactive dashboard creation. The objective is to understand sales performance, customer behavior, product trends, and business metrics that support decision-making.

## Objectives

* Import and clean the e-commerce dataset.
* Handle missing values and duplicate records.
* Transform and prepare data using Power Query.
* Create relationships between tables using data modeling.
* Develop interactive dashboards and visualizations.
* Generate business insights and recommendations.

## Dataset Information

The dataset contains information related to:

* Orders
* Order Details
* Products
* Customers
* Categories
* Sales and Revenue Metrics

### Key Attributes

* Order ID
* Customer ID
* Product ID
* Product Name
* Category
* Quantity
* Price
* Sales Amount
* Order Date
* Region

## Data Cleaning and Preparation

### Missing Values

* Checked all tables for missing values (Nulls/Blank cells).
* No missing values were identified in the dataset.
* Therefore, no imputation or deletion techniques were required.

### Duplicate Records

* Examined all tables for duplicate rows.
* No duplicate records were found.
* The original dataset was retained without modification.

### Data Transformation

* Corrected date formats.
* Standardized text formats.
* Removed unnecessary columns where applicable.
* Ensured data type consistency across all tables.

## Data Modeling

Relationships were established between the tables to create an efficient star schema.

Example:

* Orders (1) → Order Details (Many)
* Products (1) → Order Details (Many)
* Customers (1) → Orders (Many)

The relationships were created using primary and foreign keys to enable accurate reporting and analysis.

## Power BI Visualizations Created

1. Sales by Category
2. Sales by Region
3. Monthly Sales Trend
4. Top-Selling Products
5. Customer-wise Sales Analysis
6. Revenue Distribution
7. KPI Cards:

   * Total Sales
   * Total Orders
   * Total Customers
   * Total Revenue

## Interactive Features

* Slicers for Date, Category, and Region
* Drill-down capabilities
* Cross-filtering between visuals
* Dynamic dashboard interactions

## Key Insights

* Identified top-performing product categories.
* Determined regions contributing the highest sales.
* Analyzed customer purchasing behavior.
* Evaluated monthly sales trends and business performance.

## Tools and Technologies Used

* Microsoft Excel
* Power Query
* Power BI Desktop
* Data Modeling
* DAX (Data Analysis Expressions)

## Conclusion

The Power BI dashboard successfully transformed raw e-commerce data into meaningful visual insights. The project demonstrates skills in data cleaning, transformation, modeling, visualization, and business intelligence reporting, enabling data-driven decision-making.
