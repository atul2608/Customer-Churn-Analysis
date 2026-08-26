# Customer_Churn_Analysis

## Project Overview

This project presents an end-to-end **Customer Churn Analysis** for an OTT subscription platform.

The objective is to analyze customer, subscription, and support data to understand **why customers churn, which customer segments are at higher risk, and how churn impacts business revenue and customer lifetime value (CLTV).**

The project combines **SQL and Python** to extract, clean, transform, analyze, and visualize customer data and convert analytical findings into actionable business recommendations.

---

##  Business Problem

Customer churn is one of the major challenges for subscription-based businesses.

The business wants to understand:

* Which customers are more likely to churn?
* Which subscription plans have higher churn?
* Does contract type influence customer churn?
* Which locations have higher churn?
* What is the financial impact of customer churn?
* Is there a relationship between customer support escalations and churn?
* Which customers should be prioritized for retention?

---

## Project Objectives

The key objectives of this project are:

* Analyze the overall customer churn rate.
* Measure customer retention.
* Compare churn across different subscription and contract types.
* Analyze customer tenure and churn behavior.
* Identify high-risk customer segments.
* Measure revenue loss caused by churn.
* Analyze customer support complaints and escalations.
* Calculate important business KPIs.
* Generate data-driven customer retention strategies.

---

##  Tech Stack

| Technology           | Purpose                                 |
| -------------------- | --------------------------------------- |
| **Python**           | Data analysis and processing            |
| **SQL**              | Data extraction and relational analysis |
| **SQLite**           | Database management                     |
| **Pandas**           | Data cleaning and manipulation          |
| **NumPy**            | Numerical analysis and calculations     |
| **Matplotlib**       | Data visualization                      |
| **Seaborn**          | Statistical visualization               |
| **Jupyter Notebook** | Analysis and documentation              |

---

##  Database Structure

The project uses a relational database named:

`customer_churn`

### Customer Table — `db_customer`

Contains customer demographic information.

**Key columns:**

* `customerid`
* `name`
* `country`
* `state`
* `gender`
* `dob`
* `interests`
* `pincode`

### 2️ Subscription Table — `db_subscription`

Contains subscription, contract, pricing, churn and CLTV information.

**Key columns:**

* `customerid`
* `subscription_start_date`
* `subscription_type`
* `renewal_date`
* `plan_type`
* `contract_type`
* `cancellation_date`
* `cancellation_reason`
* `monthly_charges`
* `cltv`
* `churn_score`

###  Support Table — `db_support`

Contains customer support and complaint information.

**Key columns:**

* `customerid`
* `complaint_date`
* `escalations`
* `csat_score`
* `comment`

The three tables are connected using `customerid`, allowing customer, subscription and support behavior to be analyzed together.

---

## 🔄 Project Workflow

```text
                    ┌─────────────────────┐
                    │   SQL Database      │
                    │   customer_churn    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Data Extraction   │
                    │   SQL + SQLite      │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    Data Cleaning    │
                    │ Pandas + NumPy      │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Feature Engineering │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │       EDA           │
                    │ GroupBy / Pivot     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ KPI & Churn Analysis│
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Data Visualization  │
                    │ Matplotlib/Seaborn  │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Business Insights   │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Retention Strategy  │
                    └─────────────────────┘
```

---

## 🧹 Data Cleaning

The data preparation process included:

* Checking and correcting data types
* Renaming columns where required
* Selecting relevant columns
* Performing data quality checks
* Identifying and handling missing/null values
* Preparing data for analysis

---

## ⚙️ Feature Engineering

New analytical features were created to support customer churn analysis, including:

* Customer tenure
* Churn indicators
* Churn rate metrics
* Customer aging
* Revenue-related metrics
* Customer risk segmentation

The project roadmap specifically includes calculating tenure, churn rates and customer aging as part of feature engineering.

---

## 📊 Key Business KPIs

The following KPIs were calculated during the analysis:

| KPI                                 | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
| **Churn Rate**                      | Churned customers / Total customers                          |
| **Retention Rate**                  | 1 − Churn Rate                                               |
| **ARPU**                            | Average revenue generated per active customer                |
| **Average Customer Tenure**         | Average duration of customer subscription                    |
| **Revenue at Risk**                 | Monthly revenue associated with high-risk customers          |
| **Escalation Rate**                 | Customer support escalation percentage                       |
| **Average Complaints per Customer** | Average complaint volume per customer                        |
| **Churn by Plan Type**              | Churn rate across subscription plans                         |
| **Churn by State**                  | Geographic churn comparison                                  |
| **Escalation → Churn**              | Comparison of churn among customers with/without escalations |

These metrics are based on the KPI definitions provided in the project report.

