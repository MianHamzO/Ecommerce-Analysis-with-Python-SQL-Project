# E-Commerce Data Analysis & SQL Integration 📊

## Project Overview
This project demonstrates an end-to-end data engineering and analytics workflow. It involves processing a complex e-commerce dataset containing 100k+ orders from the Brazilian market, migrating the data into a MySQL database for structured querying, and performing deep-dive analysis using Python and SQL to uncover business insights.

## Key Features
* **ETL Pipeline:** Automated data cleaning and migration of 7+ CSV files (Customers, Orders, Payments, Products, etc.) into a relational MySQL database.
* **Dynamic Schema Mapping:** Implemented a Python script to automatically determine SQL data types based on Pandas dataframes.
* **Business Intelligence Queries:** Advanced SQL analysis to track KPIs such as:
    * Total orders and sales growth (e.g., 45,000+ orders in 2017).
    * Revenue distribution across 70+ product categories.
    * Customer geographical distribution.
    * Payment behavior analysis (installment vs. full payment).
* **Visualization:** Data storytelling using Matplotlib and Seaborn to visualize regional sales and category performance.

## Tech Stack
* **Language:** Python
* **Database:** MySQL
* **Libraries:** Pandas, Matplotlib, Seaborn, mysql-connector-python

## Insights Discovered
* **Top Categories:** "Bed Table Bath" and "Health & Beauty" are the leading revenue generators.
* **Payment Trends:** Nearly 99.9% of orders involve some form of installment payment, highlighting consumer credit reliance.
* **Regional Reach:** The dataset covers over 4,100 unique cities, with high concentration in major hubs like São Paulo.

## How to Run
1. Ensure MySQL is running on your local machine.
2. Update the database credentials in the notebook.
3. Run the ETL cells to populate the 'ECommerce' database.
4. Execute the analysis cells to generate insights.