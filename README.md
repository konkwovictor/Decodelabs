# 📊 Sales Performance & Customer Referral Analysis Dashboard

## 🔷 Project Overview
This project focuses on analyzing sales performance and customer acquisition channels using Power BI. The goal is to transform raw transactional data into actionable insights that help businesses understand:

- Revenue trends over time  
- Customer referral effectiveness  
- Seasonal performance patterns  
- Sales distribution across channels  

The dashboard was built using **Power Query for data transformation** and **Power BI for visualization and KPI reporting**.

---

## 🧠 Business Problem
Organizations often collect large amounts of transactional data but struggle to extract meaningful insights.  

This project answers key business questions:

- Which referral sources generate the most revenue?  
- How do sales vary across months and quarters?  
- What patterns exist in customer behavior over time?  
- Which time periods drive peak performance?  

---

## 📁 Dataset Description
The dataset contains transactional sales records with the following fields:

| Column Name        | Description |
|-------------------|------------|
| TransactionCode   | Unique identifier for each transaction |
| ReferralSource    | Source of customer acquisition (Instagram, Email, etc.) |
| TotalPrice        | Revenue generated from each transaction |
| Year              | Year of transaction |
| Month Name        | Month of transaction |
| Day Name          | Day of the week |
| Quarter           | Business quarter (Q1–Q4) |

---

## ⚙️ Data Cleaning & Transformation (Power Query)

The dataset was transformed using Power Query. Below is a breakdown of key steps:

### 🔹 Key Transformation Steps
- Promoted headers for proper column naming  
- Changed data types for numerical and date fields  
- Removed duplicate records to ensure data integrity  
- Replaced inconsistent or incorrect values  
- Created derived time columns:
  - Month Name  
  - Year  
  - Day Name  
  - Quarter  
- Extracted first characters for categorization  
- Removed unnecessary columns for optimization  

### 🔹 Example M Code Snippet
```m
= Table.RemoveColumns(#"Added Conditional Column", {"Quarter"})
```

---

## 📊 Dashboard Features

### 🔷 KPI Metrics
- Total Revenue  
- Average Sales  
- Number of Transactions  
- Revenue by Referral Source  

### 🔷 Visualizations
- 📈 Revenue Trends (Monthly & Yearly)
- 📊 Sales by Referral Source
- 🧩 Sales Distribution by Quarter
- 📅 Performance by Day of the Week  

---

## 📈 Key Insights

- Instagram and Email are major drivers of revenue  
- Sales show strong seasonal patterns across quarters  
- Certain days consistently outperform others in revenue generation  
- Referral channels vary in effectiveness depending on time of year  

---

## 🛠 Tools & Technologies

- Power BI – Data visualization & dashboard creation  
- Power Query (M Language) – Data transformation  
- Excel / CSV – Data source  

---

## 🚀 How to Use This Project

1. Download the `.pbix` file from this repository  
2. Open using Power BI Desktop  
3. Navigate through the dashboard tabs  
4. Interact with filters (Month, Year, Referral Source)  

---

## 📌 Project Highlights

- Demonstrates end-to-end data analysis workflow  
- Shows strong data cleaning and transformation skills  
- Applies business thinking to data insights  
- Designed for clarity and usability  

---

## 📷 Dashboard Preview<img width="1884" height="956" alt="image" src="https://github.com/user-attachments/assets/3ed1cb59-43dd-4a95-9f0a-6cc94246d8a7" />

_Add screenshots of your dashboard here_

---

## 💡 Future Improvements

- Add forecasting (predictive analytics)  
- Integrate real-time data sources  
- Improve UI/UX design  

---

## 👤 Author
 
Aspiring Data Analyst  

---

## ⭐ If You Like This Project
Give it a star ⭐ and feel free to connect!
