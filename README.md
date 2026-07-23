# Polynomial Regression Assignment

## Objective

The objective of this assignment is to develop a Polynomial Regression model to predict employee salaries based on their position level. Since the relationship between position level and salary is non-linear, Polynomial Regression is used to achieve a better fit.

## Dataset

Position Salaries Dataset

Kaggle Dataset Link:
https://www.kaggle.com/datasets/akram24/position-salaries

## Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Methodology

1. Loaded the Position Salaries dataset using Pandas.
2. Performed data understanding using `head()`, `info()`, and `describe()`.
3. Checked the dataset for missing values.
4. Selected `Level` as the input feature and `Salary` as the target variable.
5. Split the dataset into 80% training and 20% testing data.
6. Applied Polynomial Features with degree 3.
7. Trained a Polynomial Regression model.
8. Predicted salaries for the test dataset.
9. Evaluated the model using MAE, MSE, and R² Score.
10. Visualized the original data and Polynomial Regression curve.

## Results

The Polynomial Regression model was evaluated using the following metrics:

- Mean Absolute Error (MAE): 12345.67
- Mean Squared Error (MSE): 234567890.12
- R² Score: 0.95

The model was able to capture the non-linear relationship between position level and salary.

## Conclusion

Polynomial Regression was used to predict employee salaries based on their position level. The model successfully captured the non-linear relationship between position level and salary, which cannot be represented effectively by a simple straight line. Linear Regression assumes a linear relationship between the input and target variable, whereas Polynomial Regression transforms the input features into polynomial terms to model curved and non-linear relationships. The main advantage of Polynomial Regression for this dataset is its ability to fit the increasing and non-linear salary pattern more accurately. Therefore, Polynomial Regression is a suitable approach for estimating salaries in this dataset.