---

# 🔍 Key Findings

## 1. Overall Churn

The overall customer churn rate was:

**28.6%**

while the retention rate was:

**71.4%**

This indicates that a significant portion of the customer base was lost during the analyzed period.

---

## 2. Monthly vs Annual Contract Churn

One of the strongest findings was the significant difference between monthly and annual contracts.

| Contract Type | Churn Rate |
| ------------- | ---------: |
| **Monthly**   |  **55.6%** |
| **Annual**    |   **8.3%** |

Monthly-contract customers showed substantially higher churn than annual-contract customers.

This highlights an opportunity to encourage suitable monthly customers to migrate toward longer-term contracts.

---

## 3. Revenue Impact

The analysis identified measurable financial impact from customer churn:

* **Total Revenue:** 395
* **Revenue Loss due to Churn:** 74
* **Revenue Loss:** 18%
* **CLTV Lost:** 2,047

These figures demonstrate that churn is not only a customer-retention problem but also a direct revenue and lifetime-value problem.

---

## 4. Geographic Churn Pattern

**Karnataka** was identified as the most affected state in the analyzed dataset.

This suggests that regional factors should be investigated further, including:

* Pricing changes
* Customer complaints
* Technical issues
* Product experience
* Competitive pressure

---

## 5. Churn by Subscription Plan

The **Basic subscription plan** accounted for the highest number of churned customers.

Further analysis of pricing, plan features and customer expectations could help understand the reason behind this pattern.

---

## 6. Churn Spike

The analysis identified **September 2024** as the month with the highest observed churn.

This creates an opportunity to investigate whether any pricing, product, technical or competitive changes occurred around that period.

---

# 💡 Business Recommendations

Based on the analysis, the following actions are recommended:

### 1. Contract Migration Strategy

Target suitable high-risk monthly subscribers with offers encouraging migration to annual plans.

### 2. High-Risk Customer Prioritization

Prioritize customers with **High and Medium churn risk**, especially those with higher customer lifetime value.

### 3. Investigate Karnataka Churn

Conduct a deeper investigation into Karnataka to identify potential regional causes of elevated churn.

### 4. Investigate September 2024

Review pricing, product changes, technical issues and customer complaints around September 2024.

### 5. Customer Support Analysis

Analyze complaints and support escalations among churned customers to identify potential service-related churn drivers.

### 6. Targeted Retention Campaigns

Use personalized:

* Email campaigns
* SMS campaigns
* Customer support calls
* Retention offers

to engage high-risk customers before they churn.

These recommendations align with the action items identified in the project analysis.

---

# 📈 Business Value

This analysis helps a subscription business:

* Identify high-risk customer segments.
* Understand major churn patterns.
* Quantify revenue leakage.
* Identify contract-level retention opportunities.
* Prioritize customers for retention campaigns.
* Understand customer support and churn relationships.
* Support data-driven business decisions.

The project demonstrates how raw relational data can be transformed into actionable business insights through SQL and Python analytics.

---

# 📂 Suggested Project Structure

```text
ott-customer-churn-analysis/
│
├── data/
│   └── customer_churn.db
│
├── notebooks/
│   └── churn_analysis.ipynb
│
├── sql/
│   └── churn_analysis.sql
│
├── visualizations/
│   └── charts/
│
├── reports/
│   └── churn_analysis_report.pdf
│
├── requirements.txt
├── README.md
└── .gitignore
```

> **Note:** Update this structure according to the actual files uploaded to the repository.

---

# ▶️ How to Run the Project

## 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ott-customer-churn-analysis.git
```

## 2. Navigate to the Project

```bash
cd ott-customer-churn-analysis
```

## 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

## 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the analysis notebook and run the cells sequentially.

---

# 🚀 Future Improvements

The project can be further extended by:

* Building an interactive **Power BI dashboard**
* Developing a machine learning-based churn prediction model
* Creating automated customer risk scoring
* Building customer lifetime value prediction
* Implementing automated retention alerts
* Performing cohort-based retention analysis
* Adding deeper customer segmentation

---

# 📌 Project Highlights

```text
✔ End-to-End Data Analytics Project
✔ SQL + Python Integration
✔ Relational Database Analysis
✔ Data Cleaning & Feature Engineering
✔ Exploratory Data Analysis
✔ Customer Churn Analysis
✔ Revenue Impact Analysis
✔ Customer Risk Segmentation
✔ Business KPI Analysis
✔ Actionable Retention Recommendations
```

---

# 👨‍💻 Author

**Atul Anand**

**Aspiring Data Analyst**

### Skills

`Python` • `SQL` • `Power BI` • `Excel` • `Pandas` • `NumPy` • `Data Visualization`


