# Data Analytics Project: Customer Shopping Behavior

## Overview

This project demonstrates an end-to-end data analytics workflow, starting from raw data processing to business insights visualization. The objective is to analyze customer shopping behavior, uncover key trends, and present actionable insights through a dashboard.

The project covers:

* Data loading and preprocessing using Python
* Exploratory Data Analysis (EDA)
* Data cleaning and transformation
* SQL-based analysis using PostgreSQL
* Interactive dashboard creation in Power BI

---

## Dataset

The dataset contains customer transaction data, including:

* Customer demographics (e.g., gender, age group)
* Purchase details (e.g., product, amount spent)
* Behavioral attributes (e.g., previous purchases, subscription status)
* Transaction metadata (e.g., shipping type, discount usage, ratings)

---

## Tools & Technologies

* **Python** (Pandas, NumPy, Matplotlib/Seaborn) – Data loading, cleaning, and EDA
* **PostgreSQL** – Data storage and SQL analysis
* **SQL** – Business queries and aggregation
* **Power BI** – Data visualization and dashboard creation

---

## Project Workflow

### 1. Data Loading

* Imported CSV dataset into Python using Pandas
* Performed initial inspection (shape, data types, missing values)

### 2. Exploratory Data Analysis (EDA)

* Analyzed distributions of key variables (purchase amount, ratings)
* Identified trends across gender, age group, and product categories
* Explored relationships between discounts, subscriptions, and spending

### 3. Data Cleaning

* Handled missing values and inconsistent data
* Standardized categorical fields
* Converted data types where necessary
* Created derived features (e.g., customer segments)

### 4. SQL Analysis (PostgreSQL)

* Loaded cleaned dataset into PostgreSQL
* Executed analytical queries, including:

  * Revenue comparison by gender
  * Discount impact on spending behavior
  * Top-rated and most purchased products
  * Customer segmentation (New, Returning, Loyal)
  * Subscription vs. spending analysis
  * Revenue contribution by age group

---

## Dashboard (Power BI)

The Power BI dashboard provides an interactive view of key insights:

* Revenue breakdown by customer segments
* Product performance and top categories
* Impact of discounts and shipping types
* Customer behavior trends (repeat purchases, subscriptions)

Key features:

* Filters for category, gender, and subscription status
* KPI cards for revenue and average spend
* Visual comparisons across segments

---

## Results & Insights

* Subscribers tend to generate higher total revenue and average spend
* Discount usage influences purchasing behavior but does not always reduce spending
* Loyal customers contribute significantly to overall revenue
* Certain product categories consistently outperform others in both sales and ratings
* Shipping type shows minor but noticeable impact on purchase amounts

---

## How to Run

### 1. Python (EDA & Cleaning)

```bash
pip install pandas numpy matplotlib seaborn
```

* Run the Jupyter Notebook:

```bash
jupyter notebook Customer Shopping Behavior.ipynb
```

### 2. PostgreSQL (SQL Analysis)

* Create a database and table
* Import the cleaned dataset
* Run SQL script:

```sql
\i customer_behavior.sql
```

### 3. Power BI (Dashboard)

* Open Power BI Desktop
* Load the dataset or connect to PostgreSQL
* Import the provided dashboard file (.pbix) or recreate visuals

---

## Project Structure

```
├── data/
│   └── customer_shopping_behavior.csv
├── notebooks/
│   └── Customer Shopping Behavior.ipynb
├── sql/
│   └── customer_behavior.sql
├── dashboard/
│   └── powerbi_dashboard.pbix
└── README.md
```

---

## Conclusion

This project showcases a complete analytics pipeline, combining Python, SQL, and Power BI to transform raw data into meaningful business insights. It highlights practical skills in data cleaning, querying, and visualization that are directly applicable to real-world data analyst roles.
