# 🏦 Bank Risk & Revenue Intelligence Platform

A complete banking analytics dashboard designed to help financial institutions identify credit risk, monitor customer behavior, detect churn risk, track operational issues, and protect revenue.

This end-to-end Business Intelligence project was built using:

**SQL → Python → Power BI**

---

## 🔗 Live Dashboard

[View Dashboard](https://app.powerbi.com/groups/me/reports/5a0aa049-1405-4b79-9e1f-bd5f3ea94989/fb9d7f729787b7076468?experience=power-bi)

---

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-yellow?style=for-the-badge\&logo=powerbi)
![SQL](https://img.shields.io/badge/Database-SQL%20Server-blue?style=for-the-badge\&logo=microsoftsqlserver)
![Python](https://img.shields.io/badge/Language-Python-green?style=for-the-badge\&logo=python)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

---

## 📌 Project Overview

This project is a complete **Banking Risk Analytics System** built to analyze customer risk, churn behavior, operational performance, and revenue impact.

The project starts with raw banking datasets related to credit risk and customer churn. These datasets were cleaned, transformed, and modeled using SQL Server. Python was then used for feature engineering and basic machine learning-style scoring logic to create meaningful business features such as churn probability, customer value score, debt pressure score, and predicted CLTV.

The final output is an interactive **Power BI dashboard** that allows users to analyze:

* Credit risk
* Customer behavior
* Churn probability
* Operational risk
* Revenue impact (CLTV)

---

## 🗂️ Project Workflow

**Raw Data → SQL Cleaning → Python Feature Engineering/Basic ML → Power BI Dashboard**

---

## 🛤️ Project Roadmap

![Project Roadmap](images/Diagram.png)

---

## 🛠️ Tools & Technologies

| Tool        | Purpose                                                      |
| ----------- | ------------------------------------------------------------ |
| SQL Server  | Data cleaning, joins, views                                  |
| Python      | Feature engineering, basic ML scoring, customer segmentation |
| Power BI    | Dashboard & visualization                                    |
| Power Query | Minor data transformation                                    |
| DAX         | KPI & business calculations                                  |

---

## 📁 Dataset

This project uses two main datasets:

### 1. Credit Risk Dataset

* Customer loan data
* Income, credit, debt
* Default target

### 2. Customer Churn Dataset

* Customer activity
* Balance, tenure
* Churn status

---

## 🔷 Step 1: SQL Work

### What I did in SQL

* Imported multiple raw tables
* Cleaned null values
* Fixed data types
* Handled missing values
* Removed duplicates
* Created joins between datasets

### 🧱 SQL Views Created

* vw_clean_application
* vw_bureau_customer_summary
* vw_bank_customer_mapping

### 📌 Important Columns

* Customer ID
* Income
* Credit amount
* Loan ratio
* Debt ratio
* Overdue days
* Credit utilization
* Default target

### 🧮 SQL Calculated Features

* Debt-to-credit ratio
* Loan-to-income ratio
* Overdue flags
* Risk indicators

---

## 🟡 Step 2: Python Work

### Input

* SQL output (cleaned data)

### Basic ML / Scoring Logic Used

Python was used to create customer-level risk and value indicators using feature engineering, business rules, and basic machine learning-style scoring logic.

The goal was to move beyond simple reporting and create analytical features that could support better decision-making in Power BI.

### ML-Based Features Created

* churn_probability
* default_probability
* debt_pressure_score
* customer_value_score
* predicted_cltv_12m
* customer_value_segment
* churn_risk_tier
* credit_risk_tier

These features helped identify risky customers, high-value customers, churn-prone customers, and customers contributing to revenue at risk.

### Feature Engineering Logic

* Combined income, credit, and behavior
* Created scoring models
* Built segmentation (Low / Medium / High / Premium)

### Output

* Final dataset **final_bank_ml_scores** for Power BI

---

## 🧩 Data Model (Power BI)

### Fact Table

* vw_bank_customer_mapping
* vw_customer_behavior_summary
* final_bank_ml_scores

### Key Fields

* Customer ID
* CLTV
* Churn probability
* Risk tier
* Utilization
* Delay

---

## 📊 DAX Measures

I created **DAX measures**, including:

* Total Customers
* Default Rate
* Churn Rate
* Risk Adjusted CLTV
* Revenue at Risk
* Safe Revenue %
* Portfolio Health Score
* Operational Risk Score

---

# 📊 Dashboard Pages

---

## 🟦 Page 1 — Strategic Banking Overview

**Purpose:**
Provides a high-level view of customer risk, churn, revenue exposure, and overall portfolio health.

**KPIs:**

* Total Customers
* Default Rate
* Churn Rate
* Risk Adjusted CLTV
* Portfolio Health Score

---

## 🟥 Page 2 — Credit Risk Intelligence

**Purpose:**
Analyzes credit risk patterns, loan exposure, and default-related indicators.

**Key Insights:**

* Higher loan burden is strongly connected with default risk
* Lower income groups show greater credit pressure

---

## 🟨 Page 3 — Behavioral Risk Analytics

**Purpose:**
Detects early warning signals using customer behavior and payment patterns.

**Key Insights:**

* Payment delays increase customer risk levels
* High credit utilization is linked with higher default probability

---

## 🟪 Page 4 — Customer Churn & Retention

**Purpose:**
Identifies customers who are more likely to leave and helps prioritize retention efforts.

**Key Insights:**

* Inactive users show higher churn probability
* Some high-value customers are also exposed to churn risk

---

## 🟩 Page 5 — Operational Risk & Monitoring

**Purpose:**
Monitors payment delays, utilization pressure, and operational risk indicators.

**Key Insights:**

* Over-utilized customers show the highest financial stress
* Delay patterns increase across the customer lifecycle

---

## 🟦 Page 6 — Revenue, CLTV & Customer Value

**Purpose:**
Measures customer lifetime value, revenue exposure, and business impact.

**Key Insights:**

* A significant portion of revenue is exposed to churn and risk
* High-value customers require focused monitoring and retention

---

## 🧠 Page 7 — Executive Insights & Recommendations

**Purpose:**
Converts dashboard findings into business actions and strategic recommendations.

Includes:

* Summary of all pages
* Key findings
* Business actions

---

## 📸 Dashboard Preview

### 🔹 Strategic Banking Overview

![Strategic Banking Overview](images/Strategic_Banking_Overview.png)

### 🔹 Credit Risk Intelligence

![Credit Risk Intelligence](images/Credit_Risk_Intelligence.png)

### 🔹 Behavioral Risk Analytics

![Behavioral Risk Analytics](images/Behavioral_Risk_Analytics.png)

### 🔹 Customer Churn & Retention

![Customer Churn & Retention](images/Customer_Churn_and_Retention.png)

### 🔹 Operational Risk & Monitoring

![Operational Risk & Monitoring](images/Operational_Risk_and_Monitoring.png)

### 🔹 Revenue, CLTV & Customer Value

![Revenue, CLTV & Customer Value](images/Revenue_CLTV_and_Customer_Value.png)

### 🔹 Executive Insights & Recommendations

![Executive Insights & Recommendations](images/Executive_Insights_and_Recommendations.png)

---

---

## 💡 Key Business Insights

* High-risk customers can have a major impact on future revenue
* Loan burden is one of the strongest indicators of default risk
* Behavioral patterns can help identify risk before it becomes severe
* Inactive customers show higher churn probability
* Revenue loss is closely connected with high churn and high-risk segments

---

## 🧠 Skills Demonstrated

* SQL Data Cleaning
* Data Modeling
* Python Feature Engineering/ Basic ML
* DAX
* Power BI Dashboard Design
* Business Analysis
* Data Storytelling

---

## ✅ Project Outcome

This project demonstrates a complete banking analytics workflow, from raw data preparation to business-ready dashboarding.

It helps businesses:

* Identify risky customers
* Predict churn
* Monitor operations
* Protect revenue
* Improve decision-making

---

## 👨‍💻 About Me

**Sanil Shah**

📧 **Email:** [sanilshah4969@gmail.com](mailto:sanilshah4969@gmail.com)
🔗 **LinkedIn:** [Sanil Shah](https://www.linkedin.com/in/sanilshah-data/)
