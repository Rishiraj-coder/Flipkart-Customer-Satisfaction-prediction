#  Customer Support Analytics & CSAT Prediction

## 🚀 Project Overview

This project focuses on analyzing customer support data and building a Machine Learning model to predict **Customer Satisfaction (CSAT)** based on various operational factors such as response time, agent shift, and item price.

The goal is to derive actionable insights and improve customer experience using data-driven techniques.

---

## 🎯 Objectives

* Perform **data cleaning and preprocessing**
* Conduct **Exploratory Data Analysis (EDA)**
* Engineer meaningful features (e.g., response time)
* Handle **imbalanced data using SMOTE**
* Build and evaluate **classification models**
* Optimize model performance using **GridSearchCV**

---

## 📂 Dataset Features

* Order ID
* Customer City
* Channel Name
* Agent Shift
* Item Price
* Issue Reported Time
* Issue Responded Time
* CSAT Score

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas & NumPy
* Matplotlib & Seaborn
* Scikit-learn
* Imbalanced-learn (SMOTE)

---

## 🔧 Data Preprocessing

* Handled missing values using median and forward/backward fill
* Converted date columns to datetime format
* Created new feature: **Response Time (minutes)**
* Removed unnecessary columns
* Cleaned text data (removed punctuation, URLs, digits)

---

## 📊 Exploratory Data Analysis (EDA)

* Distribution of customer service channels
* Top cities with highest interactions
* Response time vs CSAT score
* Manager-wise CSAT performance
* Item price vs response time

---

## 🤖 Machine Learning Workflow

### 1. Feature Engineering

* Created **CSAT Score Categories**:

  * Very Poor
  * Poor
  * Average
  * Good
  * Excellent

---

### 2. Handling Imbalanced Data

* Applied **SMOTE (Synthetic Minority Oversampling Technique)**

---

### 3. Model Used

* Logistic Regression

---

### 4. Model Optimization

* Hyperparameter tuning using **GridSearchCV**
* Cross-validation using **K-Fold**

---

## 📈 Model Evaluation

* Accuracy Score
* Confusion Matrix
* Classification Report

---

## 🔥 Key Insights

* Faster response times lead to higher CSAT scores
* Certain agent shifts perform better than others
* High response delays negatively impact customer satisfaction
* Some cities generate more support load

---

## 📌 Results

* Achieved reliable classification performance using Logistic Regression
* Improved model stability using cross-validation
* Enhanced performance with SMOTE and feature scaling


## 👨‍💻 Author

**Rishi Raj**



Give it a ⭐ on GitHub!
