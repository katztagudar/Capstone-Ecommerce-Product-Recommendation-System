# Capstone-Ecommerce-Product-Recommendation-System
Capstone Project  for the design and evaluation of a content-based recommendation model
## Project Overview
The system helps customers discover similar products quickly and easily.

## Problem Statement
Help customers find the right products through smarter recommendations

## Dataset
Kaggle Amazon Products Dataset 2026 (US)
https://www.kaggle.com/datasets/flybyapis/amazon-products-dataset-2026-us/data

The primary output is the product recommendation ranking, based on calculated similarity scores. 
Since this is a content-based recommendation system, there is no supervised dependent variable in the current model

## Tools and Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn and Jupyter Notebook/Google Colab 

## Machine Learning Model
Hybrid Content-Based Recommendation Model

## Model Results
The Hybrid Content-Based Recommendation Model is the strongest option, based on category matching performance.
70% text similarity
20% category similarity
10% price similarity

#Test Results:
Hybrid Model: Highest category matching performance at 98%.
TF-IDF Model: Highest catalog coverage at 34.42%.
Popularity Model: Highest category diversity at 60%, but very limited product coverage.

## Ethical AI and Fairness Audit
The Ethical AI and Fairness Audit examined potential biases in the eCommerce recommendation system, focusing on product visibility, popularity bias, and category diversity.
The popularity-based model demonstrated substantial recommendation concentration, with catalog coverage of only 0.09%.
The hybrid model achieved broader catalog coverage of 34.07%, although its category diversity was lower than that of the TF-IDF model.
Demographic fairness could not be evaluated because the dataset does not contain customer demographic or behavioral information.
Future improvements should focus on balanced product exposure, recommendation transparency, and fairness monitoring.

#Limitations
No customer browsing or purchase history.
Limited to 5,500 products.
Some product information is missing or may become outdated.
Recommendations are based on product similarities, not individual preferences.
No actual customer feedback to validate recommendations.
Cannot fully assess demographic fairness.
Sales improvement and ROI have not been measured.

## Conclusion
Successfully developed an eCommerce recommendation system using 5,500 products.
The Hybrid model achieved 98% category matching, outperforming TF-IDF and Popularity models.
The system recommends similar products based on descriptions, categories, and prices.

## Project Files
- Final PDF report - Business Deck
- Final PDF report - Technical Deck
- Python Jupyter Notebook
- Requirements file
