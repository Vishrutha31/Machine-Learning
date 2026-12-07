# Machine-Learning

This repository contains Jupyter notebooks for introductory machine learning exercises. Topics include linear and polynomial regression, regularization, cross-validation, and binary classification.

## Repository contents

| File | Description |
|---|---|
| `activity 1.ipynb` | Compares ordinary least squares, Ridge regression, and a manually calculated Lasso-style solution using synthetic data. |
| `activity 2.ipynb` | Uses the UCI Banknote Authentication dataset to explore logistic regression, classification metrics, threshold choices, cross-validation, and decision trees. |
| `2 degree polynomial.ipynb` | Fits a quadratic polynomial using a design matrix and normal equations, then evaluates and plots the fit. |
| `3 degree polynomial.ipynb` | Fits a cubic polynomial with scikit-learn, evaluates it, and plots the fitted curve. |
| `kfold.ipynb` | Demonstrates five-fold cross-validation for linear regression. |
| `linear-regression.ipynb` | Fits a linear regression model using study hours and marks, then makes a prediction. |
| `regularization.ipynb` | Compares ordinary least squares, Ridge regression, and a manually calculated Lasso-style solution using synthetic data. |

## Requirements

Use Python 3 with Jupyter Notebook or JupyterLab. Install the required libraries with:

```bash
python -m pip install numpy pandas matplotlib scikit-learn jupyter
```

## Data files

Some notebooks require data files that are not included in this repository. Place each file in the same folder as the notebooks.

- `2 degree polynomial.ipynb` requires `Degree 2 Polynomial.csv` with `X` and `Y` columns.
- `kfold.ipynb` requires `k_fold_linear_regression (2).csv` with `Hours_Studied` and `Marks` columns.
- `linear-regression.ipynb` requires `linear_regression.csv` with `Hours_Studied` and `Marks` columns.
- `activity 2.ipynb` requires `data_banknote_authentication.txt` in the UCI Banknote Authentication format: four feature columns followed by the class label.

`activity 1.ipynb`, `regularization.ipynb`, and `3 degree polynomial.ipynb` generate their example data in the notebooks and do not require external data files.

## Running a notebook

1. Clone or download this repository.
2. Install the required libraries.
3. Add any needed data files beside the notebooks.
4. Start Jupyter from the repository folder and open the notebook you want to run.

The notebooks are independent exercises and can be run separately.
```
