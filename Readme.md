# MSCS 634 – Project Deliverable 4

**Comprehensive Data Mining and Predictive Analytics on Online Retail Data**

**Course:** MSCS 634 – Advanced Big Data and Data Mining (Spring 2026)  
**Institution:** University of the Cumberlands  
**Team Members:** Mazen Abdul Rahman Mohammed · Aashish Shrestha · Mahesh Gaire  
**Date:** February 2026

---

## Project Overview

This project analyzes the **Online Retail** dataset across four deliverables, moving from data cleaning and EDA to regression, classification, clustering, and association rule mining. The goal is to summarize what the data shows and how those findings can support e-commerce decisions.

Deliverable 4 serves as the **integrated capstone**, consolidating all prior analyses, findings, and methodological decisions into a unified submission.

---

## Dataset Summary

- **Dataset:** Online Retail (UCI Machine Learning Repository / Kaggle)
- **Domain:** E-commerce transactional data
- **Raw Records:** 541,909 transactions
- **Time Period:** December 2010 – December 2011
- **Attributes:** InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country

After rigorous cleaning, the final analytical dataset contained approximately **392,692 valid transactions** with no missing values.

---

## Project Steps

### 1. Data Collection, Cleaning, and Exploration (Deliverable 1)

Key preprocessing steps included:

- Removal of cancelled transactions, duplicates, and invalid quantities/prices
- Elimination of records missing `CustomerID` or `Description`
- Conversion of `InvoiceDate` to datetime
- Feature creation: `TotalPrice = Quantity × UnitPrice`

Exploratory analysis highlighted:

- Heavy right skew and extreme outliers in monetary variables
- Strong seasonal trends with revenue peaking in November
- Dominance of UK-based transactions (majority of revenue across 38 countries)
- Evidence of multiple purchasing behaviors (bulk vs. premium buyers)

---

### 2. Regression Modeling and Revenue Prediction (Deliverable 2)

Transactions were aggregated to the **invoice level** (~18,500 invoices), producing engineered features related to:

- Quantity metrics (e.g., total quantity, line items, unique products)
- Price statistics (e.g., mean, min/max, price range, standard deviation)
- Temporal patterns (hour, day of week, month, weekend flag)
- Geographic indicator (`IsUK`)

Regression models applied:

- Multiple Linear Regression
- Ridge Regression (L2)
- Lasso Regression (L1)

Major results:

- Models achieved **R² consistently > 0.7** on both test split and cross-validation
- Regularization improved stability and generalization under correlated predictors
- Quantity and price features were consistently the strongest drivers of invoice revenue
- Temporal features contributed modest incremental predictive value

---

### 3. Classification, Clustering, and Pattern Mining (Deliverable 3)

#### Classification — High-Value Customer Prediction

- Models: Decision Tree (baseline + tuned) and k-NN
- Approach: Temporal feature/label split to avoid leakage (predicting future customer value from past behavior)
- Outcome: Tuned Decision Tree improved generalization (notably AUC-ROC and F1), while k-NN produced strong overall accuracy
- Strongest predictors: **Monetary spend** and **product diversity**

#### Clustering — Customer Segmentation (K-Means on RFM)

- Segmented **3,564 customers** into **4 clusters**
- Optimal k selected using Elbow + Silhouette (silhouette ≈ 0.54 at k=4)
- Interpretable segments:
  - Hibernating / inactive customers
  - Core customers
  - High-value loyalists
  - VIP champions

#### Association Rule Mining — Co-Purchase Patterns

- Method: Apriori on UK transactions
- Output: High-lift product association rules
- Use cases: Bundling, cross-selling recommendations, store layout, and inventory alignment

---

## Major Findings and Business Insights

1. Feature engineering (aggregation + transformations) materially improved modeling performance and interpretability.
2. Revenue is primarily explained by basket structure and pricing (quantity, number of line items, unit price).
3. Customer behavior is heterogeneous: clustering reveals segments with vastly different frequency and monetary value.
4. Classification enables proactive targeting by identifying likely future high-value customers.
5. Association rules provide direct merchandising value via “frequently bought together” patterns.
6. Seasonality and time-of-day effects are present and can support operational planning.

---

## Practical Applications

- Revenue forecasting and anomaly detection
- Customer segmentation and targeted marketing
- Retention strategy and loyalty tier design
- Product bundling and recommendation systems
- Demand planning and inventory optimization

---

## Ethical Considerations

- **Privacy and data sensitivity:** The dataset contains pseudonymous `CustomerID` values with no direct personal identifiers. Analyses are performed at aggregated invoice and customer levels to avoid revealing individual purchase details.
- **Bias and representativeness:** Transactions are heavily UK-centric, which may bias models and insights toward UK purchasing behavior. This limitation is acknowledged when generalizing results to other regions.
- **Fairness in targeting:** Customer segmentation and high-value prediction could lead to unequal marketing treatment. We mitigate this by using transparent features (RFM+) and by framing outputs as decision support rather than automated exclusion.
- **Leakage prevention:** Temporal train/label splitting prevents using future information to predict current behavior, reducing overly optimistic performance and unfair decision-making.

---

## Conclusion

This deliverable consolidates the end-to-end analysis of the Online Retail dataset, demonstrating how cleaned transactional data can support **predictive modeling** (regression and classification) and **descriptive pattern discovery** (clustering and association rules). The combined results provide both technical validation (strong generalization performance) and practical value for e-commerce decision-making.

---

## Notes

- The dataset file may be excluded from the repository due to size constraints; obtain it from UCI or Kaggle and place it in the project root if needed.
- Run the notebook top-to-bottom to reproduce results.
