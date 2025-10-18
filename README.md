# Telco-Customer-Churn-Analysis-SQL-Power-BI

An interactive data analytics project designed to uncover key insights behind customer churn in a telecommunications company.  
Built using **MySQL**, and **Power BI**, this project demonstrates an end-to-end data analytics workflow — from data cleaning and SQL exploration to visualization and business insights.

---

## 🎯 Project Objective

To analyze customer churn behavior and identify the primary factors influencing customer retention, contract duration, and service usage — enabling data-driven business strategies to reduce churn and increase customer loyalty.

---

## 🧠 Business Problem

Telecom companies face high customer churn rates, directly impacting revenue and customer acquisition costs.  
This project answers critical business questions:
- Which customer segments are most likely to churn?
- How do contract types, payment methods, and internet services influence churn?
- What retention strategies can be derived from the data?

---

## 🛠️ Tools & Technologies Used

| Tool / Technology | Purpose |
|--------------------|----------|
| **MySQL** | Data storage, SQL querying, and EDA |
| **Power BI** | Interactive dashboard and storytelling |
| **Excel / CSV** | Raw data source |


---

## 📂 Project Structure

```bash
Telco-Customer-Churn-Analysis/
│
├── data/
│   ├── Telco_Customer_Churn.csv                # Raw dataset
│   └── Telco_Customer_Churn_Cleaned.csv        # Cleaned dataset ready for SQL & Power BI
│
├── mysql_scripts/
│   ├── create_table.sql                        # Create table and import commands
│   ├── data_exploration_queries.sql            # EDA SQL queries (churn rate, averages, etc.)
│   └── business_insights_queries.sql           # Advanced analysis queries
│
├── powerbi_dashboard/
│   ├── Telco_Customer_Churn_Dashboard.pbix     # Power BI dashboard file
│   └── Dashboard_Screenshot.png                # Dashboard image preview
│
└── README.md                                   # Project documentation


---

## 📷 Dashboard Overview

![Telco Customer Churn Dashboard](Dashboard_Screenshot.png)

The dashboard provides an interactive overview of churn trends and customer demographics, helping stakeholders quickly identify high-risk customer groups.

---

## 📈 Key Metrics

| Metric | Value |
|--------|-------|
| **Total Customers** | 7,043 |
| **Churned Customers** | 1,869 |
| **Churn Rate** | 26.54% |
| **Average Monthly Charge** | \$64.76 |
| **Average Tenure** | 32.37 months |

---

## 💡Insights & Findings

- 🧓 **Senior Citizens** have a significantly higher churn rate.  
- 💳 Customers using **Electronic Check** payments are more likely to leave.  
- 📆 **Month-to-Month contracts** lead to the highest churn compared to annual or two-year contracts.  
- 🌐 **Fiber Optic** users show more churn than DSL users.  
- 👨‍👩‍👧 Customers with **dependents or partners** tend to stay longer.  

These insights can help design **targeted retention campaigns** for high-risk customer groups.

---

## 🖥️ Dashboard Features

- **Dynamic Filters:** Gender, Contract, Internet Service, Payment Method, Senior Citizen, Partner.  
- **Visuals:** Donut charts, bar graphs, line charts, and KPI cards.  
- **KPIs:** Total Customers, Churned Customers, Churn Rate, Avg. Monthly Charge, Avg. Tenure.  
- **Comparative Analysis:** Churn by demographics, service type, and contract duration.  

---

## 📊 Skills Demonstrated

✅ Data Cleaning & Preprocessing  
✅ Exploratory Data Analysis (EDA)  
✅ Data Visualization & Storytelling  
✅ Business Problem Solving  
✅ Power BI Dashboard Design  
✅ Insight Communication for Business Impact  

---

## 💼 Business Impact

By leveraging these insights, a telecom company can:
- Reduce churn through **predictive targeting** of at-risk customers.  
- Optimize **pricing and contract terms** to increase retention.  
- Improve **customer satisfaction** via service-level enhancements.  

---

## 📊 Dataset Source

Dataset: [Telco Customer Churn – Kaggle](https://www.kaggle.com/blastchar/telco-customer-churn)

---

## 👤 Author

**Viradiya Keyur Bharatbhai**  
📍 MBA in Finance | Aspiring Data Analyst  
📧 [viradiyakeyur4@gmail.com]  
🌐 [https://www.linkedin.com/in/viradiya-keyur-335025294?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app]  
💼 [https://github.com/keyurviradiya?tab=repositories]  

---

⭐ *If you found this project helpful, consider giving it a star on GitHub!*

