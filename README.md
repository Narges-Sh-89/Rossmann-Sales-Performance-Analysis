# Rossmann Retail Sales Analytics Project

An end-to-end retail analytics project built to analyze sales performance, promotion effectiveness, and store-level performance using SQL Server and Power BI.

The project transforms raw retail data into a business-ready analytical model through a structured ETL pipeline and delivers interactive dashboards for business analysis and decision support.

---

# 🏗️ Data Warehouse Architecture

This project implements a layered Data Warehouse architecture using SQL Server and follows a Medallion approach:


Each layer has a dedicated responsibility to improve data quality, maintain scalability, and provide reliable analytical data for BI reporting.

---

# 🥉 Stage Layer

The Stage layer is responsible for raw data ingestion from CSV source files.

Key characteristics:

- Raw data ingestion layer
- Flexible schema handling
- Original source data preservation
- Designed for controlled data loading before transformation

---

# 🟤 Bronze Layer

The Bronze layer stores structured raw data after initial ingestion.

Key activities:

- Data type conversion
- Basic validation
- Source data preservation
- Safe data transformation using `TRY_CAST`

Applied data types include:

- INT
- BIT
- DATE
- DECIMAL
- VARCHAR

---

# ⚪ Silver Layer

The Silver layer performs data cleaning, validation, and business rule implementation.

Main activities:

- Data quality checks
- Missing value handling
- Invalid record filtering
- Categorical standardization
- Business rule enforcement

---

## Sales Data Cleaning

Invalid sales records were removed:

- Store was open (`IsOpen = 1`)
- Sales value was zero

Valid non-operational records were retained:

- Store was closed (`IsOpen = 0`)
- Sales value was zero

These records represent legitimate closed-store days.

---

## Standardization Examples

### Store Type

Standardized values:

- Type A
- Type B
- Type C
- Type D

### Assortment

Standardized values:

- Basic
- Extra
- Extended

### Holiday Classification

Standardized categories:

- No Holiday
- Public Holiday
- Easter Holiday
- Christmas Holiday

---

# 🟡 Gold Layer

The Gold layer contains business-ready analytical tables designed for Power BI reporting.

The final model follows a Star Schema:


---

# Dimension Tables

## Dim_Date

Contains calendar attributes:

- Date
- Year
- Quarter
- Month
- ISO Week Number
- Day information
- Weekend indicator

---

## Dim_Store

Contains store-level attributes:

- Store type
- Assortment
- Competition information
- Promotion configuration

---

# Fact Table

## Fact_Sales

Contains daily retail transactions:

- Sales
- Customers
- Promotion indicators
- Holiday indicators

Primary Key:

---

# 📦 Analytical Domains

## Sales Analytics

Analyzes:

- Sales trends over time
- Monthly performance
- Year-over-Year growth
- Month-over-Month growth
- Sales contribution by store type

---

## Promotion Analytics

Analyzes:

- Promotion effectiveness
- Promotion lift
- Promo vs Non-Promo performance
- Promo2 participation impact

---

## Store Performance Analytics

Analyzes:

- Store type performance
- Sales efficiency
- Customer volume
- Customer value
- Top-performing stores

---

# ⚙️ ETL Process

The ETL pipeline is implemented using SQL Server Stored Procedures.

Workflow:

1. Load raw CSV files using `BULK INSERT`
2. Store source data in Stage layer
3. Transform data into Bronze layer
4. Apply cleaning rules in Silver layer
5. Standardize business attributes
6. Load analytical tables into Gold layer
7. Validate loading results
8. Track row counts
9. Measure execution time
10. Handle failures using `TRY...CATCH`
11. Maintain re-runnable ETL execution

---

# ETL Challenges & Solutions

## Handling Source CSV Inconsistencies

Some source files contained formatting issues affecting ingestion.

Solution:

- Used a staging layer for controlled ingestion
- Preserved raw data before transformation
- Applied validation during downstream processing

---

# 🧹 Data Cleaning & Standardization

Implemented transformations:

- NULL handling
- Character cleaning
- Boolean normalization
- Categorical standardization
- Safe type conversion
- Business rule implementation

---

# 📊 Data Quality Validation

Before Power BI consumption, the Gold layer was validated through:

## Row Count Validation

Compared records between transformation layers.

## Primary Key Validation

Verified:

- Unique store records
- Unique `(Store, SalesDate)` combinations

## NULL Validation

Checked critical fields:

- Store
- SalesDate
- Sales
- Customers

## Referential Integrity

Validated relationships:

- Fact Sales → Dim Store
- Fact Sales → Dim Date

## Business Rule Validation

Confirmed:

- No open stores with zero sales
- Closed-store zero sales records correctly maintained

---

# 📈 Power BI Analytics

The analytical model was used to build interactive dashboards:

---

## Executive Overview

Provides high-level business performance monitoring:

- Total Sales
- Total Customers
- Active Stores
- Sales Trends
- Store Type Contribution

---

## Sales Analysis

Focuses on sales behavior:

- Monthly Sales Trend
- YoY Growth
- MoM Growth
- Sales Contribution Analysis

---

## Promotion Analysis

Evaluates promotional effectiveness:

- Promotion Lift
- Promotion Performance Over Time
- Promo vs Non-Promo Analysis
- Promo2 Participation Analysis

---

## Store Performance Analysis

Analyzes store efficiency:

- Store Type Performance Comparison
- Average Sales per Store
- Average Customers per Store
- Average Sales per Customer
- Top Performing Stores

---

# 🧠 Business Insights

The project enables analysis of questions such as:

- Which store types generate the highest sales?
- Are high-performing stores driven by customer volume or customer spending?
- Do promotions significantly improve sales performance?
- Does Promo2 participation lead to better store performance?
- Which stores contribute the most to overall revenue?

---

# 🛠️ Skills Demonstrated

- SQL Server
- Advanced SQL Querying
- ETL Pipeline Development
- Medallion Architecture
- Data Warehousing Concepts
- Stored Procedure Development
- Data Cleaning & Transformation
- Data Quality Validation
- Star Schema Modeling
- Power BI Dashboard Development
- DAX Measures
- Business Analytics

---

# 🔮 Future Enhancements

Potential improvements:

- Sales forecasting model
- Advanced predictive analytics
- Incremental loading strategy
- Automated ETL scheduling
- Additional business scenarios and what-if analysis

---

# 📌 Key Design Principles

- Separation of raw, transformation, and analytical layers
- Clear responsibility for each ETL stage
- Reliable and re-runnable data pipelines
- Business-oriented analytical modeling
- Data-driven decision support

---

# 📂 Dataset

**Rossmann Store Sales Dataset**

Source:

Kaggle – Rossmann Store Sales

