# Task 2 - Data Preprocessing & Feature Engineering

## 📌 Objective
The goal of this task is to preprocess the dataset and perform feature engineering to make it suitable for machine learning models.

## ⚙️ Steps Performed
1. **Data Cleaning**
   - Handled missing values.
   - Removed duplicates.
   - Converted categorical columns into proper format.

2. **Feature Engineering**
   - Extracted features from `Order Date` and `Ship Date` (Year, Month, Day, Week).
   - Created new features like shipping duration (`Ship Date - Order Date`).
   - Encoded categorical variables using **Label Encoding / One-Hot Encoding**.
   - Normalized numerical columns where necessary.

3. **Data Splitting**
   - Split dataset into **train** and **test** sets for model training.

## 📊 Output
- Preprocessed dataset (`preprocessed_train.csv`)
- Engineered features added to dataset.

## 🚀 How to Run
```bash
pip install -r requirements.txt
streamlit run app.py

