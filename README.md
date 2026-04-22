# 🏦 Loan Acceptance Analysis & Prediction

## 📌 Project Overview
This project analyzes customer data to understand the key factors influencing personal loan acceptance and builds a predictive model to identify potential customers.

---

## 🎯 Objectives
- Identify patterns behind loan acceptance
- Perform exploratory data analysis (EDA)
- Build a classification model (Logistic Regression)
- Create an interactive Power BI dashboard

---

## 📊 Dataset
- 5000 customer records
- Features include:
  - Age, Income, Family
  - Credit Card Spending (CCAvg)
  - Education Level
  - Online Usage, Credit Card ownership

---

## 🔍 Key Insights
- High-income customers are more likely to accept loans
- Higher credit card spending strongly correlates with loan acceptance
- Education level plays a significant role
- Age, Online usage, and Credit Card ownership have minimal impact

---

## 🤖 Model Performance
- Model: Logistic Regression
- Accuracy: **94.8%**

### Classification Report:
- Precision (Loan = 1): 0.75
- Recall (Loan = 1): 0.64
- F1 Score: 0.69

---

## 📈 Dashboard (Power BI)
The dashboard includes:
- KPI Cards (Total Customers, Acceptance Rate, Avg Income, Avg Spending)
- Loan Acceptance by Income & CCAvg
- Education-wise Acceptance Trends
- Interactive Filters (Age, Income, Education)

---

## 📷 Dashboard Preview
![Dashboard](images/dashboard.png)

## 📁 Project Structure

loan-analysis/
│
├── data/
│   ├── bank_loan_raw.xlsx
│   └── loan_cleaned.xlsx
│
├── notebooks/
│   └── loan_analysis.ipynb
│
├── powerbi/
│   └── loan_dashboard.pbix
│
├── images/
│   └── dashboard.png
│
├── README.md
└── requirements.txt

---

## 🛠️ Tools & Technologies
- Python (Pandas, NumPy, Scikit-learn)
- Data Visualization (Matplotlib, Seaborn)
- Power BI
- Jupyter Notebook

---

## 🚀 How to Run
```bash
pip install -r requirements.txt
