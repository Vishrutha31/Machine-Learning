# Machine-Learning
### From raw data to model evaluation

A practical notebook collection for learning how machine learning models fit data, make predictions, and get evaluated. The exercises cover regression, regularization, cross-validation, and classification using Python’s scientific computing tools.

## Learning path

**01 · Fit a model**  
Explore linear, quadratic, and cubic regression, then compare predictions with observed data.

**02 · Control model complexity**  
Compare ordinary least squares, Ridge regression, and a Lasso-style approach to see how regularization affects results.

**03 · Evaluate performance**  
Use mean squared error and five-fold cross-validation to examine model performance.

**04 · Classify examples**  
Train classifiers on banknote data and review evaluation metrics, decision thresholds, and a decision tree comparison.

## Explore the notebooks

### 📈 Regression

- **Linear regression** — Explore how study hours relate to marks and make a prediction.  
  `linear-regression.ipynb`
- **Quadratic curves** — Fit a second-degree polynomial using a design matrix.  
  `2 degree polynomial.ipynb`
- **Cubic curves** — Build and evaluate a third-degree model with scikit-learn.  
  `3 degree polynomial.ipynb`

### 🧰 Improving models

- **Regularization** — Compare OLS, Ridge, and a Lasso-style solution.  
  `regularization.ipynb`
- **Regression methods in practice** — Try these approaches on synthetic data.  
  `activity 1.ipynb`

### ✅ Testing and classification

- **Cross-validation** — Test linear regression across five data folds.  
  `kfold.ipynb`
- **Banknote classification** — Explore logistic regression, evaluation metrics, and decision trees.  
  `activity 2.ipynb`

## Tools

- Python 3
- Jupyter Notebook or JupyterLab
- NumPy
- pandas
- Matplotlib
- scikit-learn

Install the required packages:

```bash
python -m pip install numpy pandas matplotlib scikit-learn jupyter
```

## Run the notebooks

1. Clone or download this repository.
2. Install the packages listed above.
3. Add any required dataset files to the project folder.
4. Start Jupyter from that folder:

   ```bash
   jupyter notebook
   ```

5. Open a notebook and run its cells.

Each notebook is a separate exercise and can be explored on its own.

## Dataset setup

The following notebooks expect data files in the project folder:

| Notebook | Required file | Expected columns or format |
|---|---|---|
| `2 degree polynomial.ipynb` | `Degree 2 Polynomial.csv` | `X`, `Y` |
| `kfold.ipynb` | `k_fold_linear_regression (2).csv` | `Hours_Studied`, `Marks` |
| `linear-regression.ipynb` | `linear_regression.csv` | `Hours_Studied`, `Marks` |
| `activity 2.ipynb` | `data_banknote_authentication.txt` | Four feature columns followed by the class label |

These data files are not included in the repository. The notebooks `activity 1.ipynb`, `3 degree polynomial.ipynb`, and `regularization.ipynb` generate their example data directly.
```
