# Customer Churn Prediction Using Machine Learning

## Project Overview
This project applies machine learning techniques to predict customer churn using the IBM Telco Customer Churn dataset. The analysis focuses on identifying customer behaviors and service patterns associated with churn risk while demonstrating a full machine learning workflow including preprocessing, exploratory analysis, model training, and evaluation.

## Business Problem
Customer churn is a major challenge for subscription-based businesses because retaining existing customers is often more cost-effective than acquiring new ones. This project was designed to analyze factors influencing customer attrition and develop predictive models capable of identifying high-risk customers before churn occurs.

## Tools & Technologies
- Python
- Pandas & NumPy
- Scikit-learn
- Jupyter Notebook
- Matplotlib & Seaborn
- Machine Learning
- Exploratory Data Analysis (EDA)
- Classification Modeling

## Machine Learning Models
The following machine learning models were implemented and evaluated:
- Logistic Regression
- Random Forest Classifier
- Tuned Random Forest Model

## Key Areas of Analysis
- Customer churn behavior
- Feature engineering
- Data preprocessing and cleaning
- Model evaluation and comparison
- Confusion matrix analysis
- Feature importance analysis
- Business retention insights

## Key Insights
- Customers with shorter tenure were more likely to churn.
- Higher monthly charges correlated with increased churn risk.
- Long-term contracts significantly reduced customer churn.
- Feature importance analysis identified tenure, TotalCharges, and MonthlyCharges as major predictive variables.
- The tuned Random Forest model produced the strongest overall balance between predictive performance and business usefulness.

## Repository Structure
```text
images/       -> Model evaluation visuals and charts
notebooks/    -> Jupyter notebooks for analysis and modeling
report/       -> Project report and documentation
```

## Future Improvements
Potential future improvements include:
- Hyperparameter optimization
- Additional ensemble models
- SMOTE or advanced imbalance handling
- Deployment through a web dashboard
- Real-time churn prediction pipelines

## Model Performance & Visualizations

### Customer Churn Distribution
This visualization highlights the imbalance between customers who stayed and customers who churned. Understanding class distribution was important for evaluating model performance and improving churn recall.

![Customer Churn Distribution](images/customer_churn_distribution.png)

---

### Random Forest Confusion Matrix
The confusion matrix was used to evaluate prediction quality by comparing actual churn outcomes against model predictions. This helped identify false negatives and opportunities to improve recall performance.

![Confusion Matrix](images/confusion_matrix_random_forest.png)

---

### Model Performance Comparison
Multiple machine learning models were evaluated and compared using accuracy and churn recall metrics to determine which approach performed best for customer retention analysis.

![Model Comparisons](images/model_comparisons.png)

---

### Top Important Features
Feature importance analysis identified the variables with the strongest influence on customer churn predictions. Tenure, total charges, and monthly charges were among the most impactful features.

![Feature Importance](images/top_ten_important_features.png)

## Author
Cruz Lawrence-Mayes  
M.S. Data Analytics
