# Sales Prediction Using Linear Regression

A machine learning project built in Python that explores the **Sample Superstore** retail dataset and implements a **Simple Linear Regression** model to predict product `Sales` based on order `Quantity`.

---

## 📋 Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Tech Stack](#tech-stack)
- [Project Workflow](#project-workflow)
- [Model Results](#model-results)
- [Installation & Usage](#installation--usage)
- [Future Improvements](#future-improvements)

---

## 🔍 Overview
Understanding how order volume impacts revenue is fundamental to retail analytics. This project walks through exploratory data analysis (EDA), data validation, model training, evaluation, and regression line visualization using `scikit-learn` and `matplotlib`.

---

## 📊 Dataset
- **File:** `Sample - Superstore.csv`
- **Size:** 9,994 rows × 21 columns
- **Data Quality:** 0 missing/null values across all features
- **Features Used:**
  - **Independent Variable ($X$):** `Quantity` (number of units ordered)
  - **Dependent Variable ($y$):** `Sales` (total sales revenue in USD)

---

## 🛠️ Tech Stack
- **Language:** Python 3.12
- **Data Manipulation:** `pandas`
- **Machine Learning:** `scikit-learn`
- **Data Visualization:** `matplotlib`

---

## ⚙️ Project Workflow
1. **Data Loading & Inspection:** Loaded the dataset with `latin-1` encoding and verified structure, data types, summary statistics, and null counts (`df.info()`, `df.describe()`, `df.isnull().sum()`).
2. **Feature Selection:** Isolated `Quantity` as the predictor variable and `Sales` as the target variable.
3. **Train-Test Split:** Split the dataset into **80% training** (7,995 records) and **20% testing** (1,999 records) using `random_state=42`.
4. **Model Training:** Fitted an Ordinary Least Squares `LinearRegression` model on the training set.
5. **Evaluation & Visualization:** Evaluated predictions on the test set using Mean Absolute Error (MAE) and $R^2$ score, then plotted actual sales vs. the regression line.

---

## 📈 Model Results

### Learned Regression Equation
$$\text{Sales} = 52.70 \times \text{Quantity} + 26.93$$

| Metric / Parameter | Value |
| :--- | :--- |
| **Model Coefficient (Slope)** | `52.6983` |
| **Model Intercept** | `26.9269` |
| **Mean Absolute Error (MAE)** | `274.37` |
| **$R^2$ Score** | `0.0387` |

### Key Takeaway
While `Quantity` shows a positive linear relationship with `Sales` (~$52.70 increase per additional unit), an $R^2$ score of **0.0387** indicates that quantity alone explains roughly **3.87%** of the variance in sales—highlighting the wide price differences across product categories and discounts.

---

## 🚀 Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Rupasivakumar/Sales-prediction-using-Multiple-linear-regression.git](https://github.com/Rupasivakumar/Sales-prediction-using-Multiple-linear-regression.git)
   cd Sales-prediction-using-Multiple-linear-regression
