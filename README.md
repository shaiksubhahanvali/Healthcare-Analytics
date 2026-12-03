# 🏥 Healthcare Analytics – End-to-End Data Analytics Project

## 📌 Project Overview

This project focuses on analyzing hospital operational, financial, and patient utilization data to identify meaningful insights and support data-driven decision-making.

The analysis covers hospital performance, bed capacity, patient discharges, revenue generation, operating expenses, and financial margins using **Excel, SQL (MySQL), Tableau, and Power BI**.

The project demonstrates an end-to-end data analytics workflow, including data understanding, data preparation, data cleaning, SQL querying, exploratory analysis, KPI development, dashboard creation, and business insights.


## 🎯 Business Objectives

The primary objectives of this project are:

- Analyze the overall hospital landscape and operational status.
- Evaluate hospital bed capacity and utilization.
- Understand patient discharges and healthcare service utilization.
- Analyze hospital revenue, expenses, and financial performance.
- Identify top-performing hospitals based on revenue and operational metrics.
- Compare hospital performance across different hospital types and counties.
- Develop interactive dashboards to support business decision-making.


## 📂 Dataset Information

**Dataset Name:** P1436 – Healthcare Analytics

**Main Dataset:** Hospital_Analysis

**Dataset Size:**
- Rows: 4,379
- Columns: 134

**Data Format:** Excel / CSV

The dataset contains hospital-related operational, financial, and patient information.

### Important Dataset Columns

| Column | Description |
|---|---|
| FAC_NO | Facility Number |
| FAC_NAME | Hospital Name |
| OP_STATUS | Operating Status |
| COUNTY_NAME | County Name |
| TYPE_HOSP | Type of Hospital |
| SIF_BEDS | Licensed Beds |
| STF_BEDS | Staffed Beds |
| AVL_BEDS | Available Beds |
| DIS_TOT | Total Discharges |
| NET_TOT | Net Revenue |
| GRIP_TOT | Gross Inpatient Revenue |
| GROP_TOT | Gross Outpatient Revenue |
| TOT_OP_EXP | Total Operating Expenses |
| DIS_MCAR | Medicare Discharges |
| DIS_MCAL | Medicaid Discharges |
| DIS_CNTY | County Discharges |
| DIS_THRD | Third-Party Discharges |
| DIS_OTH | Other Discharges |

*Note: Refer to the original dataset codebook for complete column definitions.*

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning, preparation, analysis, and KPI calculations |
| MySQL | Data storage, SQL queries, aggregations, and analysis |
| Tableau | Interactive dashboards and data visualization |
| Power BI | Business intelligence dashboards, DAX, and data modeling |
| GitHub | Project documentation and portfolio management |

### Technical Skills Demonstrated

- Data Cleaning and Transformation
- Exploratory Data Analysis (EDA)
- SQL Joins and Aggregations
- Subqueries and Common Table Expressions
- KPI Development
- Data Visualization
- Dashboard Development
- Business Intelligence
- Analytical Thinking and Problem-Solving

## 🔄 End-to-End Project Workflow

### 1. Data Collection & Understanding

- Imported the healthcare dataset.
- Reviewed the dataset structure and available columns.
- Understood the healthcare business metrics.
- Used the dataset codebook to identify the meaning of coded columns.

### 2. Data Cleaning & Preparation – Excel

- Inspected missing values and duplicate records.
- Reviewed column formats and data types.
- Prepared the dataset for analysis.
- Created calculated fields and relevant business metrics.
- Organized the data for further analysis and visualization.

### 3. SQL Analysis – MySQL

Imported the healthcare dataset into MySQL and performed analytical queries to extract meaningful information.

**SQL concepts used:**
- SELECT and WHERE
- GROUP BY and ORDER BY
- Aggregate Functions (SUM, AVG, COUNT, MAX, MIN)
- DISTINCT
- JOIN
- CASE WHEN
- Subqueries
- Data filtering and sorting

**Key SQL Analysis:**
- Total hospitals by city/county.
- Hospital count by operating status.
- Hospital distribution by type.
- Top 10 hospitals by Medicare discharges.
- Top 10 hospitals by available beds.
- Hospital-wise staffed beds and total discharges.
- Net revenue and operating margin analysis.
- Hospital financial performance comparisons.

