# 📉 Churnshield Analytics — End-to-End SQL + Python + Power BI Project

## 📘 Project Overview

Customer Churn Analytics is an end-to-end data analytics project focused on understanding why customers leave a telecom service and identifying ways to improve customer retention.

The project covers the complete analytics process, from importing raw data into SQL Server and cleaning and transforming it using SQL and Python, to exploring churn patterns and building interactive Power BI dashboards with DAX measures.

---

## 🎯 Objectives

1. Identify the key factors contributing to customer churn.
2. Segment customers based on their churn risk.
3. Analyze customer behavior and usage patterns.
4. Support proactive customer retention strategies.

---

## 🧩 Project Architecture

| Component | Technology | Description |
|---|---|---|
| Raw Dataset | Excel | Customer-level telecom data used for analysis. |
| Data Storage | SQL Server | Stores and organizes customer data in a structured format. |
| Data Cleaning & Validation | SQL + Python | Handles missing values, validates data, and prepares it for analysis. |
| Exploratory Data Analysis (EDA) | Python Libraries | Explores customer behavior and identifies patterns related to churn. |
| Data Modeling | SQL Server | Creates aggregated datasets and prepares data for further analysis. |
| Visualization Layer | Power BI | Presents interactive dashboards and key performance indicators. |
| Advanced Calculations | DAX | Calculates dynamic churn rates and segment-level metrics. |

---

## 🔄 End-to-End Workflow

### 1. Data Ingestion (Excel → SQL Server)

Imported the raw customer dataset into SQL Server and organized the data for further analysis.

The initial analysis covered:
- Churn rate calculations.
- Customer tenure grouping.
- Contract-based customer segmentation.
- Payment method aggregation.
- State-wise churn analysis.
- Service usage breakdown.

SQL was used to prepare the data for visualization and reporting.

### 2. Data Transformation (SQL)

Used SQL to transform the customer data and prepare it for analysis.

The key tasks included:
- Calculating churn rates across customer segments.
- Grouping customers based on tenure.
- Analyzing churn across different contract types.
- Aggregating churn data by payment method.
- Comparing churn rates across states.
- Examining customer service usage patterns.

### 3. Exploratory Data Analysis (Python)

Used Python to explore the dataset and better understand the factors associated with customer churn.

The EDA covered:
- Distribution analysis of customer attributes.
- Relationship between customer tenure and churn.
- Impact of contract types on customer attrition.
- Churn trends across different services.
- Identification of early-tenure churn patterns.

### 4. Business Intelligence & Visualization (Power BI)

Developed interactive dashboards to track customer churn and understand customer behavior across different segments.

**Key Performance Indicators (KPIs)**

- **Total Customers:** Provides an overview of the overall customer base.
- **New Joiners:** Helps track customer acquisition and growth.
- **Total Churn:** Shows the number of customers who have left the service.
- **Churn Rate (%):** Measures the proportion of customers leaving and helps assess customer retention.

**Demographic Insights**
- Gender-wise churn rate analysis.
- Age-group-wise churn rate analysis.

**Account Information**
- Churn analysis by payment method.
- Impact of contract types on churn.
- Customer segmentation based on tenure.

**Churn Distribution**
- Breakdown of churn by category.
- Interactive tooltips for exploring churn reasons in greater detail.

**Service Usage Analysis**
- Churn rate comparison across internet types.
- Analysis of additional services and their contribution to total churn.

---

## 🧠 Key Analytical Findings

1. Customers on month-to-month contracts exhibit the highest churn rates.
2. Customers with less than 12 months of tenure are more vulnerable to churn.
3. Fiber optic users show higher churn behavior.
4. Certain payment methods are associated with higher customer attrition.
5. Geographic analysis reveals regional concentrations of customer churn.

---

## 📊 Business Value & Potential Impact

### 1. Reducing Early-Tenure Churn

Targeted retention campaigns for customers with less than 12 months of tenure could potentially reduce churn by **10–14%**.

### 2. Contract Optimization Strategy

Encouraging customers to choose long-term contracts could potentially reduce churn within month-to-month customer segments by **10–15%**.

### 3. Service-Based Retention Improvements

Addressing fiber-related service issues could potentially lower churn in that segment by **6–9%**.

### 4. Improving Geographic Targeting

Focusing retention campaigns on the top five high-churn states could potentially improve marketing ROI by **12–18%**.

### 5. Revenue Protection

Even a **3–5% reduction in churn** could help increase customer lifetime value, reduce customer replacement and acquisition costs, and stabilize recurring revenue streams.