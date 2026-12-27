# Task 01: Regression by Hand

## Project
A beginner-friendly simple linear regression analysis using the real Diabetes dataset included with Scikit-learn.

## Objective
Fit a simple linear regression model, interpret its intercept and slope, and plot and discuss residuals.

## Variables
- **Predictor (X):** BMI (standardized feature)
- **Target (y):** Quantitative diabetes disease-progression measure one year after baseline

The BMI feature is standardized in the supplied dataset; it is not raw BMI in kg/m².

## Files
- `regression_by_hand.ipynb` — complete notebook with data exploration, manual least-squares calculations, Scikit-learn model, fitted-line plot, residual plot, metrics, and interpretation.
- `requirements.txt` — Python dependencies.

## How to run
1. Install Python 3.9 or newer.
2. Clone or download this repository.
3. Open a terminal in the project folder.
4. Create and activate a virtual environment (recommended).
5. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

6. Start Jupyter:

   ```bash
   jupyter notebook
   ```

7. Open `regression_by_hand.ipynb` and choose **Kernel → Restart & Run All**.

The dataset is loaded using Scikit-learn, so a working internet connection is not required to download a separate data file.

## Methods
The notebook calculates the least-squares slope and intercept directly, verifies them against `sklearn.linear_model.LinearRegression`, plots the fitted line, calculates residuals as observed minus predicted, and visualizes residuals against fitted values.
<<<<<<< HEAD

## Important note
This is an educational statistical exercise, not a medical prediction or diagnostic tool. The reported metrics are calculated on the training observations and should not be interpreted as out-of-sample performance.
=======
>>>>>>> 08ea43dd43670bf763df07490232301b0eb27c76
