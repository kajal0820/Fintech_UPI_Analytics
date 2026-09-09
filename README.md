# UPI Transaction Intelligence & Risk Analytics Platform

## 📌 Project Overview

**UPI Transaction Intelligence & Risk Analytics Platform** is an end-to-end Data Analytics project designed to analyze digital payment transactions from a fintech business perspective.

The project analyzes transaction performance, payment failures, customer behavior, merchant performance, geographic trends, and transaction risk to identify business opportunities and operational issues.

The analysis combines **Python, SQL, PostgreSQL, Power BI, DAX, and anomaly detection** to transform raw transaction data into actionable business insights.

---

## 🎯 Business Problem

A fintech company processes a large volume of UPI transactions but needs better visibility into:

* Transaction growth and GMV
* Payment success and failure rates
* Customer engagement and retention
* Merchant performance
* Geographic performance
* Fraud and transaction risk
* Unusual transaction patterns

The objective of this project is to answer key business questions and provide data-driven recommendations to improve payment performance, customer engagement, and risk monitoring.

---

## 🔎 Key Business Questions

### Transaction Performance

* How is transaction volume changing over time?
* What is the total transaction value (GMV)?
* What is the average transaction value?
* Which months and time periods generate the highest transaction activity?
* What are the month-over-month growth trends?

### Payment Performance

* What is the overall transaction success rate?
* Where are payment failures concentrated?
* Which banks have the highest failure rates?
* Which merchant categories experience more failures?
* What are the most common failure reasons?
* Why did transaction success rate change during a particular month?

### Customer Analytics

* How many unique customers use the platform?
* What percentage of customers become repeat users?
* What is the distribution of new vs returning customers?
* Which customer segments generate the highest transaction value?
* How frequently do customers transact?
* What does customer retention look like across cohorts?

### Merchant & Geographic Analytics

* Which merchant categories generate the highest GMV?
* Which merchants process the highest transaction volumes?
* Which states generate the most transaction value?
* Which regions have lower payment success rates?
* Are there geographic areas with elevated risk?

### Risk Analytics

* What is the overall fraud rate?
* What is the total value of fraudulent transactions?
* Which banks, merchants, states, and transaction types have higher fraud rates?
* Are fraud events concentrated during specific time periods?
* Which transactions exhibit unusual behavior?

---

## 🛠️ Tech Stack

| Area               | Tools                     |
| ------------------ | ------------------------- |
| Programming        | Python                    |
| Data Manipulation  | Pandas, NumPy             |
| Data Visualization | Matplotlib, Seaborn       |
| Database           | PostgreSQL                |
| Querying           | SQL                       |
| BI & Dashboarding  | Power BI                  |
| BI Calculations    | DAX                       |
| Machine Learning   | Scikit-learn              |
| Anomaly Detection  | Isolation Forest          |
| Development        | Jupyter Notebook, VS Code |
| Version Control    | Git & GitHub              |

---

## 📊 Dataset

The project uses a synthetic UPI transaction dataset containing approximately **250,000 transaction records** across 2024.

The dataset contains transaction-level, customer-level, merchant-level, payment infrastructure, geographic, temporal, and fraud-related attributes.

### Major data categories

**Transaction**

* Transaction ID
* Timestamp
* Transaction type
* Transaction amount
* Transaction status
* Failure reason

**Customer**

* User ID
* Age group
* Signup date
* Customer type
* Transaction number

**Merchant & Payment Infrastructure**

* Merchant ID
* Merchant category
* Sender bank
* Receiver bank
* Device type
* Network type

**Risk & Time**

* Fraud flag
* Hour of day
* Day of week
* Weekend indicator
* Transaction month

---

# 🔄 Project Workflow

```text
Raw Transaction Data
        │
        ▼
Data Understanding
        │
        ▼
Data Quality Assessment
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ├───────────────┐
        ▼               ▼
     Python            PostgreSQL
     EDA               SQL Analysis
        │               │
        └───────┬───────┘
                ▼
          Power BI Dashboard
                │
                ▼
       Anomaly Detection
                │
                ▼
     Business Insights
                │
                ▼
        Recommendations
```

---

# 🧹 1. Data Quality Assessment

Before performing analysis, the dataset was evaluated for:

