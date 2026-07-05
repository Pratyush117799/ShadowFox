# Boston House Price Prediction Model

An end-to-end Machine Learning pipeline developed to accurately predict real estate values in Boston using socio-economic and structural features. This project strictly covers rigorous exploratory data analysis (EDA), custom feature engineering, outlier mitigation, and hyperparameter tuning.

##  Key Results
* **Best Model:** Tuned Gradient Boosting Regressor (Optimized via 5-Fold Grid Search)
* **Performance Metrics:** \(R^2\) Score = `[Insert your R2 score here]` | RMSE = `[Insert your RMSE score here]`
* **Top Value Drivers:** Room Count (`RM`) and Lower Status Population % (`LSTAT`)

##  Project Pipeline Structure

### 1. Advanced Preprocessing
* Handled extreme outliers across heavily skewed variables (`CRIM`, `ZN`, `B`) using Interquartile Range (IQR) capping.
* Applied log transforms (`np.log1p`) to mitigate structural skewness in linear contexts.
* Engineered custom domain indicators: `ROOM_AGE_RATIO` and `TAX_PER_DIS`.

### 2. Model Selection & Comparison
Evaluated three core architectures across 5 Cross-Validation Folds:
1. **Linear Regression** (Parametric baseline)
2. **Decision Tree Regressor** (Non-linear baseline)
3. **Gradient Boosting Regressor** (Advanced Ensemble - Best Performer)

### 3. Hyperparameter Fine-Tuning
Utilized `GridSearchCV` to automatically map out optimal parameters for learning rate, estimator volume, and maximum tree depths.

