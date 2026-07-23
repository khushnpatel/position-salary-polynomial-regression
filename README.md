# Assignment 3: Polynomial Regression – Position Salaries

## Objective
A company wants to estimate employee salary based on position level. Since the relationship between position level and salary is non-linear (it accelerates sharply at senior levels), this project builds a **Polynomial Regression** model (degree = 3) to predict salary from position level.

## Dataset
- **Name:** Position Salaries Dataset
- **Source (Kaggle):** https://www.kaggle.com/datasets/akram24/position-salaries
- **Columns:** `Position` (job title), `Level` (numeric position level, 1–10), `Salary` (target)

> The dataset CSV is **not included** in this repository. Download it from the Kaggle link above and place it as `Position_Salaries.csv` in the project root before running the notebook.

## Libraries Used
- `pandas` – data loading and exploration
- `numpy` – numerical operations
- `matplotlib` – visualization (scatter plot, regression curve)
- `scikit-learn` – `PolynomialFeatures`, `LinearRegression`, `train_test_split`, evaluation metrics (`mean_absolute_error`, `mean_squared_error`, `r2_score`)

## Methodology
1. **Data Understanding** – Loaded the dataset, inspected the first 5 rows, identified `Level` as the input feature and `Salary` as the target, and reviewed dataset info/summary statistics.
2. **Data Preprocessing** – Checked for missing values (none found), selected `Level` as `X` and `Salary` as `y`, and split the data into 80% training / 20% testing.
3. **Model Development** – Transformed `Level` into polynomial features of degree 3 using `PolynomialFeatures`, trained a `LinearRegression` model on the transformed features (i.e., Polynomial Regression), and predicted salaries on the test set.
4. **Model Evaluation** – Evaluated predictions using MAE, MSE, and R² Score, and visualized both the raw data (scatter plot) and the fitted polynomial curve overlaid with test predictions.

## Results
| Metric | Value |
|---|---|
| MAE | ≈ 70,635.25 |
| MSE | ≈ 6,263,853,282.86 |
| R² Score | ≈ 0.8763 |

*(Exact values may vary slightly depending on the train/test split.)*

**Observations:**
1. The degree-3 polynomial curve closely follows the steep, accelerating rise in salary at senior levels — something a straight line cannot represent.
2. With only 10 rows total, an 80/20 split leaves just 2 test points, so the metrics above are indicative rather than statistically robust and can vary with the random split.
3. The model fits the overall trend well but, like any polynomial fit on a small dataset, can extrapolate poorly right at the edges of the level range (Level 1 and Level 10).

## Conclusion
This project modeled employee salary as a function of position level using Polynomial Regression (degree = 3), since a straight line cannot capture the sharp, accelerating jump in salary at senior levels (e.g., Partner to CEO). After an 80/20 train-test split and evaluation using MAE, MSE, and R² score, the polynomial model tracked the true salary curve far more closely than a linear model would.

**Linear vs. Polynomial Regression:** Linear Regression fits a single straight line (`y = b0 + b1·x`) and assumes a constant rate of change between the feature and target. Polynomial Regression instead fits a curve (`y = b0 + b1·x + b2·x² + b3·x³ + ...`) by adding higher-degree terms of the same feature, letting it model non-linear, curving relationships.

**Advantage for this dataset:** Polynomial Regression captures the sharply increasing, non-linear jump in salary at higher position levels — something a linear model would systematically underestimate at the top and misrepresent at the bottom.

## Project Structure
```
.
├── Assignment-3.ipynb       # Full notebook: EDA, preprocessing, model, evaluation, plots
├── README.md                # This file
└── requirements.txt         # Python dependencies
```

## How to Run
```bash
pip install -r requirements.txt
# Download Position_Salaries.csv from the Kaggle link above into this folder
jupyter notebook Assignment-3.ipynb
```
