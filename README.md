# 📊 Telecom Churn Analytics & What-If Simulator

An end-to-end Business Intelligence project built in **Qlik Sense**, designed to analyze customer churn, identify revenue at risk, and simulate retention strategies using machine learning and dynamic variables.

## 🎯 Project Overview
In the highly competitive telecommunications sector, acquiring a new customer is significantly more expensive than retaining an existing one. This project transitions from standard descriptive analytics to **prescriptive analytics**. It not only visualizes *why* customers leave but also provides an interactive "What-If" simulator for the commercial department to forecast the financial impact of retention campaigns.

## 🛠 Tech Stack & Skills Demonstrated
* **BI Tool:** Qlik Sense SaaS
* **Data Architecture:** ETL, Star Schema (Fact and Dimension tables partitioning)
* **Advanced Logic:** Set Analysis, Dynamic Variables, Master Items
* **Augmented Analytics (ML):** K-Means Clustering, Pearson Correlation
* **UI/UX:** Trellis layout (Small Multiples), Data-to-Ink Ratio optimization, Custom Tooltips

---

## 📈 Key Dashboards & Features

### 1. Risk Matrix & Behavioral Analytics
Analyzed the correlation between service quality (dropped calls) and customer profitability (ARPPU).
* Identified high-risk geographical cohorts.
* Conducted equipment age cohort analysis, revealing a critical churn spike (up to 35%) when device age exceeds 18 months or overage minutes hit 250 ("Bill Shock").

### 2. What-If Retention Simulator
A dynamic dashboard built using Qlik Variables and Set Analysis (`Sum({<Churn={'Yes'}>} MonthlyRevenue)`).
* Allows business users to adjust the target churn reduction rate via a slider.
* Instantly recalculates Potential Saved Revenue and Projected Revenue Loss in RAM without hitting the underlying database.

### 3. Customer Segmentation (Machine Learning)
Utilized Qlik's native K-Means algorithm to segment specific user groups without writing Python/R code.
* Discovered 9 distinct behavioral profiles within the "Self-Employed" segment based on Monthly Minutes and Revenue.
* Proved a statistical correlation (28.9%) between dropped calls and customer care center workload.

---

## 🗄️ Data Model Architecture
The raw flat files were transformed into a **Star Schema** during the ETL process (see `load_script.qvs`). This ensures optimal performance of the Associative Engine.
* **Fact Table:** `Fact_Usage` (metrics, calls, minutes, revenue)
* **Dimension Table:** `Dim_Customers` (demographics, equipment, plans)
* **Keys:** Linked natively via `CustomerID`.

## 🚀 How to View the Project
1. Download the `Telecom_Churn_Analytics.qvf` file from this repository.
2. Upload it to your Qlik Sense Desktop or Qlik Cloud environment to interact with the dashboards.
3. Alternatively, view the presentation in the `Telecom Churn Analytics` file.