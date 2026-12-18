# 🛒 Customer Lifetime Value (CLV) Prediction & Customer Segmentation

**End-to-End Data Science & Machine Learning Project**

## 📌 Project Overview

Customer Lifetime Value (CLV) is an important business metric that estimates the total revenue a business can expect from a customer over a specific period.

This project focuses on analyzing customer purchasing behavior, identifying valuable customer segments, and predicting future customer purchase value using Machine Learning.

The project is inspired by quick-commerce platforms such as Blinkit and Instamart, where understanding customer retention, purchase frequency, and spending patterns is essential for business growth.

## 🎯 Business Objectives

- Analyze customer purchasing behavior using transactional data.
- Calculate Recency, Frequency, and Monetary (RFM) metrics.
- Segment customers based on their purchasing patterns.
- Identify high-value, regular, and low-value customers.
- Predict future customer purchase value using Regression.
- Develop a data-driven approach to improve customer retention and business revenue.

## 📊 Project Features

### 1. Data Analysis & Preprocessing
- Data cleaning and handling missing values.
- Exploratory Data Analysis (EDA).
- Customer-level transaction aggregation.
- Data transformation and feature engineering.
- Analysis of customer purchasing patterns.

### 2. RFM Analysis & Customer Segmentation

Implemented RFM analysis using three important metrics:

| Metric | Description |
|---|---|
| Recency | Number of days since the customer's last purchase. |
| Frequency | Total number of orders placed by a customer. |
| Monetary | Total amount spent by a customer. |

Based on customer purchasing behavior, customers are classified into four segments:

- Platinum
- Gold
- Silver
- Simple

### 3. Machine Learning – Classification

Developed a classification approach to identify customer segments based on purchasing behavior.

**Target Variable:** Customer Segment

**Classes:** Platinum, Gold, Silver, Simple

### 4. Machine Learning – Regression

Developed a regression approach to predict future customer purchase value.

**Prediction Objective:** Estimate customer purchase value for future periods.

The prediction framework considers future purchase behavior over different time horizons, including one-month and two-month periods.

## 🛠️ Technology Stack

| Category | Tools & Technologies |
|---|---|
| Programming | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Persistence | Joblib |
| Application Development | Streamlit |
| Deployment | Render |
| Development Environment | Jupyter Notebook, VS Code |
| Version Control | Git & GitHub |

## 🔄 Project Workflow

1. Business Problem Understanding
2. Data Collection and Preparation
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis
5. Feature Engineering
6. RFM Analysis
7. Customer Segmentation
8. Classification Model Development
9. Regression Model Development
10. Model Evaluation and Selection
11. Model Serialization using Joblib
12. Streamlit Application Development
13. Cloud Deployment

## 📁 Project Structure

```text
CLV-Project/
│
├── data/
│   ├── orders.csv
│   └── customers.csv
│
├── notebooks/
│   ├── EDA.ipynb
│   ├── RFM_Analysis.ipynb
│   └── Model_Development.ipynb
│
├── models/
│   ├── classification_model.pkl
│   └── regression_model.pkl
│
├── app.py
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

*Note: Adjust the folder structure according to your actual GitHub repository.*

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/shivandu1410/CLV-Project.git
```

**2. Navigate to the project directory**

```bash
cd CLV-Project
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the environment (Windows)**

```bash
venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Run the Streamlit application**

```bash
streamlit run app.py
```

## 📈 Business Impact

This project demonstrates how businesses can leverage customer transaction data and Machine Learning to:

- Identify high-value customers.
- Understand customer purchasing behavior.
- Improve customer retention strategies.
- Estimate future customer revenue.
- Support data-driven marketing decisions.
- Develop targeted customer engagement strategies.

## 🚀 Future Enhancements

- Implement advanced CLV prediction techniques.
- Integrate customer churn prediction.
- Develop personalized recommendation systems.
- Automate model retraining pipelines.
- Enhance dashboards with interactive business KPIs.

## 👨‍💻 Author

**Shivandu**

Data Science | Machine Learning | AI & Analytics

GitHub: [@shivandu1410](https://github.com/shivandu1410)

---

⭐ If you find this project interesting, consider giving this repository a star!


I f You want to see my Project :https://clv-project-1sgq.onrender.com/
