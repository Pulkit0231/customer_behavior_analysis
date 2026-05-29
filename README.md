# Customer Shopping Behavior Analysis

## Overview

This project focuses on analyzing customer shopping behavior using Python, SQL, PostgreSQL, and Power BI. The workflow includes loading and cleaning the dataset, performing Exploratory Data Analysis (EDA), running SQL queries for business insights, and building an interactive Power BI dashboard.

The goal of this project is to identify customer purchasing trends, understand shopping patterns, and generate actionable business insights through data analysis and visualization.

---

# Dataset

The dataset contains customer shopping information such as:

* Customer demographics
* Product categories
* Purchase amounts
* Review ratings
* Discounts and promo codes
* Purchase frequency
* Shopping preferences

The dataset was analyzed and transformed to improve data quality and support meaningful insights.

---

# Tools & Technologies

* **Python** – Data cleaning and analysis
* **Pandas & NumPy** – Data manipulation
* **Matplotlib & Seaborn** – Data visualization
* **PostgreSQL** – SQL-based data analysis
* **SQLAlchemy & Psycopg2** – Database connection
* **Power BI** – Dashboard creation and reporting
* **Jupyter Notebook** – Project development environment

---

# Project Workflow

## 1. Data Loading

* Loaded the dataset using Pandas
* Inspected data structure and column information
* Reviewed dataset size and data types

## 2. Data Cleaning

* Checked for null values and missing data
* Imputed missing values in review ratings
* Renamed columns using snake_case naming convention
* Removed unnecessary or duplicate columns
* Created new calculated columns such as:

  * `age_group`
  * `purchase_frequency_days`

## 3. Exploratory Data Analysis (EDA)

Performed EDA to understand customer behavior and trends, including:

* Customer age distribution
* Purchase patterns by category
* Average spending behavior
* Review rating analysis
* Discount and promo code analysis
* Purchase frequency insights

Visualizations were created to identify trends and support business decision-making.

## 4. PostgreSQL & SQL Analysis

* Connected Python with PostgreSQL database
* Imported cleaned dataset into PostgreSQL
* Executed SQL queries for business insights
* Analyzed customer purchasing trends using SQL

Example SQL analysis included:

* Top-selling product categories
* Average purchase amount by gender
* Customer segmentation analysis
* High-value customer identification

## 5. Power BI Dashboard

An interactive Power BI dashboard was created to visualize:

* Sales performance
* Customer demographics
* Product category trends
* Purchase frequency analysis
* Revenue insights
* Customer behavior patterns

The dashboard helps stakeholders quickly understand key business metrics through interactive visualizations.

---

# Dashboard Features

* Interactive filters and slicers
* KPI cards for quick insights
* Category-wise sales analysis
* Customer segmentation visuals
* Trend analysis charts
* Easy-to-understand business reporting

---

# Key Insights & Results

* Identified purchasing trends across customer groups
* Analyzed the impact of discounts and promo codes
* Found high-performing product categories
* Improved data quality through preprocessing
* Generated business-focused insights using SQL and Power BI

---

# Project Structure

```bash
├── Customer_Shopping_Behavior_Analysis.ipynb
├── customer_behavior_dashboard.pbix
├── dataset.csv
├── sql_queries.sql
└── README.md
```

---

# How to Run the Project

## Clone the Repository

```bash
git clone <repository-link>
cd <project-folder>
```

## Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary
```

## Run Jupyter Notebook

```bash
jupyter notebook
```

Open:

```bash
Customer_Shopping_Behavior_Analysis.ipynb
```

## PostgreSQL Setup

1. Create a PostgreSQL database
2. Update database credentials in the notebook
3. Run the SQL connection cells
4. Execute SQL queries for analysis

## Power BI Dashboard

Open the following file in Power BI Desktop:

```bash
customer_behavior_dashboard.pbix
```

---

# Business Value

This project demonstrates practical data analytics skills including:

* Data cleaning and preprocessing
* Exploratory Data Analysis
* SQL querying and database integration
* Data visualization
* Dashboard development
* Business insight generation



