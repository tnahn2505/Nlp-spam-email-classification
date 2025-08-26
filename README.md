# 📧 Spam Email Classification using NLP and Machine Learning

## 📌 Overview
This project aims to build an automatic system to classify emails as spam or ham (non-spam) using natural language processing (NLP) techniques and machine learning models. The system is designed to enhance email security, reduce user disturbance, and increase filtering efficiency.

## 🧠 Objectives
- Preprocess and clean text-based email datasets
- Apply classical machine learning models including:
  - Naive Bayes (Multinomial)
  - Support Vector Machine (SVM)
  - Logistic Regression
- Evaluate and compare the performance of each model
- Visualize results with confusion matrices and classification reports

## 🗃 Dataset
- Source: Pre-labeled dataset of **5,728 English SMS messages**
- Labels:
  - `ham`: legitimate message
  - `spam`: unwanted or fraudulent message
- Data distribution:
  - 76.1% ham (4,360)
  - 23.9% spam (1,368)

## 🧹 Data Preprocessing
- Remove punctuation
- Convert text to lowercase
- Remove stopwords using NLTK
- Lemmatization to normalize words
- Train/Test Split: 75% training, 25% testing
- Feature extraction: TF-IDF Vectorizer

## 🧪 Models Implemented

### 🔹 Naive Bayes (Multinomial)
- Accuracy: 90%
- Strength: Fast and simple
- Weakness: Lower recall on spam class

### 🔹 Support Vector Machine (SVM)
- Accuracy: **99%**
- Strength: Best performance overall
- Handles nonlinear decision boundaries

### 🔹 Logistic Regression
- Accuracy: 98%
- Performs well, slightly below SVM

## 📊 Evaluation Summary

| Model               | Accuracy | Precision (Spam) | Recall (Spam) | F1-score (Spam) |
|--------------------|----------|------------------|---------------|-----------------|
| Naive Bayes        | 90%      | 1.00             | 0.57          | 0.73            |
| Logistic Regression| 98%      | 1.00             | 0.94          | 0.97            |
| Support Vector Machine | **99%** | 1.00          | 0.97          | **0.98**        |

➡️ **SVM is selected as the best-performing model.**

