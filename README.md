# 📊 AI Job Market Analysis: Data Preprocessing & EDA

## 📌 Overview
This project analyzes the AI and Data Science job market using data preprocessing and exploratory data analysis (EDA). The goal is to understand the factors influencing job change behavior among candidates.

---

## 🎯 Objectives
- Understand the structure and quality of the dataset
- Perform data cleaning and preprocessing
- Analyze employment trends in the AI job market
- Identify key factors influencing job switching
- Visualize insights using meaningful graphs

---

## 📂 Dataset
- Source: Kaggle - HR Analytics: Job Change of Data Scientists
- Format: CSV file
- Records: ~19,000 entries
- Features: 13 columns including demographic, educational, and professional details

---

## ⚙️ Steps Performed

### 1. Data Preprocessing
- Handling missing values (median & mode imputation)
- Removing duplicates
- Fixing data types and incorrect values
- Outlier detection and treatment (IQR method)

### 2. Feature Engineering
- Created experience categories (Fresher, Junior, Mid, Senior)
- Identified top cities based on development index

### 3. Data Encoding & Scaling
- Label Encoding for categorical variables
- Standardization using StandardScaler

### 4. Exploratory Data Analysis (EDA)
- Univariate, Bivariate, and Multivariate analysis
- Visualizations: Histogram, Boxplot, Countplot, Heatmap
- Identified patterns in job-switching behavior

---

## 📊 Key Insights
- Candidates with lower experience are more likely to switch jobs
- Higher training hours indicate increased job-switching intent
- Company size and type influence employee decisions
- City development level impacts employment opportunities

---

## 🛠️ Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📈 Conclusion
This project demonstrates how data-driven techniques can uncover meaningful insights about job trends and workforce behavior. The findings can help organizations improve hiring and retention strategies.

---

## 🚀 Future Scope
- Build predictive models for job change
- Apply fairness analysis (AIF360)
- Deploy dashboard using Power BI or Streamlit

---

## 👤 Author
Saatwik Sharma
