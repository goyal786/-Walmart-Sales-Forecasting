# 🛒 Walmart Sales Forecasting

Forecasting weekly sales for Walmart stores using machine learning and time series techniques.

---

## 📘 Project Overview

This project aims to **predict weekly sales for each Walmart store department** based on historical data and external economic factors.  
Accurate forecasting helps Walmart optimize **inventory planning, staffing, and promotions**.

---

## 🎯 Objective

> Predict `Weekly_Sales` for each `(Store, Dept, Date)` combination using machine learning models.

---

## 📊 Dataset

The dataset (from Kaggle’s *Walmart Recruiting – Store Sales Forecasting* competition) includes:

| File | Description |
|------|--------------|
| `train.csv` | Historical sales data for each store, department, and date |
| `test.csv` | Data for which weekly sales must be predicted |
| `features.csv` | External features like CPI, Fuel Price, Unemployment, Markdown, and IsHoliday |
| `stores.csv` | Store type and size information |

**Key Columns**
- `Store`: Store ID  
- `Dept`: Department ID  
- `Date`: Week of sales  
- `Weekly_Sales`: Sales amount (target)  
- `IsHoliday`: Whether the week includes a holiday  
- `Temperature, Fuel_Price, CPI, Unemployment`: Economic indicators  
- `MarkDown1–5`: Promotional markdown information  

---

## 🧠 Approach

1. **Data Loading & Merging**
   - Merged all datasets on `Store` and `Date`
   - Unified training and test sets with external features

2. **Data Preprocessing**
   - Handled missing values (`MarkDown` columns filled with 0)
   - Converted `Date` column to datetime format
   - Extracted time-based features (`Year`, `Month`, `Week`, `DayOfWeek`)
   - Scaled numerical variables using `MinMaxScaler`

3. **Feature Engineering**
   - Created lag and rolling average features to capture temporal trends
   - Encoded categorical variables (store `Type`)

4. **Model Training**
   - Compared multiple regression models:
     - **Linear Regression** – baseline
     - **XGBoost Regressor**
     - **LightGBM Regressor**

5. **Model Evaluation**
   - Metrics used:
     - RMSE (Root Mean Squared Error)
     - R² Score
   - Performed time-based validation split to avoid data leakage

6. **Prediction & Visualization**
   - Forecasted future `Weekly_Sales`
   - Plotted predicted sales for selected store & department

---

## ⚙️ Tech Stack

| Category | Tools / Libraries |
|-----------|-------------------|
| Language | Python |
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost, LightGBM |
| Time Series Analysis | Statsmodels |
| Development | Jupyter Notebook |

---

## 📈 Results

| Model | RMSE | Remarks |
|--------|-------|----------|
| Linear Regression | ~2500–3000 | Simple baseline |
| XGBoost | ~1800–2200 | Strong non-linear performance |
| LightGBM | ~1700–2100 | Fast and slightly better accuracy |

*(Values are approximate — vary by data split)*

**Insights:**
- Holiday weeks and markdowns strongly influence spikes in sales  
- Store size and type also impact sales trends  
- Gradient boosting models outperform linear regression due to complex feature interactions

---

## 📉 Example Visualization

A sample plot comparing model predictions for a specific store and department:

