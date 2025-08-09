# 🎯 Employee Turnover Prediction

> A comprehensive machine learning project using Decision Trees and Random Forests to predict employee churn patterns and identify key factors influencing workforce retention.

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Latest-orange.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📋 Project Overview

This project leverages machine learning techniques to analyze employee data and predict turnover likelihood. By implementing both Decision Trees and Random Forest algorithms, we can identify patterns in employee behavior and understand the key factors that contribute to workforce attrition.

### 🎯 Objectives
- Predict employee churn with high accuracy
- Identify key factors influencing employee turnover
- Compare performance between Decision Trees and Random Forest models
- Provide actionable insights for HR decision-making

## 🚀 Project Workflow

### 1. 📚 Library Setup & Data Import
- Import essential modules from **NumPy**, **Matplotlib**, and **scikit-learn**
- Set up the development environment with required dependencies

### 2. 🔍 Exploratory Data Analysis (EDA)
- Load and examine the employee dataset using **pandas**
- Create comprehensive visualizations to understand feature distributions
- Analyze relationships between various features and employee turnover
- Generate insights through statistical summaries and graphical representations

### 3. 🔧 Feature Engineering
- Handle categorical variables: **Department** and **Salary**
- Apply dummy encoding to convert categorical features into numerical format
- Prepare data for machine learning algorithms

### 4. ⚖️ Class Balance Analysis
- Utilize **Yellowbrick's** Class Balance visualizer for imbalance detection
- Create frequency distributions to understand target class distribution
- Inform sampling strategy based on class balance findings

### 5. 📊 Data Splitting Strategy
- Implement **80/20 training/validation split**
- Apply **stratified sampling** to maintain class proportions
- Ensure representative samples for both training and testing

### 6. 🌳 Decision Tree Implementation
- Build interactive decision tree classifier using **scikit-learn**
- Implement dynamic UI controls with **ipywidgets interact function**
- Calculate and compare training vs. validation accuracies
- Visualize the complete decision tree structure
- Analyze model performance and potential overfitting

### 7. 🌲 Random Forest Enhancement  
- Develop Random Forest classifier to address decision tree variance issues
- Create interactive controls for hyperparameter tuning
- Compare ensemble performance against single decision tree
- Visualize individual trees within the forest
- Evaluate improvement in model stability and accuracy

### 8. 📈 Model Evaluation & Feature Analysis
- Extract and rank feature importance from both models
- Create comprehensive feature importance visualizations
- Generate detailed evaluation metrics (accuracy, precision, recall, F1-score)
- Compare model performances and identify optimal approach
- Provide business insights based on feature importance rankings

## 🛠️ Technologies Used

- **Python 3.7+**
- **scikit-learn** - Machine learning algorithms and utilities
- **pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib** - Data visualization
- **Yellowbrick** - Visual analysis toolkit
- **ipywidgets** - Interactive UI components

## 📊 Key Features

✅ **Interactive Model Training** - Real-time parameter adjustment and visualization  
✅ **Comprehensive EDA** - Detailed exploratory data analysis with visualizations  
✅ **Feature Engineering** - Proper handling of categorical variables  
✅ **Model Comparison** - Side-by-side comparison of algorithms  
✅ **Feature Importance Analysis** - Identification of key turnover predictors  
✅ **Class Balance Handling** - Strategic approach to imbalanced datasets  

## 🎯 Expected Outcomes

- **Predictive Model**: High-accuracy employee turnover prediction system
- **Business Insights**: Clear identification of factors driving employee churn
- **Actionable Recommendations**: Data-driven strategies for improving retention
- **Performance Benchmarks**: Comparative analysis of different ML approaches

## 📁 Project Structure

```
predict-employee-turnover/
│
├── data/                   # Employee dataset
├── notebooks/             # Jupyter notebooks with analysis
├── src/                   # Source code and utilities
├── visualizations/        # Generated plots and charts
├── models/               # Trained model files
└── README.md             # Project documentation
```

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/predict-employee-turnover.git
   cd predict-employee-turnover
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

4. **Run the analysis**
   - Open the main notebook
   - Execute cells sequentially
   - Interact with the UI controls for model tuning
