# 📊 Customer Personality Analysis | Data Cleaning & Exploratory Data Analysis

An end-to-end **Data Cleaning and Exploratory Data Analysis (EDA)** project performed on the **Customer Personality Analysis (Marketing Campaign)** dataset using **Python, Pandas, NumPy, Matplotlib, and Seaborn**.

The project focuses on transforming raw customer data into a clean, analysis-ready dataset while extracting meaningful business insights through visualizations and feature engineering.

---

## 📌 Project Overview

This project demonstrates a complete data analysis workflow including:

- Understanding the dataset
- Handling missing values
- Removing duplicates
- Cleaning and standardizing data
- Detecting and handling outliers
- Feature engineering
- Exploratory Data Analysis (EDA)
- Business insights generation

The dataset contains customer demographics, purchasing behavior, income, campaign responses, and product spending.

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📂 Dataset Information

- **Dataset:** Customer Personality Analysis
- **Records:** 2,240 Customers
- **Features:** 29 Columns

The dataset includes:

- Customer demographics
- Income
- Education
- Marital Status
- Purchase history
- Marketing campaign responses
- Website visits
- Product spending

---

# 📋 Project Workflow

## 1. Data Understanding

- Explored dataset structure
- Checked data types
- Identified missing values
- Generated descriptive statistics

---

## 2. Missing Value Handling

Only the **Income** column contained missing values.

- Missing values identified
- Replaced using median income to preserve distribution

---

## 3. Duplicate Removal

- Checked duplicate rows
- Checked duplicate Customer IDs
- Removed duplicates if present

---

## 4. Data Cleaning & Standardization

Performed multiple cleaning operations:

- Standardized column names
- Converted date column into datetime format
- Corrected inconsistent marital status values
- Standardized education categories
- Fixed formatting issues

---

## 5. Outlier Treatment

Handled unrealistic values using appropriate techniques.

### Age

- Removed unrealistic ages (>100 years)

### Income

- Capped extreme income values using the 99th percentile

### Spending Columns

- High spending customers were retained because they represent valid business behavior.

---

## 6. GroupBy Analysis

Performed grouped analysis on:

- Education
- Marital Status
- Income
- Customer Spending
- Purchase behavior

---

## 7. Feature Engineering

Created new business features including:

- Age
- Age Group
- Total Spend
- Total Children
- Has Children
- Customer Tenure
- Total Campaigns Accepted
- Total Purchases
- Income Segment
- Average Spend Per Purchase

These engineered features improve business understanding and enable deeper analysis.

---

# 📊 Exploratory Data Analysis

The following analyses were performed:

- Age Distribution
- Income Distribution
- Customer Spending Distribution
- Marital Status Analysis
- Education Analysis
- Product-wise Spending
- Purchase Channel Analysis
- Campaign Acceptance Analysis
- Customer Tenure
- Income vs Spending
- Total Purchases Analysis
- Correlation Heatmap

---

# 📈 Key Insights

Some important observations from the analysis include:

- Higher income customers generally spend more.
- Wine products contribute the highest spending among all product categories.
- Most customers have never accepted a marketing campaign.
- Store purchases are the preferred shopping channel.
- Married customers represent a significant portion of the customer base.
- Customer spending varies considerably across income groups.
- Engineered features provide better segmentation for customer analysis.

---

# 📁 Project Structure

```
Customer-Personality-Analysis/
│
├── Customer Personality Analysis.ipynb
├── README.md
├── dataset/
│   └── marketing_campaign.csv
│
└── images/
    ├── age_distribution.png
    ├── income_distribution.png
    ├── heatmap.png
    └── ...
```

---

# 🚀 Skills Demonstrated

- Data Cleaning
- Data Wrangling
- Data Validation
- Feature Engineering
- Exploratory Data Analysis
- Business Insight Generation
- Data Visualization
- Python Programming
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

# 📚 Learning Outcomes

Through this project I practiced:

- Handling real-world messy datasets
- Data preprocessing techniques
- Outlier detection and treatment
- Creating meaningful business features
- Performing exploratory data analysis
- Communicating insights using visualizations

---

# 👨‍💻 Author

**Rahul Pal**

Aspiring Data Analyst | Business Analyst

### Skills

- Python
- SQL
- Excel
- Power BI
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Machine Learning

---

## ⭐ If you found this project helpful, consider giving it a star!
