# Financial Stress Prediction
### Data Science Academy (DSA) Project – Group 51

## 📌 Project Overview

This project focuses on predicting financial stress among mobile money customers using their historical transaction data.

The primary objective is to identify customers who are likely to experience liquidity stress within the next 30 days by analysing patterns in their previous six months of mobile money transactions.

Machine learning classification techniques are applied to identify transaction patterns and estimate the likelihood of potential financial difficulties.

## 🎯 Problem Statement

**Can mobile money transaction data be used to identify early indicators of financial hardship?**

This project aims to develop a predictive model that estimates the probability of a customer experiencing liquidity stress within the next 30 days.

## 📊 Dataset Description

The project uses separate training and testing datasets containing customer transaction-related features.

| Dataset | Records | Features |
|---|---:|---:|
| Training Set | 40,000 | 184 |
| Testing Set | 30,000 | 183 |

**Target Variable:** `liquidity_stress_next_30d`

The target variable indicates whether a customer is expected to experience liquidity stress within the next 30 days.

> **Note:** The datasets are not included in this repository.

## 🛠️ Tools and Technologies

The following tools and Python libraries were used:

- **Programming Language:** Python
- **Development Environment:** Google Colab
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Version Control:** Git and GitHub

## ⚙️ Project Methodology

The project followed a structured machine learning workflow:

1. Data Loading and Inspection
2. Exploratory Data Analysis (EDA)
3. Data Preprocessing and Cleaning
4. Numerical and Categorical Feature Handling
5. Training and Validation Data Splitting
6. Machine Learning Model Development
7. Model Evaluation and Performance Comparison
8. Best Model Selection
9. Final Model Training
10. Test Dataset Prediction

## 🤖 Machine Learning Models

Two classification algorithms were implemented and evaluated.

### 1. Logistic Regression
Implemented as the baseline classification model to establish an initial performance benchmark.

### 2. Random Forest Classifier
Implemented as an alternative classification algorithm to capture more complex relationships within the dataset and improve predictive performance.

## 📈 Model Evaluation

Model performance was assessed using the following evaluation metrics:

- **Log Loss:** Measures the accuracy and quality of predicted probabilities. Lower values indicate better performance.
- **ROC-AUC:** Measures the model's ability to distinguish between the two target classes. Higher values indicate better performance.

### Model Performance Comparison

| Model | Log Loss ↓ | ROC-AUC ↑ |
|---|---:|---:|
| Logistic Regression | 0.377668 | 0.750658 |
| Random Forest | **0.352054** | **0.791536** |

### Best Performing Model

The **Random Forest Classifier** achieved better validation performance across both evaluation metrics.

Consequently, it was selected as the final model for generating predictions on the test dataset.

## 🔮 Final Predictions

The selected Random Forest model was retrained using the complete training dataset and used to generate probability predictions for all 30,000 records in the test dataset.

Each prediction represents the estimated probability that a customer will experience liquidity stress within the next 30 days.

## 📁 Repository Structure

```text
DSA-Project-for-group-51/
│
├── Financial_stress_project.ipynb
├── README.md
└── .git/
```

## 🚀 How to Run the Project

Follow these steps to reproduce the project:

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory.

3. Open `Financial_stress_project.ipynb` using Google Colab or Jupyter Notebook.

4. Upload the required training and testing datasets.

5. Install any missing dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

6. Run the notebook cells sequentially.

## 📝 Conclusion

This project demonstrates the application of machine learning techniques to mobile money transaction data for predicting potential financial stress.

The validation results showed that the Random Forest Classifier outperformed Logistic Regression in both Log Loss and ROC-AUC, making it the preferred model for the final prediction task.

Beyond model development, the project provided practical experience in data exploration, preprocessing, feature handling, classification, model evaluation, and collaborative version control using Git and GitHub.

---

## 📌 Project Information

| Detail | Description |
|---|---|
| Project Title | Financial Stress Prediction |
| Programme | Data Science Academy