* Missing values
* Duplicate records
* Duplicate transaction IDs
* Invalid transaction amounts
* Invalid transaction statuses
* Invalid fraud flags
* Invalid transaction types
* Timestamp validity
* Time-derived field consistency
* Customer identifier consistency
* Merchant identifier consistency
* Failure reason consistency
* Customer signup-date consistency

### Data Quality Finding

The raw `signup_date` field contained multiple signup dates for some customers.

Instead of using the inconsistent field directly for cohort analysis, customer-level acquisition is derived using transaction history.

The **first observed transaction date** is used as the basis for customer lifecycle and cohort analysis.

---

# 🧹 2. Data Cleaning

The cleaning process includes:

* Standardizing column names
* Converting dates and timestamps to appropriate data types
* Converting transaction amounts to numeric format
* Handling missing failure reasons
* Creating a cleaned customer signup date
* Rechecking missing values
* Rechecking duplicate transactions
* Validating critical identifiers

The cleaned dataset is saved separately from the raw dataset to preserve data lineage.

---

# ⚙️ 3. Feature Engineering

Additional analytical features are created from the cleaned transaction data.

### Transaction Features

* Transaction date
* Transaction month
* Transaction year
* Success flag
* Failure flag
* Fraud amount
* Transaction amount bucket

### Time Features

* Hour category
* Day of week
* Weekend indicator

### Customer Features

* First transaction date
* First transaction month
* Calculated transaction number
* New vs returning customer
* Customer tenure

### Future Analytical Features

* Cohort month
* RFM scores
* Customer segments
* Anomaly score
* Anomaly flag

---

# 📈 4. Exploratory Data Analysis

Python will be used to investigate transaction behavior and identify patterns.

### Transaction Analysis

* Daily transaction volume
* Monthly transaction volume
* Monthly GMV
* Average transaction value
* MoM growth
* Transaction amount distribution
* Peak transaction periods

### Payment Analysis

* Success rate
* Failure rate
* Failure reasons
* Bank-level performance
* Merchant-category failure rates
* Time-based failure patterns

### Customer Analysis

* Customer frequency
* New vs returning users
* Customer transaction distribution
* Customer value analysis
* Customer segmentation

### Merchant Analysis

* Top merchants by transaction volume
* Top merchants by GMV
* Average transaction value
* Merchant success rate
* Merchant failure rate

### Geographic Analysis

* Transaction volume by state
* GMV by state
* Success rate by state
* Fraud rate by state

---

# 🗄️ 5. SQL & PostgreSQL Analysis

The cleaned and feature-engineered data will be loaded into PostgreSQL for business-oriented SQL analysis.

Key SQL concepts used include:

* Aggregations
* GROUP BY
* CASE statements
* CTEs
* Window functions
* Date functions
* Ranking
* Subqueries
* Conditional aggregation
* Customer-level analysis

### Planned SQL Analysis

```text
01_monthly_transaction_trend.sql
02_payment_success_failure_analysis.sql
03_failure_reason_analysis.sql
04_bank_performance.sql
05_customer_retention.sql
06_new_vs_returning_customers.sql
07_cohort_analysis.sql
08_merchant_performance.sql
09_geographic_performance.sql
10_fraud_analysis.sql
```

---

# 📊 6. Power BI Dashboard

The Power BI dashboard will convert the analytical results into an interactive business intelligence solution.

## Dashboard 1 — Executive Overview

Key KPIs:

* Total Transactions
* Total GMV
* Average Transaction Value
* Success Rate
* Failure Rate
* Fraud Rate

Visuals:

* Monthly transaction trend
* Monthly GMV trend
* Transaction type distribution
* Transaction status distribution
* Top merchant categories

---

## Dashboard 2 — Payment Performance

Focus:

* Success/failure analysis
* Failure reasons
* Bank performance
* Merchant category performance
* Time-based failure trends

Users will be able to identify where payment performance is deteriorating.

---

## Dashboard 3 — Customer Intelligence

Focus:

* Total customers
* New vs returning customers
* Repeat customer rate
* Transaction frequency
* Customer segments
* Cohort retention

---

## Dashboard 4 — Merchant & Geographic Performance

Focus:

* Merchant category performance
* Top merchants
* State-level GMV
* State-level transactions
* Regional success rates
* Regional fraud rates

---

## Dashboard 5 — Risk & Anomaly Monitoring

Focus:

