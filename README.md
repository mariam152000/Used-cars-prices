# Used Car Price Prediction (India) — Machine Learning Model


### Project Overview
This project builds a **regression model** to predict the resale price (in Lakh ₹) of used cars based on features like brand, model year, mileage, engine capacity, power, location, fuel type, transmission, and more.

Dataset: `train.csv` – Real used car listings from India (originally from Analytics Vidhya / CarDekho)

---

### Model Performance (Final Model: Ridge Regression)

| Metric           | Score       |
|------------------|-------------|
| **Test R²**      | **0.716**   |
| **Test RMSE**   | **6.35 Lakh** |
| **Test MAE**     | **3.71 Lakh** |

> This means the model can predict car prices with an average error of ~₹3.7 Lakh — very solid for the used car market!

---

### Features Used
| Feature               | Type        | Notes                             |
|-----------------------|------------|-----------------------------------|
| Year                  | Cleaned    | Age calculated internally         |
| Kilometers_Driven     | Capped at 99th percentile | Removed extreme outliers         |
| Fuel_Type             | Label Encoded |
| Transmission          | Label Encoded |
| Owner_Type            | Ordinal (1st → 4th+) |
| Mileage               | Extracted numeric value (kmpl/kmkg) |
| Engine                | Converted to CC (float) |
| Power                 | Converted to bhp (float), imputed median |
| Seats                 | Filled with median (5) |
| Location              | Label Encoded |
| New_Price             | Converted Lakh/Cr → actual ₹ (used only if available) |

---

### Key Techniques Applied
- Comprehensive data cleaning & feature engineering
- Outlier handling (99th percentile cap on kms)
- Proper encoding of categorical variables
- Handling `null bhp`, mixed units, and missing values
- **Ridge Regression with GridSearchCV** for regularization
- Prevents overfitting compared to plain Linear Regression

**Result**: Slight improvement over baseline Linear Regression (~0.715 → **0.716 R²**) with more stable coefficients.

---

