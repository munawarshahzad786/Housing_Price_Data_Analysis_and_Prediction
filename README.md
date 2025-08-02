# 🏠 Housing Price Data Analysis and Prediction

This project is part of the **IBM Data Analysis with Python** course on Coursera (Module 6 - Final Peer-Graded Assignment).  
The goal is to explore, analyze, and build machine learning models using a dataset of house prices in King County, USA.

---

## 📚 Table of Contents

- [🏠 Housing Price Data Analysis and Prediction](#-housing-price-data-analysis-and-prediction)
  - [📚 Table of Contents](#-table-of-contents)
  - [📌 Project Objectives](#-project-objectives)
  - [📂 Files](#-files)
  - [📊 Dataset Info](#-dataset-info)
  - [🧪 Techniques Used](#-techniques-used)
  - [📈 Final R² Scores](#-final-r-scores)
  - [✅ Conclusion](#-conclusion)

---

## 📌 Project Objectives

- Load and inspect the housing dataset
- Perform basic data cleaning and summarization
- Explore relationships between features and house price
- Visualize data using Seaborn and Matplotlib
- Apply linear regression to predict house prices
- Use polynomial and ridge regression to improve accuracy
- Evaluate model performance using the R² score

---

## 📂 Files

- `Housing_Price_Data_Analysis_and_Prediction.ipynb` — Jupyter Notebook with all code, visualizations, and models
- `housing.csv` — Dataset of housing records

---

## 📊 Dataset Info

- Total Records: 21,613 rows
- Features include:  
  `price`, `bedrooms`, `bathrooms`, `sqft_living`, `sqft_lot`, `floors`,  
  `waterfront`, `view`, `condition`, `grade`, `zipcode`, and others
- Source: [King County House Sales Dataset](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction)

---

## 🧪 Techniques Used

- **Pandas**: data loading, inspection, and wrangling  
- **Seaborn/Matplotlib**: data visualization (`boxplot`, `regplot`, etc.)  
- **Sklearn**: machine learning models  
  - Simple Linear Regression  
  - Multiple Linear Regression  
  - Polynomial Regression + Pipeline  
  - Ridge Regression (L2 Regularization)

---

## 📈 Final R² Scores

- Simple Linear Regression (sqft_living): **~0.49**
- Multiple Linear Regression (10 features): **~0.65**
- Polynomial + Ridge Regression: **0.695**

> R² value near 1 indicates better model accuracy.

---

## ✅ Conclusion

The analysis shows that features like `sqft_living`, `grade`, and `waterfront` have strong influence on house prices.  
After testing several models, the **Polynomial + Ridge Regression** gave the highest R² score (~0.695),  
which means the model explains around 70% of the variation in house prices — a reasonably good prediction for this dataset.

---

**Author:** Muhammad Munawar Shahzad  