# SALES-PREDICTION--MULTI-LINEAR-REGRESSION
# Multiple Linear Regression

## Project Overview
This project implements Multiple Linear Regression using Python and the Sample Superstore dataset. The model is trained to predict Sales based on multiple independent variables.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn

## Dataset
**Sample - Superstore.csv**

The dataset contains sales-related information used for building the regression model.

## Independent and Dependent Variables
- **Independent Variables (X):**
  - Quantity
  - Discount
  - Profit
- **Dependent Variable (y):**
  - Sales

## Steps Performed
1. Imported the required Python libraries.
2. Loaded the dataset using Pandas.
3. Explored and summarized the dataset.
4. Selected independent and dependent variables.
5. Split the dataset into training and testing sets.
6. Created a Multiple Linear Regression model.
7. Trained the model using `fit()`.
8. Predicted sales using `predict()`.
9. Visualized Actual Sales vs Predicted Sales.
10. Evaluated the model using R² Score and Mean Squared Error.

## Visualization
An Actual vs Predicted Sales scatter plot was created to compare the actual sales values with the model's predicted sales values.

## Key Functions Used
- `pd.read_csv()`
- `df.head()`
- `df.info()`
- `df.describe()`
- `train_test_split()`
- `LinearRegression()`
- `model.fit()`
- `model.predict()`
- `r2_score()`
- `mean_squared_error()`
- `plt.scatter()`

## How to Run
1. Clone or download this repository.
2. Install the required libraries.
3. Place the dataset in the project folder.
4. Open the Jupyter Notebook.
5. Run all the cells to execute the project.

## Project Purpose
The purpose of this project is to understand Multiple Linear Regression, train a machine learning model using multiple independent variables, and predict sales values.

## Author
HARI PRIYA.B
BSc CS With AI
