# Telecom-Churn-Analysis-Using-Python


## 📌 Project Overview
This project focuses on analyzing **customer churn behavior** in a telecom dataset using **Python**.  
The objective is to clean and preprocess the data, perform exploratory data analysis (EDA), and identify key patterns and drivers behind customer churn.

---

## 🗂 Dataset Description
The dataset contains customer-level information including:
- Demographics (Gender, Senior Citizen)
- Service details (Internet Service, Contract Type)
- Billing information (Monthly Charges, Total Charges)
- Customer tenure
- Target variable: **Churn (Yes/No)**

---

## 🛠 Tools & Libraries Used
- **Python**
- **Pandas** – Data cleaning & manipulation  
- **Matplotlib** – Data visualization  
- **Seaborn** – Statistical plots  

---

## 🔄 Data Cleaning & Preprocessing

### 1️⃣ Handling Incorrect Data Types
- Identified `TotalCharges` stored as a **string**
- Replaced blank/space values with `0`
- Converted `TotalCharges` to **float** for numerical analysis

---

### 2️⃣ Handling Missing Values
- Checked for **null values** across all columns
- Ensured dataset consistency before analysis

---

### 3️⃣ Duplicate Value Check
- Identified duplicate records to maintain data integrity
- Ensured each customer is represented uniquely

---

## 📊 Exploratory Data Analysis (EDA)

### 🔹 Overall Churn Analysis
- Visualized churn distribution using **countplot**
- Compared churned vs retained customers

---

### 🔹 Churn by Customer Attributes
Used **countplots** to analyze churn across:
- Senior Citizen vs Non-Senior Citizen
- Gender
- Payment Method
- Internet Service Type
- Contract Type

These visualizations helped identify high-risk customer segments.

---

### 🔹 Tenure-Based Churn Analysis
- Used **histplot** to visualize churn distribution across customer tenure
- Observed higher churn during **initial months of service**

---

## 📈 Key Insights
- Customers with **short tenure** show higher churn rates
- **Senior citizens** exhibit higher churn compared to non-seniors
- **Month-to-month contracts** are associated with higher churn
- **Electronic Check** payment method has the highest churn
- **Fiber Optic** internet service customers churn more frequently

---

## ✅ Conclusion
The analysis indicates that **early customer experience**, contract flexibility, and service quality play a critical role in customer retention.  
Improving onboarding processes and offering long-term contract incentives could significantly reduce churn.

