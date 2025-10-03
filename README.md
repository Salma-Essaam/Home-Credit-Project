# Home Credit Client Repayment Prediction

This project aims to predict whether a client can repay a loan, based on the **Home Credit Default Risk dataset**.  
The notebook includes data exploration, preprocessing, and feature engineering to prepare the dataset for machine learning models.

## Steps in the Project
- Import and explore the dataset (`application_train.csv`)  
- Identify categorical, numerical, and binary features  
- Handle missing values (drop high-NaN columns, impute low-NaN)  
- Detect and treat outliers  
- Perform univariate and bivariate visualizations  
- Prepare the cleaned dataset for machine learning models  

## Example Visualizations
- Target variable distribution (repayment vs default)  
- Average default rate by gender  
- Boxplots and scatterplots for outlier detection  

## Technologies
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- SciPy  

## Dataset
The dataset used is **Home Credit Default Risk**, available on [Kaggle](https://www.kaggle.com/c/home-credit-default-risk/data).  
It is not included in this repository due to size constraints.

## How to Run
1. Install required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy
