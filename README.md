# E-Commerce Customer Analytics & Predictive Modeling Project

## Project Overview
This project focuses on **data cleaning, exploratory data analysis, forecasting, customer segmentation, and predictive modeling** using e-commerce transaction and customer datasets.

The objective is to transform raw transactional and client-level data into actionable business insights and predictive solutions for customer behavior analysis.

The project covers:

- data loading and cleaning
- missing value treatment
- outlier detection and treatment
- exploratory data analysis (EDA)
- sales trend visualization
- time series forecasting
- customer segmentation using clustering
- predictive modeling for purchase propensity

---

## Dataset Description

The project uses two datasets:

### 1. Transactions Dataset
File: `ecom_transactions.xlsx`

Contains transaction-level information such as:

- transaction ID
- client ID
- order date
- dispatch date
- sales amount
- discount
- profit
- units sold
- product description
- delivery type
- client segment

---

### 2. Clients Dataset
File: `ecom_clients.xlsx`

Contains customer-level demographic and behavioral features:

- age
- gender
- marital status
- income
- education
- distance from home
- total working years
- job satisfaction
- work-life balance
- department
- job role

---

# Task 1 — Data Loading and Cleaning

## Objective
The purpose of this step is to prepare clean and consistent data for analysis and machine learning.

---

## 1. Data Loading
The datasets were loaded using pandas:

```python
transactions = pd.read_excel("ecom_transactions.xlsx")
clients = pd.read_excel("ecom_clients.xlsx")
```

Initial inspection included:

```python
.head()
.shape
.describe()
.info()
```

This allowed checking:

- structure
- data types
- missing values
- variable distributions

---

## 2. Missing Value Treatment

### Transactions Dataset
Missing values were identified in:

- ZIP code
- delivery type
- dispatch date
- profit
- total sum
- discount

### Handling Strategy

### Categorical variables
Missing categorical values were replaced with:

```python
"unknown"
```

This preserves all observations.

### Numerical variables
Numerical missing values were replaced using median:

```python
median()
```

The median is robust to skewed distributions and outliers.

### Date variables
Missing dispatch dates were replaced with order dates:

```python
dispatch_ts = order_ts
```

This is a logical business assumption.

---

### Clients Dataset
Missing values were treated in:

- DistanceFromHome
- Education
- JobSatisfaction
- MonthlyIncome
- TotalWorkingYears

Median imputation was used for most variables, while mean was used for TotalWorkingYears.

---

## 3. Data Type Fixing

### Date conversion
Date variables were converted to datetime:

```python
pd.to_datetime()
```

This enables time series analysis.

---

### Numeric conversion
`TotalWorkingYears` was cleaned from text values such as:

```python
"10 years"
```

and converted to numeric format.

---

## 4. Duplicate Removal
Duplicate rows were checked and removed:

```python
drop_duplicates()
```

---

## 5. Text Standardization
Categorical variables were standardized by:

- converting to lowercase
- trimming spaces
- removing double spaces

This prevents inconsistencies such as:

```text
Male / male / male
```

---

## 6. Logical Data Cleaning
Rows with logically impossible values were removed:

- negative profit
- negative units sold

---

## 7. Outlier Detection and Treatment

Outliers were detected using the **IQR method**.

Formula:

```text
Lower = Q1 - 1.5 × IQR
Upper = Q3 + 1.5 × IQR
```

Applied to:

### Transactions
- total_sum
- profit
- discount
- units_count

### Clients
- Age
- MonthlyIncome
- DistanceFromHome
- TotalWorkingYears
- YearsAtCompany

---

### Outlier Treatment
Instead of removing observations, **winsorization (capping)** was applied:

```python
clip(lower, upper)
```

This preserves data size while limiting extreme values.

---

# Task 2 — Exploratory Data Analysis (EDA)

## 1. Discount vs Profit
A scatter plot was used to analyze the relationship between discount and profit.

### Key Finding
Higher discounts generally correspond to lower profits.

Small discounts often generate higher profit margins.

---

## 2. Sales Over Time
Daily sales were aggregated and visualized over time.

### Key Findings
Sales remain relatively stable most days, with several major spikes:

- early 2019
- early 2021

These spikes may reflect seasonal campaigns or promotional events.

---

## 3. Client Segment Analysis
Average sales were compared across:

- consumer
- corporate
- home office

### Result
Average sales are very similar across segments.

No segment strongly dominates revenue generation.

---

# Task 3 — Time Series Analysis and Forecasting

## Objective
Forecast future monthly sales.

---

## 1. Monthly Aggregation
Sales were resampled monthly:

```python
resample("ME")
```

---

## 2. Stationarity Test
ADF test was applied:

```python
adfuller()
```

This checks whether the series is stationary.

---

## 3. ACF and PACF
Autocorrelation plots were used to determine ARIMA parameters.

Chosen model:

```python
ARIMA(1,0,1)
```

---

## 4. Forecasting
Future sales were forecasted for 12 months.

### Result
Forecast indicates moderate stabilization around:

```text
45,000–50,000
```

monthly sales.

---

## 5. Forecast Accuracy
Evaluation metrics:

- RMSE ≈ 15602
- MAE ≈ 11924

These values are reasonable relative to the scale of sales data.

---

# Task 4 — Unsupervised Learning: Customer Segmentation

## Objective
Segment customers into meaningful business groups.

---

## Preprocessing
Features were:

- label encoded
- standardized
- reduced using PCA for visualization

---

## Clustering Method
K-Means clustering was used.

Optimal number of clusters selected using:

- silhouette score
- elbow method

Best result:

```text
k = 2
```

---

## Cluster Profiles

### Cluster 0 — Senior & Stable
Characteristics:

- older
- high income
- long experience
- high satisfaction
- long tenure

### Business Meaning
Core loyal customers.

Best suited for:

- premium offers
- loyalty programs
- retention campaigns

---

### Cluster 1 — Younger & Mobile
Characteristics:

- younger
- lower income
- shorter tenure
- more overtime
- more travel

### Business Meaning
Price-sensitive segment.

Suitable for:

- discounts
- convenience offers
- churn prevention strategies

---

# Task 5 — Predictive Modeling: Purchase Propensity

## Objective
Predict whether a customer is likely to purchase products from the:

```text
Office Supplies
```

category.

---

## Target Variable
Binary target:

```python
target_purchase = 1 / 0
```

Customer purchased the category at least once.

---

## Features Used

### Demographics
- Age
- Gender
- MaritalStatus

### Career
- MonthlyIncome
- JobLevel
- JobRole
- Department

### Behavior
- OverTime
- WorkLifeBalance
- JobSatisfaction

### Purchase History
- total_orders
- total_units
- total_revenue
- avg_order_value
- total_profit
- avg_discount

---

## Models Trained

### 1. Logistic Regression
Baseline interpretable model.

---

### 2. Decision Tree
Rule-based model.

---

### 3. Random Forest
Ensemble model with multiple trees.

---

### 4. Gradient Boosting
Best performing ensemble model.

---

## Results

### Best Model: Gradient Boosting

Key metrics:

- Recall = 1.00
- ROC-AUC = 0.9999

### Interpretation
The model almost perfectly identifies customers likely to purchase office supplies.

This makes it highly suitable for:

- targeted marketing
- recommendation systems
- replenishment reminders
- personalized campaigns

---

# Final Conclusion

This project demonstrates a complete data science pipeline:

- data cleaning
- EDA
- forecasting
- segmentation
- predictive modeling

The results provide strong business value for:

- sales optimization
- customer retention
- targeted promotions
- demand forecasting

---

## Author
Business Analytics / Data Science Project