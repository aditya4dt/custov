# customer_behavior_analysis
Data Analytics Project – End-to-End Analysis
📌 Overview

This project demonstrates a complete end-to-end data analytics workflow. It includes loading and exploring a dataset in Python, performing data cleaning, running SQL queries for deeper analysis, creating a Power BI dashboard for visualization, and preparing a final report and presentation using Gamma.
The goal is to showcase strong analytical thinking, technical skills, and the ability to present insights effectively.

📂 Dataset

The dataset (`customer_shopping_behavior.csv`) contains customer shopping behavior and transaction records in **USD**.

> **Note:** The raw CSV file is not tracked in this repository. Download the Customer Shopping Behavior dataset (e.g., from Kaggle) and place it as `customer_shopping_behavior.csv` in the project root before running the notebook.

It includes columns such as demographic details, purchase behavior, product categories, and transaction information.

The dataset was used to perform exploratory analysis, identify patterns, and derive actionable insights.

🛠 Tools & Technologies

Python (pandas, numpy, matplotlib/seaborn, Jupyter Notebook)

SQL (PostgreSQL / MySQL / SQL Server)

Power BI (interactive dashboard creation)

Gamma App (for final PPT presentation)

Excel (optional data checks)

📘 Steps Performed
1. Data Loading (Python)

Loaded the dataset using pandas.

Inspected structure, dimensions, and basic info.

2. Exploratory Data Analysis (EDA)

Generated summary statistics.

Visualized trends using bar charts, histograms, and correlation heatmaps.

Identified missing values, outliers, and distribution patterns.

3. Data Cleaning

Handled missing values using imputation techniques.

Removed duplicates and corrected inconsistent categories.

Created new features (e.g., age groups, purchase frequency categories).

4. SQL Analysis

Executed several SQL queries to:

Calculate KPIs (total sales, avg purchase value, repeat purchase rate).

Segment customers (by category, season, frequency).

Identify top-selling and low-performing items.

Measure discount effectiveness.

Queries were tested on PostgreSQL/MySQL/SQL Server.

5. Power BI Dashboard

Created an interactive dashboard that includes:

Sales overview

Customer segmentation

Purchase trends

Product performance

Discount vs. non-discount behavior

6. Report & Presentation (Gamma)

Summarized findings in a clear, business-friendly report.

Created a PPT-style presentation using Gamma to convey insights visually for stakeholders.

📊 Dashboard Preview

![Power BI Dashboard](Dashboard/Dashboard.png)

> **Note:** Ensure currency values in `Customer Behavior.pbix` are formatted in **USD (`$`)** to match the source dataset.

📈 Results & Insights

Some key insights discovered (modify according to your project):

High-value customers tend to purchase more frequently during specific seasons.

Discounts significantly increase purchase count but reduce profit margin in certain categories.

A few product categories drive most of the revenue.

Younger age groups show higher engagement with digital payment methods.

▶️ How to Run the Project
1. Clone the Repository
git clone https://github.com/aditya4dt/custov.git
cd "Customer Shopping Behavior Analysis"

2. Install Required Python Packages
```bash
pip install pandas numpy matplotlib seaborn sqlalchemy pymysql
```

3. Set Database Environment Variables (for MySQL loading)
```bash
set DB_USER=root
set DB_PASSWORD=your_password
set DB_HOST=localhost
set DB_PORT=3306
set DB_NAME=customer_behavior
```

4. Run the Jupyter Notebook

Open `Customer_Shopping_Behavior_Analysis.ipynb` and execute the cells to perform EDA, cleaning, and load the data into MySQL.

5. Execute SQL Queries

Import the cleaned dataset into PostgreSQL or MySQL, then run `Customer_Behavior_SQL_Queries.sql`.

6. Open the Power BI File

Open `Customer Behavior.pbix` in Power BI Desktop.

7. View the Final Report

Open `Customer Shopping Behavior Analysis.pdf` included in the repository.

📬 Contact

For any queries or collaboration opportunities:

Aditya Singh

Email: adityasingh.sm2003@gmail.com

LinkedIn: https://www.linkedin.com/in/aditsyntax/
