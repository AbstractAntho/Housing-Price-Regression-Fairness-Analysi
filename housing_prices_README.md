# Cook County Housing Price Analysis

## Overview
This project analyzes housing data from Cook County, Illinois (~200K+ records) to understand the relationship between property characteristics, taxation, and sale price.

## Data
- Source: Cook County Assessor’s Office  
- Features: 60+ variables including property attributes, location, and tax estimates  
- Target: Sale Price (log-transformed)

## Methods
- Data cleaning:
  - Removed non-market transactions (e.g. $1 sales)
  - Filtered unrealistic values
- Transformations:
  - Log transformation of Sale Price and Building Square Feet to address skew
- Feature engineering:
  - Extracted bathrooms from text using regex
  - Created indicator variables for high-value neighborhoods
  - One-hot encoded categorical features (e.g. Wall Material)
- Outlier handling:
  - IQR-based filtering
- Exploratory Data Analysis:
  - Distribution plots, correlation heatmaps, and relationship analysis

## Modeling
- Linear regression framework for predicting log-transformed sale prices
- Focus on interpretability and feature relationships rather than black-box models

## Key Insights
- Property size is a strong predictor of price
- Data contains structural noise (non-market transactions)
- Log transformations significantly improve model behavior
- Feature engineering is critical for performance

## Tools
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
