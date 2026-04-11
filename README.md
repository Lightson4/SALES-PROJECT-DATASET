# Sales Performance Analysis Using Excel and SQL
________________________________________
## INTRODUCTION
![](sals_summy.png)
This project focuses on analyzing sales data to uncover meaningful insights that can support business decision-making.
The analysis was carried out using Microsoft Excel for data cleaning and visualization, and SQLite for querying and extracting insights.
The goal of this project is to:
•	Understand sales trends 
•	Identify top-performing regions and products 
•	Analyze customer behavior based on payment methods 
•	Transform raw data into actionable insights 
________________________________________
## DATA DESCRIPTION
The dataset contains transactional sales records with the following key fields:
•	Order ID 
•	Date 
•	Customer Name 
•	Gender 
•	Region 
•	Product 
•	Category 
•	Quantity 
•	Unit Price 
•	Total Sales 
•	Payment Method 
This dataset represents a simplified sales environment across different regions and product categories.
________________________________________
## DATA CLEANING (EXCEL PHASE)
Before analysis, the dataset was cleaned and prepared in Excel by:
•	Verifying that Total Sales = Quantity × Unit Price 
•	Formatting date values correctly 
•	Checking for and removing duplicates 
•	Ensuring consistency in text fields (e.g., Region, Product names) 
This step ensured accuracy and reliability for further analysis.
________________________________________
## DATA ANALYSIS (SQL PHASE)

![](SQL_code.png)

The cleaned dataset was imported into SQLite, where SQL queries were used to analyze the data.
Key analyses performed include:
•	Total revenue calculation 
•	Sales distribution by region 
•	Identification of best-selling products 
•	Analysis of customer payment preferences 
SQL functions such as SUM(), COUNT(), GROUP BY, and ORDER BY were used.
________________________________________
## KEY INSIGHTS
From the analysis, the following insights were discovered:
## Revenue Insight
The dataset generated a measurable amount of total revenue, indicating active sales performance across all regions.
________________________________________
## Regional Performance
Lagos emerged as the top-performing region, contributing the highest share of total sales.
________________________________________
## Product Performance
Electronics products (such as laptops and phones) recorded the highest sales volume, showing strong demand in that category.
________________________________________
## Payment Behavior
Card payments were the most preferred payment method, followed by cash and transfer, indicating a growing adoption of digital payment systems.
________________________________________
## DASHBOARD (VISUALIZATION)
![](sales_Dashboard.png)

An interactive Excel dashboard was created to present:
•	Sales by region 
•	Sales by product 
•	Payment method distribution 
These visualizations made it easier to quickly identify trends and patterns in the dataset.
________________________________________
## CONCLUSION
This project demonstrates how raw data can be transformed into meaningful insights using Excel and SQL.
The analysis highlights:
•	The importance of regional performance tracking 
•	The dominance of certain product categories 
•	Changing customer payment behaviors 
These insights can help businesses:
•	Focus on high-performing regions 
•	Optimize product offerings 
•	Improve payment strategies 
________________________________________
###A PROJECT SUMMARY (SHORT VERSION)
This project involved analyzing sales data using Excel and SQL. After cleaning the data, I built a dashboard and used SQL queries to uncover key insights such as top-performing regions, best-selling products, and customer payment preferences. The project demonstrates my ability to transform raw data into actionable business insights.

