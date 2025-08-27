# 📊 ETF Machine Learning Analysis
<p align="center">
  <img width="677" height="598" alt="Cover page" src="https://github.com/user-attachments/assets/05de7fa5-12c7-4527-bd7f-28a9ccd65953" />
</p>


## Overview
This project analyzes **Exchange-Traded Funds (ETFs)** to answer three key questions:  

1. How can ETFs be grouped based on their characteristics?  
2. Can we predict their investment style (Blend, Value, Growth)?  
3. Can we predict ETF profitability based on financial features?  

We applied **machine learning techniques**, including **clustering**, **classification**, and **regression**, to provide actionable insights for both investors and fund managers.  

---

## Dataset
[ETF dataset](https://www.kaggle.com/datasets/stefanoleone992/mutual-funds-and-etfs)

The dataset includes:

- **Performance Metrics**: Returns, Sharpe ratio, category-based returns  
- **Market Metrics**: Price ratios (P/E), 52-week high/low variations  
- **Risk Metrics**: Beta, alpha, volatility  
- **Fund Characteristics**: Investment strategy, inception date  

**Preprocessing Steps:**
- Handled missing values  
- Normalized numerical features  
- Applied correlation-based feature selection  
- Encoded categorical variables (investment style)  

---

## 1️⃣ Clustering ETFs
**Objective:** Group ETFs by financial characteristics to identify patterns.  

**Methodology:**
- Feature selection based on correlation thresholds to reduce multicollinearity  
- Dimensionality reduction with **PCA** to preserve variance  
- **K-Means** clustering into 4 clusters  

**Cluster Insights:**
- Cluster 0: Low returns, low risk (e.g., technology ETFs)  
- Cluster 1: High returns, high risk (e.g., energy ETFs)  
- Cluster 2: Moderate returns, high liquidity  
- Cluster 3: Extreme returns, highly volatile  

**Practical Use:** Helps in portfolio construction, strategy selection, and risk management.  

<img width="2048" height="2009" alt="Cluster comparison" src="https://github.com/user-attachments/assets/68442ae9-d687-4bef-86cb-3bb9e921ce70" />


---

## 2️⃣ Classifying Investment Styles
**Objective:** Predict ETF investment style: Blend, Value, Growth  

**Models Tested:** XGBoost, Random Forest, Logistic Regression, Decision Tree  

**Model Performance:**
- **XGBoost:** 85.76% accuracy ✅  
- Random Forest: 84.57%  
- Logistic Regression: 79.53%  
- Decision Tree: 69.44%  

**Feature Group Analysis (PCA + Groups):**
- **Market Performance Features:** 73% accuracy (strongest predictor, e.g., week52_high/low changes, P/E ratios)  
- **Fund Sector Features:** 74.48% accuracy (sector exposure, e.g., technology, healthcare)  
- **Fund Performance Features:** 67.95% accuracy (historical returns)  
- **Risk Metrics Features:** 59.05% accuracy  
- **Fund Characteristics:** 52.52% accuracy  
- **Asset Allocation:** 43.03% accuracy  

**Takeaways:** Market and sector metrics are most predictive. XGBoost and Random Forest provide the best classification performance.  
<img width="1633" height="772" alt="Model performance" src="https://github.com/user-attachments/assets/52fac68b-f892-4fc0-b323-025204571f76" />

<img width="1000" height="600" alt="Accuracy comparison by feature groups" src="https://github.com/user-attachments/assets/d6531112-8ab3-40af-a54f-848106afe54c" />


---

## 3️⃣ Predicting Profitability
**Objective:** Predict ETF profitability based on features  

**Methodology:** Gradient Boosting, Random Forest, Ridge Regression; feature selection applied for best predictors  

**Best Model:** Gradient Boosting  
- **R² (Test Set):** 0.6995 (~70% variance explained)  
- **RMSE:** 0.2743  

**Most Important Features:**
- **week52_low_change (0.1997):** Momentum/rebound effect  
- **fund_beta_3years (0.1575):** Risk-adjusted return  
- **fund_return_2018 (0.1117):** Historical resilience indicator  

**Practical Use:** Prioritize ETFs with strong rebound momentum while considering risk and historical performance to inform investment decisions.  

<img width="800" height="600" alt="Predicted vs actual values" src="https://github.com/user-attachments/assets/c6c98cc3-1fcf-48e2-9425-0de548b6c315" />


---

## Key Takeaways
- **Clustering:** Helps identify ETF patterns for portfolio construction and risk management  
- **Classification:** Accurately predicts investment style using market and sector features  
- **Regression:** Predicts profitability with high R²; highlights key predictors like week52_low_change  
- **Practical Impact:** Combines machine learning insights with actionable investment strategies  

---

## Future Directions
- Incorporate macroeconomic indicators (e.g., interest rates, inflation)  
- Explore deep learning models for more complex patterns  
- Extend analysis to mutual funds or individual stock datasets  

---

## Tools & Libraries
Python · Pandas · NumPy · Scikit-learn · XGBoost · Matplotlib · Seaborn · Plotly · PCA · K-Means · Gradient Boosting