* Fraud transactions
* Fraud GMV
* Fraud rate
* High-risk merchants
* High-risk regions
* Anomalous transactions

---

# 🤖 7. Anomaly Detection

An advanced component of the project uses **Isolation Forest** to identify unusual transaction behavior.

The goal is not to claim that every anomaly is fraudulent.

Instead, the model identifies transactions that differ significantly from normal transaction patterns.

Potential model features include:

* Transaction amount
* Hour of day
* Transaction frequency
* Merchant activity
* Customer transaction behavior
* Transaction type
* Network/device characteristics

The resulting anomaly score and anomaly flag will be analyzed alongside the existing fraud indicator.

### Key distinction

```text
Fraudulent transaction ≠ necessarily anomalous transaction

Anomalous transaction ≠ necessarily fraudulent transaction
```

This allows the analysis to support **risk investigation and monitoring** rather than making unsupported fraud predictions.

---

# 💡 Business Insights

The final project will identify insights across:

### Growth

* Transaction and GMV trends
* Monthly growth
* High-performing periods

### Operations

* Payment success and failure patterns
* Bank performance
* Failure reasons

### Customers

* Repeat usage
* Customer retention
* High-value segments
* Cohort behavior

### Merchants

* High-performing categories
* High-volume merchants
* High-failure merchants

### Geography

* High-value regions
* Underperforming regions
* Regional risk patterns

### Risk

* Fraud concentration
* Fraudulent GMV
* Unusual transaction behavior

---

# 🎯 Business Recommendations

Based on the analytical findings, recommendations will focus on areas such as:

* Improving payment success rates
* Investigating high-failure banks or merchant categories
* Improving customer retention
* Targeting high-value customer segments
* Supporting high-performing merchant categories
* Monitoring high-risk regions and merchants
* Investigating anomalous transaction patterns

Recommendations will be based on **observed data patterns rather than assumptions**.

---

# 📁 Project Structure

```text
UPI-Transaction-Intelligence/
│
├── data/
│   ├── upi_fintech_raw_2024_250k.csv
│   ├── upi_fintech_cleaned_2024_250k.csv
│   └── upi_fintech_analysis_ready_2024_250k.csv
│
├── notebooks/
│   ├── 01_data_quality_assessment.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_feature_engineering.ipynb
│   └── 04_exploratory_data_analysis.ipynb
│
├── sql/
│   ├── 01_monthly_transaction_trend.sql
│   ├── 02_payment_success_failure_analysis.sql
│   ├── 03_failure_reason_analysis.sql
│   ├── 04_bank_performance.sql
│   ├── 05_customer_retention.sql
│   ├── 06_new_vs_returning_customers.sql
│   ├── 07_cohort_analysis.sql
│   ├── 08_merchant_performance.sql
│   ├── 09_geographic_performance.sql
│   └── 10_fraud_analysis.sql
│
├── powerbi/
│   └── UPI_Transaction_Intelligence.pbix
│
├── reports/
│   ├── data_quality_report.csv
│   └── business_insights.md
│
├── README.md
└── requirements.txt
```

---

# 🚀 Key Skills Demonstrated

This project demonstrates practical experience in:

* Data cleaning
* Data validation
* Exploratory Data Analysis
* SQL analytics
* PostgreSQL
* Customer analytics
* Cohort analysis
* Retention analysis
* Merchant analytics
* Geographic analysis
* KPI development
* Power BI dashboard development
* DAX
* Feature engineering
* Anomaly detection
* Business problem solving
* Data storytelling
* Translating analytical findings into business recommendations

---

# 📌 Project Status

### Completed

* [x] Business problem definition
* [x] Dataset selection
* [x] Data understanding
* [x] Data quality assessment
* [x] Data validation
* [x] Initial data cleaning
* [x] Feature engineering planning

### In Progress

* [ ] Complete feature engineering
* [ ] Exploratory data analysis
* [ ] Customer analytics
* [ ] Cohort analysis
* [ ] PostgreSQL database
* [ ] SQL business analysis
* [ ] Power BI dashboard
* [ ] Anomaly detection
* [ ] Business insights
* [ ] Recommendations
* [ ] Final documentation

---

## 👩‍💻 Author

**Kajal Dubey**

Data Analyst | SQL | Python | Power BI | Excel

GitHub: `github.com/kajal0820`

LinkedIn: `linkedin.com/in/kaajal-dubey`
