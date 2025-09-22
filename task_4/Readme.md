# Task 4 - Feature Engineering & Preprocessing

## 📌 Objective
The goal of this task is to clean and transform the dataset into a suitable format for modeling. This step ensures data quality and creates new features that improve model performance.

## ⚙️ Steps Performed
1. **Data Cleaning**
   - Handled missing values (if any).
   - Removed duplicate rows.
   - Corrected data types (e.g., converting `Order Date` and `Ship Date` to datetime).

2. **Feature Engineering**
   - Created **new time-based features** (Year, Month, Day).
   - Extracted delivery duration (Ship Date - Order Date).
   - Encoded categorical features (Label Encoding / One-Hot Encoding).

3. **Feature Scaling**
   - Standardized/Normalized numerical features where necessary.

4. **Data Splitting**
   - Prepared train-test sets for modeling.

## 📊 Output
- Cleaned dataset ready for training.
- Additional engineered features for better insights.
- Preprocessing pipeline for model input.

## 🚀 How to Run
```bash
pip install -r requirements.txt
