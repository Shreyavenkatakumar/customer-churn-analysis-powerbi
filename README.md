# Customer Churn Analysis – Power BI

## 📊 Project Overview
This project focuses on analyzing customer churn using Power BI.  
The objective is to identify key churn drivers, understand customer behavior, and provide actionable business insights to improve customer retention.

The analysis is based on customer tenure, contract type, monthly charges, and demographic factors using interactive dashboards and DAX measures.

---

## 🛠 Tools & Technologies
- Power BI
- DAX
- Data Visualization
- Business Analytics

---

## 📈 Key Analysis Tasks
- Distribution analysis of customer tenure
- Churn rate comparison across contract types
- Relationship between monthly charges and churn
- Univariate analysis on churn status
- Gender-wise and contract-wise churn analysis using slicers
- Identification of high-risk customer segments

---

## 📐 DAX Measure Used
```DAX
Churn Rate = 
DIVIDE(
    CALCULATE(COUNT(Customers[CustomerID]), Customers[Churn] = "Yes"),
    COUNT(Customers[CustomerID])
)
