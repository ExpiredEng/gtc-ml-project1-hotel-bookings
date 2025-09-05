# GTC ML Project 1 - Hotel Bookings
**Author:** Elsayed Ashraf Ramadan Bakry

## 📌 Project Overview
This project is part of the Genius Technology Center (GTC) Machine Learning Program. The goal is to perform data cleaning and preprocessing on the `hotel_bookings.csv` dataset. The cleaned dataset will later be used to build a machine learning model for predicting hotel booking cancellations.

## 🔑 Objectives
- Explore the dataset and identify data quality issues.
- Clean and preprocess the data to make it ML-ready.
- Engineer new meaningful features.
- Handle categorical encoding and prevent data leakage.
- Split the dataset into training and testing sets.

## 🛠️ Steps Performed

### Phase 1: Exploratory Data Analysis (EDA)
- Loaded the dataset and checked its structure (`.info()`, `.describe()`).
- Visualized missing values using **missingno** and seaborn heatmaps.
- Detected outliers in key numerical features (`adr`, `lead_time`) using boxplots.

### Phase 2: Data Cleaning
- **Missing Values:**
  - `company`, `agent` → replaced with `0`.
  - `country` → filled with mode (most frequent country).
  - `children` → filled with median value.
- **Duplicates:** Removed duplicate rows.
- **Outliers:** Values of `adr` above 1000 were capped at 1000.
- **Data Types:** Converted `reservation_status_date` to datetime.

### Phase 3: Feature Engineering & Preprocessing
- Created new features:
  - `total_guests = adults + children + babies`
  - `total_nights = stays_in_weekend_nights + stays_in_week_nights`
  - `is_family` = 1 if children or babies > 0, else 0.
- Removed leakage columns: `reservation_status`, `reservation_status_date`.
- Encoded categorical variables:
  - One-Hot Encoding for low-cardinality features (`meal`, `market_segment`).
  - Grouped rare `country` values into "Other".
- Split dataset into train/test sets (`80/20`).

## 📂 Repository Contents
1. **hotel_bookings.csv** – The dataset.
2. **notebook.ipynb** – Jupyter/Colab notebook with code, EDA, cleaning, and preprocessing.
3. **README.md** – This documentation.

## 🚀 How to Run
1. Open the notebook in **Google Colab** or Jupyter.
2. Upload the `hotel_bookings.csv` file.
3. Run all cells sequentially.
4. Explore the outputs of EDA, cleaning, and feature engineering.

## 📊 Future Work
- Use the cleaned dataset to build and evaluate ML models.
- Experiment with advanced feature engineering.
- Perform hyperparameter tuning and model comparison.
