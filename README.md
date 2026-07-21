# 🛒 Retail Sales Analysis and Profit Prediction Using Machine Learning

## 📌 Project Overview

This project presents an end-to-end data science solution for analyzing retail business performance and predicting product profitability using Machine Learning.

Using the **REALWORLD Superstore** dataset, the project explores sales trends, customer purchasing behavior, regional performance, discount impact, and product profitability. A Random Forest Regression model is devoloped to predict profit based on business-related features, enabling data-driven decision-making.

The project follows the complete Data Science lifecycle, including data preprocessing,exploratory data analysis (EDA), feature engineering, predictive modeling, model evaluation, and business recommendations.

---

## 🎯 Objectives

- Analyze retail sales performance.
- Identify factors affecting profit.
- Understand the impact of discounts on profitability.
- Explore customer, product, and regional trends.
- Build a machine learning model to predict profit.
- Generate actionable business insights for retail decision-making.

---

## 📂 Dataset

**Dataset:** REALWORLD Superstore

The dataset contains retail transaction records, including:

- Order Details
- Customer Segments
- Product Categories
- Sales
- Quantity
- Discounts
- Profit
- Shipping Information
- Geographic Information

This dataset is widely used for business analytics and machine learning practice .

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Project Workflow

### 1. Data Collection

- Load the Superstore dataset
- Understand data structure

### 2. Data Preprocessing

- Handle missing values
- Remove duplicate records
- Convert date columns
- Create additional time-based features
- Encode categorical variables

### 3. Exploratory Data Analysis (EDA)

Performed extensive business analysis including:

- Sales Distribution
- Profit Distribution
- Sales by Category
- Profit by Region
- Top Performing States
- Correlation Analysis
- Feature Relationships

### 4. Feature Engineering

Created additional features such as:

- Order Month
- Order Year
- Order Day

Encoded categorical variables for machine learning.

### 5. Machine Learning

Model Used:

- Random Forest Regressor

Target Variable:

- Profit

Features Used:

- Sales
- Quantity
- Discount
- Category
- Sub-Category
- Region
- State
- Order Month
- Order Year

### 6. Model Evaluation

Performance evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 📈 Visualizations

The project includes multiple business visualizations:

- Sales Distribution
- Profit Distribution
- Sales by Category
- Profit by Region
- Top States by Sales
- Correlation Heatmap
- Feature Importance
- Actual vs Predicted Profit

---

## 🔍 Key Business Insights

### High Sales Does Not Always Mean High Profit

Several products generated significant revenue while producing low or negative profit due to excessive discounts.

---

### Discount Strongly Influences Profitability

Higher discounts generally reduced profit margins, highlighting the importance of optimized pricing strategies.

---

### Technology Category Performs Best

Technology products consistently generated higher profits compared to Furniture and Office Supplies.

---

### Regional Performance Varies

Profitability differed across regions despite similar sales volumes, indicating opportunities for region-specific business strategies.

---

### Feature Importance

The machine learning model identified the most influential factors affecting profit:

- Sales
- Discount
- Quantity
- Product Category
- Region

---

## 💡 Business Recommendations

- Limit excessive discounting.
- Prioritize high-profit product categories.
- Optimize pricing strategies by region.
- Improve inventory planning for high-performing products.
- Use predictive analytics before promotional campaigns.

---

## 📁 Project Structure

```
Retail-Sales-Analysis/
│
├── data/
│   ├── Sample - Superstore.csv
│   └── cleaned_superstore.csv
│
├── notebook/
│   └── Retail_Sales_Analysis.ipynb
│
├── output/
│   ├── sales_distribution.png
│   ├── profit_distribution.png
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   └── prediction_vs_actual.png
│
├── README.md
└── report.txt
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Retail-Sales-Analysis.git
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook
```

---

## 📌 Future Improvements

- Time Series Sales Forecasting
- Customer Segmentation using Clustering
- Market Basket Analysis
- Sales Dashboard with Power BI/Tableau
- Hyperparameter Optimization
- XGBoost and LightGBM Comparison
- Deep Learning Regression Models

---

## 📚 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis
- Data Visualization
- Feature Engineering
- Machine Learning
- Random Forest Regression
- Model Evaluation
- Business Analytics
- Predictive Analytics
- Python Programming

---

## 👨‍💻 Author

**Akash V**

**M.Sc. Data Science**

Aspiring Data Scientist passionate about transforming data into actionable insights through Machine Learning, Data Analytics, and Artificial Intelligence.

---

