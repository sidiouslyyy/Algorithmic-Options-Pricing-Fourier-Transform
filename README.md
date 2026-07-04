# Credit Card Fraud Detection using Machine Learning

## Overview

This project focuses on developing a **Machine Learning-based Credit Card Fraud Detection System** capable of identifying fraudulent transactions from highly imbalanced financial datasets. The project investigates multiple supervised learning algorithms and evaluates their effectiveness in detecting fraudulent activities while minimizing false positives.

Developed as part of a **Summer Project** under **Scimathsoc, IIT Kanpur**, the project applies data-centric machine learning techniques, extensive preprocessing, and performance evaluation to build a robust fraud detection pipeline.

---

## Motivation

Credit card fraud causes billions of dollars in financial losses every year. Since fraudulent transactions account for only a tiny fraction of total transactions, traditional classification models often struggle to detect them accurately.

This project aims to develop a reliable fraud detection model that effectively identifies fraudulent transactions while maintaining high precision and recall on an extremely imbalanced dataset.

---

## Features

- End-to-end fraud detection pipeline
- Data preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Handling highly imbalanced datasets
- Feature engineering and selection
- Multiple supervised machine learning models
- Comprehensive model evaluation
- Performance comparison across classifiers

---

## Project Pipeline

```
Financial Transaction Dataset
              │
              ▼
      Data Preprocessing
              │
              ▼
 Exploratory Data Analysis
              │
              ▼
 Feature Engineering
              │
              ▼
 Train-Test Split
              │
              ▼
 Machine Learning Models
              │
              ▼
 Model Evaluation
              │
              ▼
 Fraud Prediction
```

---

## Methodology

### 1. Data Collection

- Load real-world credit card transaction dataset.
- Analyze class distribution.
- Identify missing values and inconsistencies.

---

### 2. Data Preprocessing

- Remove duplicates
- Handle missing values
- Normalize numerical features
- Encode categorical variables (if applicable)
- Scale transaction features

---

### 3. Exploratory Data Analysis (EDA)

Performed detailed analysis to understand:

- Fraud vs. genuine transaction distribution
- Transaction amount distribution
- Feature correlations
- Outlier detection
- Class imbalance

---

### 4. Machine Learning Models

Implemented and compared several supervised learning algorithms:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Random Forest Classifier

Each model was trained and evaluated using identical datasets for fair comparison.

---

### 5. Model Evaluation

Performance was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report

Special emphasis was placed on **Precision**, **Recall**, and **F1-score**, as accuracy alone is not sufficient for highly imbalanced fraud detection problems.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Repository Structure

```
Credit-Card-Fraud-Detection/
│
├── fraud_detection.ipynb
├── dataset/
├── images/
├── Project_Report.pdf
├── requirements.txt
└── README.md
```

---

## Performance Metrics

| Metric | Score |
|----------|--------|
| Precision | **0.87** |
| Recall | **0.84** |
| F1-score | **0.86** |
| Minority Class | **0.2% of dataset** |

---

## Results

- Successfully trained models on an extremely imbalanced dataset.
- Achieved **0.87 Precision**, reducing false fraud alerts.
- Achieved **0.84 Recall**, identifying the majority of fraudulent transactions.
- Obtained an overall **F1-score of 0.86**, demonstrating a strong balance between precision and recall.
- Developed a scalable fraud detection pipeline suitable for financial applications.

---

## Applications

- Credit Card Fraud Detection
- Banking Transaction Monitoring
- Financial Risk Assessment
- Digital Payment Security
- Online Transaction Monitoring
- FinTech Security Systems

---

## Future Enhancements

- Deep Learning-based fraud detection
- XGBoost and LightGBM implementation
- Real-time fraud detection pipeline
- Autoencoder-based anomaly detection
- Explainable AI (SHAP/LIME)
- Streaming transaction analysis

---

## How to Run

Clone the repository:

```bash
git clone https://github.com/your-username/Credit-Card-Fraud-Detection.git
```

Navigate to the project folder:

```bash
cd Credit-Card-Fraud-Detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook fraud_detection.ipynb
```

Run all notebook cells to preprocess the dataset, train the models, and evaluate their performance.

---

## Project Status

**🚧 Ongoing**

Current Progress:
- ✅ Data preprocessing
- ✅ Exploratory Data Analysis
- ✅ Machine Learning model implementation
- ✅ Model evaluation
- 🔄 Hyperparameter tuning
- 🔄 Model optimization

---

## Author

**Siddharth Kumar**  
B.Tech, Materials Science and Engineering  
Indian Institute of Technology Kanpur

---

## Acknowledgements

This project is being carried out as a **Summer Project** under **Scimathsoc, IIT Kanpur**.

---

## License

This project is intended for educational and research purposes only.
