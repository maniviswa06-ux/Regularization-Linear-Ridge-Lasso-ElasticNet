<div align="center">

# Regularization in Machine Learning
### A comparison of Linear, Ridge, Lasso & ElasticNet Regression

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Regression-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Project-Learning%20Project-blue)

**Exploring how regularization changes model coefficients and regression performance.**

</div>

![Project banner](assets/regularization-banner.png)

## Overview

This project implements and compares four regression algorithms on the **California Housing dataset** using Python and Scikit-learn. It explores ordinary least squares regression and three regularized approaches, then evaluates their predictions on a held-out test set.

The main learning goal is to understand how L1 and L2 penalties influence model coefficients and how model performance can be compared using regression metrics.

## Models covered

| Model | Regularization | Main idea |
|---|---|---|
| Linear Regression | None | Fits a linear relationship by minimizing residual sum of squares. |
| Ridge Regression | L2 | Penalizes large squared coefficients; generally shrinks coefficients toward zero. |
| Lasso Regression | L1 | Penalizes absolute coefficient values and can set some coefficients to zero. |
| ElasticNet | L1 + L2 | Combines the penalties used by Lasso and Ridge. |

## Workflow

```mermaid
flowchart TD
    A[Load California Housing dataset] --> B[Create feature matrix X and target y]
    B --> C[Select first 350 observations]
    C --> D[Train-test split: 80% / 20%]
    D --> E[Train four regression models]
    E --> F[Inspect and visualize coefficients]
    F --> G[Predict on test data]
    G --> H[Evaluate with MSE and R²]
    H --> I[Compare model results]
```

## Dataset and experiment setup

- **Dataset:** California Housing (`fetch_california_housing` from Scikit-learn)
- **Features:** 8 numerical input features
- **Target:** Median house value
- **Rows used in this notebook:** First 350 observations (`X.head(350)` and `y[:350]`)
- **Train/test split:** 80% training and 20% testing
- **Random state:** `123`

> **Scope note:** This notebook intentionally uses the first 350 observations as a small learning experiment. Results from this subset should not be treated as a benchmark for the full California Housing dataset.

## Model configuration

The notebook uses the following model settings:

| Model | Configuration |
|---|---|
| Linear Regression | `LinearRegression()` |
| Ridge | `Ridge(alpha=1.0)` |
| Lasso | `Lasso(alpha=0.1)` |
| ElasticNet | `ElasticNet(l1_ratio=0.1)` |

## Evaluation metrics

The trained models generate predictions for the held-out test data. Their performance is assessed with:

- **Mean Squared Error (MSE):** The average squared difference between actual and predicted target values. Lower is better.
- **R² score:** Measures the proportion of target variation explained by the model relative to predicting the test-set mean. Higher is generally better; it can be negative when the model performs worse than that baseline.

The notebook also prints each model's learned coefficients and plots feature coefficients to help compare how the models treat the input features.

## Repository structure

```text
regularization-project/
├── Regularization.ipynb
├── README.md
└── assets/
    └── regularization-banner.png
```

## Getting started

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_FOLDER>
```

### 2. Install dependencies

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Regularization.ipynb` and run the cells from top to bottom. The California Housing dataset is fetched through Scikit-learn, so an internet connection may be needed the first time it is downloaded.

## Key takeaways

- Regularization adds a penalty to discourage overly large model coefficients.
- Ridge uses an L2 penalty, Lasso uses an L1 penalty, and ElasticNet combines both.
- Coefficient values help illustrate how regularization affects the fitted models.
- Test-set MSE and R² provide complementary views of predictive performance.
- A regularized model does not automatically generalize better; this must be checked on unseen data.

## Possible next steps

- Standardize features before fitting Ridge, Lasso, and ElasticNet so the penalty is applied fairly across differently scaled features.
- Tune `alpha` and `l1_ratio` using cross-validation.
- Evaluate with additional metrics such as MAE and RMSE.
- Repeat the experiment on the full dataset and compare the results.
- Add residual plots and actual-versus-predicted visualizations.

## Tools and libraries

`Python` · `NumPy` · `Pandas` · `Matplotlib` · `Scikit-learn` · `Jupyter Notebook`

## Author

**[Your Name]**  
*Aspiring Data Scientist | Machine Learning Enthusiast*

---

If you find this project useful, feel free to ⭐ the repository. Feedback and suggestions are welcome.
