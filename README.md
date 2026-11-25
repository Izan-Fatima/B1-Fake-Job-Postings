# B1 – Detecting Fraudulent Job Postings

## Overview
This project focuses on detecting fraudulent job postings using machine learning techniques. It uses text-based and structured features to classify job advertisements as genuine or fraudulent.

## Dataset
- **Dataset:** Real or Fake Job Posting Prediction (EMSCAD)
- **Total Records:** 17,880
- **Input Features:** 17
- **Target Variable:** `fraudulent`
- **Class Distribution:** 17,014 genuine postings and 866 fraudulent postings.
- - **Dataset Link:** [Download from Kaggle](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction)

## Methodology
- Exploratory Data Analysis (EDA)
- Handling missing values
- Stratified 70/15/15 train-validation-test split
- TF-IDF text feature extraction using unigrams and bigrams
- Structured feature preprocessing using imputation, scaling, and one-hot encoding
- Logistic Regression, Linear SVM, and Random Forest models
- Validation-based decision threshold selection
- Feature importance and classification error analysis

## Results
The Linear SVM model using combined text and structured features achieved the following test results:

| Metric | Score |
|---|---:|
| Precision (Fraud) | 0.9180 |
| Recall (Fraud) | 0.8615 |
| F1-score (Fraud) | 0.8889 |
| ROC-AUC | 0.9882 |
| PR-AUC | 0.9452 |

## Repository Contents
- `B1_Fake_Job_Postings.ipynb` – Complete notebook containing the implementation, analysis, and results.
- `fake_job_postings.csv` – Dataset used for the experiment.
- `.gitignore` – Files and folders excluded from version control.

## Tools and Libraries
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, SciPy, and Jupyter Notebook.

## Author
University of Lahore – BS Embedded Systems
