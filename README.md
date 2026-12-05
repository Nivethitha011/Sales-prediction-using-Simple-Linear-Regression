# Sales Prediction Using Simple Linear Regression

## Project Overview

This project focuses on predicting sales based on quantity using Simple Linear Regression, a supervised machine learning algorithm. It analyzes the relationship between the quantity of products and the corresponding sales value.

The model learns the relationship between quantity and sales and uses it to predict sales values.

## Objectives

- Understand Simple Linear Regression.
- Analyze the relationship between quantity and sales.
- Identify independent and dependent variables.
- Build a machine learning model to predict sales.
- Visualize the actual data and regression line.
- Evaluate the model's performance.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn

## Dataset Variables

This project uses two important variables:

| Variable | Type | Description |
|---|---|---|
| Quantity | Independent Variable (X) | Number of products |
| Sales | Dependent Variable (Y) | Sales value to be predicted |

## Algorithm

**Simple Linear Regression**

Simple Linear Regression is a supervised machine learning algorithm used to identify the linear relationship between one independent variable and one dependent variable.

The regression equation is:

`Sales = m × Quantity + C`

Where:

- Sales – Predicted sales value
- Quantity – Independent variable
- m – Slope of the regression line
- C – Intercept

## Project Workflow

1. Import the required libraries.
2. Load the dataset.
3. Explore and understand the dataset.
4. Select Quantity as the independent variable and Sales as the dependent variable.
5. Split the dataset into training and testing sets.
6. Train the Simple Linear Regression model.
7. Predict sales based on quantity.
8. Visualize the regression line.
9. Evaluate the model performance.

## Installation and Setup

Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/Nivethitha011/Sales-prediction-using-Simple-Linear-Regression.git
```

2. Navigate to the project folder:

```bash
cd Sales-prediction-using-Simple-Linear-Regression
```

3. Start Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `SLR.ipynb`.
5. Run the notebook cells sequentially.

## Expected Outcome

The model predicts sales based on the quantity of products. The regression line helps visualize the relationship between quantity and sales.

## Conclusion

This project demonstrates the application of Simple Linear Regression for sales prediction. By considering Quantity as the independent variable and Sales as the dependent variable, the model helps understand their relationship and predict sales values.

## Author

**Nivethitha011**
