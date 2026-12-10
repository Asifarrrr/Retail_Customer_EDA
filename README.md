# 🛍️ Retail Customer EDA

An Exploratory Data Analysis (EDA) and Data Preprocessing project focused on understanding retail customer behavior, identifying data quality issues, and preparing data for further analysis and machine learning.

## 📌 Project Overview

Real-world datasets are rarely perfect. They often contain missing values, duplicate records, inconsistent categories, invalid values, and outliers.

In this project, we explore a retail customer behavior dataset containing **6,024 rows and 17 columns**. The dataset intentionally includes several data quality issues to simulate real-world challenges.

The main objective is to investigate the data, understand its characteristics, identify problems, and apply appropriate preprocessing techniques.

## 🎯 Objectives

- Understand the dataset structure and its variables.
- Identify missing values and duplicate records.
- Detect inconsistent categories and invalid values.
- Perform descriptive statistical analysis.
- Visualize numerical and categorical variables.
- Investigate outliers using statistical methods and boxplots.
- Explore relationships between variables using correlation analysis.
- Apply missing-value imputation techniques.
- Prepare data for further analysis and machine learning.
- Explore customer segmentation using K-Means clustering.

## 🔍 Project Workflow

### 1. Data Understanding
- Load the dataset using Pandas.
- Inspect rows, columns, and data types.
- Explore descriptive statistics.
- Identify numerical and categorical variables.

### 2. Data Quality Investigation
- Detect missing values.
- Check for duplicate records.
- Identify inconsistent categorical values.
- Investigate invalid and extreme observations.

### 3. Exploratory Data Analysis
- Histograms for understanding distributions.
- Boxplots for detecting potential outliers.
- Count plots for categorical variables.
- Scatterplots for exploring relationships.
- Correlation analysis to investigate associations between variables.

### 4. Data Preprocessing
- Handle missing values using imputation techniques.
- Correct inconsistent values.
- Investigate and handle invalid observations.
- Apply feature scaling when needed.

### 5. Customer Segmentation
- Explore customer behavior through K-Means clustering.
- Prepare numerical features for clustering.
- Investigate possible customer groups.

## 🛠️ Technologies & Libraries

- **Python** – Main programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical computations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Scikit-learn** – Imputation, preprocessing, and clustering.
- **Jupyter Notebook** – Interactive analysis environment.

## 📂 Repository Structure

```text
Retail_Customer_EDA/
│
├── preview/
│
├── Retail_Customer.ipynb
│
├── retail_customer_behavior_raw.csv
│
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Open the notebook

```bash
jupyter notebook Retail_Customer.ipynb
```

Run the notebook cells step by step to explore the dataset and follow the analysis.

## 📊 Dataset Information

- **Dataset:** Retail Customer Behavior
- **Rows:** 6,024
- **Columns:** 17
- **Format:** CSV
- **Type:** Synthetic dataset designed to simulate real-world data quality challenges.

## 📌 Final Note

This project demonstrates the importance of understanding and investigating data before applying machine learning algorithms.

The goal is not simply to clean the dataset, but to understand why problems occur and make informed preprocessing decisions.
