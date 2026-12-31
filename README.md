# Apartment Rental Price Analysis & Prediction

## Project Overview

This project explores apartment rental prices using Python, statistical analysis, data visualization, and machine learning techniques.

The objective is to investigate rental price patterns and evaluate how effectively apartment characteristics can predict rental prices.

## Dataset

The dataset is obtained from the Kaggle competition **Two Sigma Connect: Rental Listing Inquiries**.

- Original dataset: 49,352 listings
- Total columns: 15
- Observations after filtering: 48,379
- Target variable: Price
- Prediction type: Regression

[View Dataset on Kaggle](https://www.kaggle.com/competitions/two-sigma-connect-rental-listing-inquiries/data)

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning |
| Jupyter Notebook | Development environment |

## Project Workflow

### 1. Exploratory Data Analysis (EDA)

- Dataset structure and data types
- Descriptive statistics
- Missing value analysis
- Correlation analysis
- Price distribution analysis

### 2. Data Cleaning

- Outlier detection using the IQR method
- Percentile-based price filtering
- Data type conversion
- Distribution analysis before and after filtering

### 3. Feature Engineering

- Ordinal encoding
- Polynomial feature transformation
- Feature correlation analysis

### 4. Data Visualization

- Histograms
- Box plots
- Scatter plots
- Correlation heatmaps
- Model performance charts

### 5. Machine Learning

The following models and baseline methods were evaluated:

- Linear Regression with polynomial features
- Decision Tree Regressor
- Mean Baseline
- Median Baseline

## Model Performance

The dataset was filtered by rental price before an 80/20 train-test split.

| Model | Train MAE | Test MAE | Test RMSE |
|-------|----------:|---------:|----------:|
| Linear Regression | 855.87 | 855.06 | 1,222.70 |
| Decision Tree | 756.70 | 753.99 | 1,073.88 |

The Decision Tree achieved the lowest test error among the evaluated regression models on this split.

## Key Findings

- Bathrooms showed a positive correlation of 0.6719 with rental prices in the filtered dataset.
- Bedrooms showed a positive correlation of 0.5459 with rental prices.
- Price filtering reduced skewness from 177.69 to 2.03.
- The Decision Tree outperformed Linear Regression on the selected test set.

## Limitations

The predictive models use only bedrooms and bathrooms as original input features.

Additional information such as location, apartment size, amenities, and property condition could improve predictive performance.

Price filtering was performed before splitting the dataset. Future evaluations should determine filtering thresholds using training data only and retain an independent test set.

## Project File

[View Full Jupyter Notebook](ML_Intro.ipynb)

## Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis
- Statistical Analysis
- Data Visualization
- Feature Engineering
- Predictive Modeling
- Model Evaluation

## Author

**Daler Abduvoxidov**

Data Science & Machine Learning Student

This project was completed as part of my academic learning and practical machine learning development.
