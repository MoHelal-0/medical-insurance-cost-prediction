# Medical Insurance Cost Prediction Using Random Forest

A machine learning regression project to predict individual medical insurance charges (`charges`) based on age, sex, body mass index (`BMI`), number of children, smoking status, and region.

## Dataset Overview
- **Dataset File:** `insurance.csv`
- **Size:** 1,338 rows and 7 columns (no missing values)
- **Target:** `charges`
- **Features:** `age`, `sex`, `bmi`, `children`, `smoker`, `region`

## Workflow
1. **Data Exploration:** Inspected dataset shape, column data types, and checked for missing values.
2. **Feature Preparation:** Separated `charges` as the target (`y`) and converted categorical columns (`sex`, `smoker`, `region`) into numerical features using One-Hot Encoding (`pd.get_dummies` with `drop_first=True`).
3. **Train-Test Split:** Split the dataset into 80% training (`train`) and 20% testing (`test`) sets using `random_state=42`.
4. **Model Training:** Trained a `RandomForestRegressor` with the following configuration:
   - `n_estimators=100`
   - `max_depth=5`
   - `min_samples_leaf=3`
   - `random_state=42`

## Results

| Metric | Train | Test |
| :--- | :---: | :---: |
| **R² Score** | 0.88216495 | 0.87726179 |
| **MAE** | 2282.53059270 | 2509.37984223 |
| **RMSE** | 4124.02224522 | 4365.19767066 |

Results are closely aligned between the training and testing sets, indicating balanced performance without noticeable overfitting under these settings.

## How to Run
1. Ensure `pandas`, `numpy`, `scikit-learn`, and `jupyter` are installed.
2. Place `insurance.csv` in the same directory as the notebook.
3. Run the cells in `Model ML With Random Forest Algorithm.ipynb` in order.
```[cite: 1]

خده كوبي وحطه في الـ `README.md` على GitHub، ولو حابب أي تعديل تاني أنا جاهز!
