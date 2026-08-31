# Customer Churn Analysis 📊

## 📌 Project Overview

This project performs an exploratory analysis of customer churn using Python. The objective is to understand customer churn patterns and identify customer characteristics and service-related factors associated with churn.

The analysis was completed as my **first guided Python data analysis project**, with a focus on learning and applying practical data analysis concepts using Pandas, NumPy, Matplotlib, and Seaborn.

---

## 🎯 Objectives

* Understand the structure and characteristics of the customer dataset
* Perform basic data cleaning and preprocessing
* Check for missing values and duplicate customer records
* Analyze the distribution of customer churn
* Explore churn across different customer segments
* Create visualizations to communicate findings
* Practice Python libraries commonly used in data analysis

---

## 📂 Dataset

The dataset contains **7,043 customer records and 21 columns**.

The dataset includes information related to:

* Customer demographics
* Partner and dependent status
* Tenure
* Phone and internet services
* Online security and backup services
* Device protection and technical support
* Streaming services
* Contract type
* Billing and payment methods
* Monthly and total charges
* Customer churn status

The target variable for the analysis is:

**`Churn`**

* `Yes` → Customer churned
* `No` → Customer did not churn

---

## 🛠️ Technologies & Libraries

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical data visualization
* **Jupyter Notebook** – Development environment

---

## 🔍 Analysis Performed

### 1. Data Loading

Loaded the customer dataset using Pandas:

```python
df = pd.read_csv('Customer Churn.csv')
```

### 2. Data Exploration

Inspected the dataset structure using:

* `df`
* `df.info()`
* Missing-value checks
* Duplicate customer ID checks

The dataset initially contained `TotalCharges` as a string column, which required preprocessing.

### 3. Data Cleaning

Performed the following cleaning steps:

* Replaced blank values in `TotalCharges` with `0`
* Converted `TotalCharges` to a numeric data type
* Checked for missing values
* Checked for duplicate customer IDs
* Converted `SeniorCitizen` values from `0/1` to `no/yes` for easier interpretation

### 4. Churn Analysis

Analyzed the number and percentage of customers who churned versus those who remained.

The dataset contains:

| Churn Status | Customers |
| ------------ | --------: |
| No           |     5,174 |
| Yes          |     1,869 |

### 5. Visualizations

Created visualizations using Matplotlib and Seaborn to explore customer churn and relationships between churn and customer characteristics.

Examples include:

* Customer churn count
* Churn percentage by customer segment
* Churn analysis by Senior Citizen status
* Other categorical churn comparisons

---

## 📊 Key Findings

Based on the analysis performed in the notebook:

* The majority of customers did **not** churn.
* **1,869 customers** were classified as churned, while **5,174 customers** remained.
* Churn patterns were explored across demographic and service-related customer attributes.
* The project demonstrates how grouping, aggregation, percentages, and visualization can be used to identify differences between customer segments.

---

## 💡 What I Learned

Through this project, I practiced:

* Loading datasets with Pandas
* Understanding DataFrame structure
* Checking data types and missing values
* Cleaning and converting columns
* Using `groupby()`
* Using `value_counts()`
* Calculating percentages
* Creating functions with Python
* Applying functions to DataFrame columns
* Creating charts with Matplotlib and Seaborn
* Adding labels and formatting visualizations
* Turning raw data into meaningful insights

---

## 📁 Project Structure

```text
Customer-Churn-Analysis/
│
├── Customer_Churn_Analysis.ipynb
├── Customer Churn.csv
└── README.md
```

---

## 🚀 Future Improvements

As I continue developing my data analysis skills, I plan to improve this project by:

* Performing deeper exploratory data analysis
* Investigating relationships between numerical variables and churn
* Creating more advanced visualizations
* Adding statistical analysis
* Building an interactive dashboard using Power BI
* Comparing the Python analysis with SQL-based analysis
* Exploring machine learning approaches for churn prediction

---

## 👨‍💻 About

This project is part of my journey toward becoming a **Data Analyst**, where I am developing practical skills in:

**Python • Pandas • NumPy • SQL • Excel • Power BI • Data Visualization**

More projects will be added as I continue learning and building my data analytics portfolio.

