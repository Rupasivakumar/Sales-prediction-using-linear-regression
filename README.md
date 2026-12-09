# Sales Prediction Using Simple Linear Regression

## Project Overview

This project focuses on analyzing retail sales data and building a predictive model using Simple Linear Regression.

The project uses the Sample Superstore dataset to understand the relationship between product quantity and sales. Python libraries are used for data loading, exploration, preprocessing, splitting the dataset into training and testing sets, model training, evaluation, and visualization.

The main objective is to study how the quantity of products ordered influences the sales amount and evaluate how accurately a linear model can predict sales from quantity alone.

## Objectives

- Load and understand the Superstore sales dataset.
- Perform exploratory data analysis (EDA) and statistical summaries.
- Identify independent and dependent variables.
- Check for missing values and inspect data types.
- Split the dataset into training and testing sets.
- Train a Simple Linear Regression model to predict sales.
- Evaluate model performance using Mean Absolute Error (MAE) and $R^2$ score.
- Visualize actual vs. predicted sales using a regression line plot.

## Dataset Description

The project uses the Sample Superstore dataset.

**Dataset Name:** `Sample - Superstore.csv`

**Dataset Information:**
- Total Records: 9,994
- Total Columns: 21
- Missing Values: 0
- File Format: CSV (`latin-1` encoding)

The dataset contains information about orders, customers, products, sales, quantity, discounts, and profits.

### Important Dataset Columns

| Column | Description |
| :--- | :--- |
| Order ID | Unique order identifier |
| Order Date | Date of the order |
| Customer Name | Name of the customer |
| Segment | Customer segment |
| Country | Country of the order |
| City | City of the order |
| Region | Sales region |
| Category | Product category |
| Sub-Category | Product sub-category |
| Sales | Sales amount (Target Variable) |
| Quantity | Number of products ordered (Feature Variable) |
| Discount | Discount applied |
| Profit | Profit earned |

## Technologies Used

- Python 3.12
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Machine Learning Approach

This project is based on Simple Linear Regression using `LinearRegression` from Scikit-learn.

The variables used are:

- **Independent Variable ($X$):** `Quantity`
- **Dependent Variable ($y$):** `Sales`

The dataset is divided into two parts using `train_test_split()` (`random_state=42`):

- **Training Data (80%):** 7,995 records
- **Testing Data (20%):** 1,999 records

## Model Results & Evaluation

After training the model on the training dataset, the following parameters and evaluation metrics were obtained on the test set:

- **Model Coefficient (Slope):** `52.6983`
- **Model Intercept:** `26.9269`
- **Regression Equation:** $\text{Sales} = 52.70 \times \text{Quantity} + 26.93$
- **Mean Absolute Error (MAE):** `274.37`
- **$R^2$ Score:** `0.0387`

**Key Insight:** Each additional unit ordered increases predicted sales by approximately **$52.70**. However, an $R^2$ score of **0.0387** shows that `Quantity` alone explains only ~3.87% of the variance in `Sales`, as product pricing varies heavily across categories, sub-categories, and discount levels.

## Project Workflow

1. Import the required Python libraries (`pandas`, `scikit-learn`, `matplotlib`).
2. Load the Sample Superstore dataset (`encoding='latin-1'`).
3. Explore the dataset using `.head()`, `.info()`, `.shape`, `.describe()`, `.columns`, and `.dtypes`.
4. Check for missing values using `.isnull().sum()`.
5. Select `Quantity` as the independent variable ($X$) and `Sales` as the dependent variable ($y$).
6. Split the dataset into 80% training and 20% testing data.
7. Fit the `LinearRegression` model and extract the coefficient and intercept.
8. Generate sales predictions on the test set and compare actual vs. predicted values.
9. Evaluate model accuracy using Mean Absolute Error (MAE) and $R^2$ score.
10. Plot a scatter graph of actual sales overlaid with the predicted regression line.

## Installation

Install the required libraries using pip:

```bash
pip install pandas numpy scikit-learn matplotlib
