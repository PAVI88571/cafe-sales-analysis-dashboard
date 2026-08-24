# ☕ Cafe Sales Analysis Dashboard

## 📌 Project Overview

The **Cafe Sales Analysis Dashboard** is an interactive data analytics project developed to analyze and visualize café sales performance. The project focuses on transforming raw transaction data into meaningful business insights using **Python, SQL, and Power BI**.

The dashboard provides a clear overview of sales performance, product demand, payment methods, store locations, and monthly sales trends. It helps identify top-performing products, understand customer purchasing patterns, and support data-driven business decisions.

## 🎯 Project Objectives

* Analyze overall café sales performance.
* Identify top-selling and high-performing products.
* Track sales and quantity trends over time.
* Analyze sales based on payment methods.
* Compare sales performance across different locations.
* Identify monthly and daily sales patterns.
* Convert raw transactional data into actionable business insights.
* Build an interactive dashboard for easy business reporting.

## 🛠️ Tools & Technologies

* **Python** – Data cleaning, preprocessing and exploratory data analysis
* **Pandas** – Data manipulation and transformation
* **SQL** – Data querying and business analysis
* **Power BI** – Interactive dashboard development and visualization
* **Excel/CSV** – Data source and initial data inspection

## 📊 Dataset

The dataset contains café transaction-level sales information, including fields such as:

* Transaction ID
* Item
* Quantity
* Price Per Unit
* Total Spent
* Payment Method
* Location
* Transaction Date
* Month

## 🔄 Project Workflow

### 1. Data Collection

Collected the café sales transaction dataset in CSV format and reviewed the available columns, data types, and overall data structure.

### 2. Data Cleaning & Preprocessing

Used Python and Pandas to prepare the dataset for analysis by:

* Handling missing values
* Checking duplicate records
* Converting columns into appropriate data types
* Cleaning numerical fields
* Formatting transaction dates
* Creating additional time-based fields such as Month
* Validating the consistency of sales calculations

### 3. Exploratory Data Analysis

Performed exploratory analysis to understand:

* Total revenue generated
* Total quantity sold
* Sales by product
* Sales by location
* Sales by payment method
* Monthly sales trends
* Product-wise performance
* Customer purchasing patterns

### 4. SQL Analysis

SQL queries were used to extract and analyze important business metrics from the dataset.

Examples include:

* Total sales calculation
* Product-wise sales analysis
* Monthly revenue analysis
* Top-selling products
* Location-wise sales performance
* Payment-method analysis

### 5. Power BI Dashboard

The cleaned dataset was imported into Power BI to create an interactive dashboard.

The dashboard includes key performance indicators such as:

* **Total Sales**
* **Total Quantity Sold**
* **Total Transactions**
* **Average Sales**
* **Top-Selling Products**

Interactive charts and filters were created to allow users to explore the data based on different products, locations, payment methods, and time periods.

## 📈 Key Dashboard Insights

The dashboard helps answer important business questions such as:

* Which products generate the highest sales?
* Which products are most frequently purchased?
* Which location performs better?
* Which payment method is most commonly used?
* How does sales performance change month by month?
* Which products contribute most to overall revenue?
* What are the major sales trends in the café?

## 💡 Business Value

This dashboard can help café management:

* Monitor overall sales performance.
* Identify high-performing products.
* Understand customer purchasing behavior.
* Compare location performance.
* Track sales trends over time.
* Make better inventory and product decisions.
* Improve business strategy using data-driven insights.

## 📂 Project Structure

```text
Cafe-Sales-Analysis/
│
├── Dataset/
│   └── cafe_sales.csv
│
├── Python/
│   └── cafe_sales_analysis.ipynb
│
├── SQL/
│   └── cafe_sales_queries.sql
│
├── PowerBI/
│   └── Cafe_Sales_Dashboard.pbix
│
├── Screenshots/
│   └── dashboard.png
│
└── README.md
```

## 🚀 Conclusion

The **Cafe Sales Analysis Dashboard** demonstrates the complete data analytics workflow, starting from raw transactional data cleaning and analysis to SQL-based business querying and interactive Power BI visualization.

This project showcases practical skills in **Python, Pandas, SQL, data analysis, data visualization, and Power BI dashboard development**, while converting raw café sales data into useful and actionable business insights.