### 4. Tableau Dashboards

Developed interactive dashboards to analyze healthcare performance from multiple perspectives.

**Dashboard 1 – Hospital Overview**
- Total Hospital Count
- Operating and Closed Hospitals
- Hospital Distribution by County
- Hospital Distribution by Type
- Hospital Status Analysis

**Dashboard 2 – Bed Utilization**
- Licensed Beds
- Staffed Beds
- Available Beds
- Bed Utilization Analysis
- Hospital-wise Bed Capacity

**Dashboard 3 – Patient Utilization**
- Total Discharges
- Patient Days
- Patient Visits
- Payer-wise Discharge Analysis
- Patient Utilization Trends

**Dashboard 4 – Financial Performance**
- Gross Patient Revenue
- Net Revenue
- Operating Expenses
- Operating Result
- Operating Margin
- Top Hospitals by Net Revenue

**Interactive Features:**
- Hospital Type Filters
- County Filters
- Year Filters
- Hospital Comparison
- Top Hospital Analysis

### 5. Power BI Dashboards

Developed interactive Power BI dashboards to provide a comprehensive view of healthcare operations and financial performance.

**Key implementation areas:**
- Data Modeling
- Power Query
- DAX Measures
- KPI Cards
- Interactive Slicers
- Charts and Tables
- Cross-filtering and Interactive Visualizations

**Key Business Metrics:**
- Total Hospitals
- Total Licensed Beds
- Total Staffed Beds
- Total Available Beds
- Total Patient Discharges
- Gross Patient Revenue
- Net Revenue
- Total Operating Expenses
- Operating Result
- Operating Margin %

## 📊 Key Business Metrics & Formulas

The following metrics were used to evaluate hospital operational and financial performance.

| KPI | Calculation |
|---|---|
| Gross Patient Revenue | GRIP_TOT + GROP_TOT |
| Operating Revenue | NET_TOT + OTH_OP_REV |
| Operating Result | Operating Revenue − TOT_OP_EXP |
| Operating Margin % | (Operating Result / Operating Revenue) × 100 |
| Net-to-Gross Revenue % | (Net Revenue / Gross Patient Revenue) × 100 |
| Bed Utilization Proxy % | ((Licensed Beds − Available Beds) / Licensed Beds) × 100 |

*These are analytical definitions used in the project. The bed utilization proxy is an estimate based on the available dataset fields, not a direct measure of occupied beds.*

## 💡 Business Questions Answered

1. How many hospitals are included in the dataset?
2. How many hospitals are currently operating or closed?
3. Which counties have the highest number of hospitals?
4. What is the distribution of hospitals by type?
5. How many licensed, staffed, and available beds are there?
6. Which hospitals have the highest available bed capacity?
7. Which hospitals have the highest patient discharges?
8. What is the distribution of discharges across different payer categories?
9. Which hospitals generate the highest net revenue?
10. What are the operating expenses of hospitals?
11. Which hospitals have the highest operating margins?
12. How does financial performance vary across hospital types?
13. How can hospital operational and financial performance be compared?

## 📈 Key Insights & Analytical Outcomes

The project enables stakeholders to:

- Understand hospital distribution and operating status.
- Identify differences between licensed, staffed, and available bed capacity.
- Evaluate patient discharge patterns across payer categories.
- Identify hospitals generating higher revenue.
- Compare hospital revenue against operating expenses.
- Evaluate operating margins to understand financial performance.
- Explore hospital performance through interactive filters and dashboards.

Actual numerical findings should be added after validating the final dashboard results.

## 🚀 Project Outcome

Successfully developed an end-to-end Healthcare Analytics project by integrating Excel, MySQL, Tableau, and Power BI.

This project demonstrates practical data analytics skills, from raw data preparation and SQL-based analysis to interactive dashboard development and business performance evaluation.

## 👨‍💻 Author

**Shaik Subhahan Vali**

Aspiring Data Analyst | Business Analyst

**Technical Skills:** Excel | SQL | Power BI | Tableau | Data Analytics

## ⭐ Support

If you find this project useful, feel free to explore the repository and give it a star!
