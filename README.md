# 🩺 Breast Cancer Detection using Machine Learning

## 📌 Overview

Breast cancer is one of the most common cancers worldwide, making early and accurate diagnosis critical for improving patient outcomes. This project leverages Machine Learning techniques to classify breast tumors as **Benign (B)** or **Malignant (M)** using diagnostic measurements extracted from digitized images of fine needle aspirate (FNA) samples.

The project implements a complete machine learning pipeline, including data preprocessing, feature scaling, model comparison, cross-validation, model selection, and performance evaluation.

---

## 🎯 Objectives

* Build an end-to-end machine learning classification pipeline.
* Compare multiple supervised learning algorithms.
* Evaluate model performance using cross-validation.
* Identify the best-performing classifier for breast cancer diagnosis.
* Demonstrate practical application of AI in healthcare analytics.

---

## 📊 Dataset Information

**Dataset:** Wisconsin Diagnostic Breast Cancer (WDBC)

| Property        | Value                 |
| --------------- | --------------------- |
| Total Samples   | 569                   |
| Features        | 30 Numerical Features |
| Target Variable | Diagnosis             |
| Benign Cases    | 357                   |
| Malignant Cases | 212                   |
| Missing Values  | None                  |

### Target Encoding

| Diagnosis     | Encoded Value |
| ------------- | ------------- |
| Benign (B)    | 0             |
| Malignant (M) | 1             |

### Feature Categories

The dataset contains measurements of cell nuclei characteristics:

* Radius
* Texture
* Perimeter
* Area
* Smoothness
* Compactness
* Concavity
* Concave Points
* Symmetry
* Fractal Dimension

Each characteristic is represented by:

* Mean
* Standard Error (SE)
* Worst Value

Total Features: **30**

---

## 🏗️ Machine Learning Pipeline

```text
Dataset Loading
        ↓
Data Exploration
        ↓
Label Encoding
        ↓
Train-Test Split (75:25)
        ↓
Feature Scaling
        ↓
Model Training
        ↓
10-Fold Cross Validation
        ↓
Model Comparison
        ↓
Best Model Selection
        ↓
Prediction & Evaluation
```

---

## 🤖 Machine Learning Models Compared

| Model | Algorithm                    |
| ----- | ---------------------------- |
| LR    | Logistic Regression          |
| LDA   | Linear Discriminant Analysis |
| KNN   | K-Nearest Neighbors          |
| CART  | Decision Tree Classifier     |
| NB    | Gaussian Naive Bayes         |
| SVM   | Support Vector Machine       |

---

## 📈 Cross-Validation Results

Performance was evaluated using **10-Fold Stratified Cross Validation** on the training dataset.

| Model                        | Mean Accuracy |
| ---------------------------- | ------------- |
| Logistic Regression          | 98.13%        |
| Support Vector Machine       | 97.90%        |
| K-Nearest Neighbors          | 96.48%        |
| Linear Discriminant Analysis | 95.79%        |
| Naive Bayes                  | 94.14%        |
| Decision Tree                | 92.02%        |

![Algorithm Comparison](image/Algorithm_comparison.png)

---

## 🏆 Best Performing Model

### Support Vector Machine (SVM)

The Support Vector Machine classifier achieved the strongest overall performance and was selected as the final prediction model.

### Test Set Performance

| Metric              | Value     |
| ------------------- | --------- |
| Test Accuracy       | 96.50%    |
| Correct Predictions | 138 / 143 |

### Confusion Matrix

| Actual / Predicted | Benign | Malignant |
| ------------------ | ------ | --------- |
| Benign             | 88     | 2         |
| Malignant          | 3      | 50        |

---

## 🛠️ Technology Stack

| Category                | Tools & Libraries |
| ----------------------- | ----------------- |
| Language                | Python 3          |
| Data Processing         | Pandas, NumPy     |
| Visualization           | Matplotlib        |
| Machine Learning        | Scikit-Learn      |
| Development Environment | Google Colab      |
| Dataset Storage         | CSV               |

---

## 📂 Project Structure

```text
Breast-Cancer-Detection---ML/
│
├── breast_cancer_detection.py
├── data.csv
├── image/
│   └── Algorithm_comparison.png
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/Litheswar/Breast-Cancer-Detection---ML.git
cd Breast-Cancer-Detection---ML
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib scikit-learn
```

### Run Project

```bash
python breast_cancer_detection.py
```

---

## 📋 Project Workflow

1. Load the Breast Cancer dataset.
2. Explore and inspect data.
3. Encode diagnosis labels.
4. Select relevant features.
5. Split data into training and testing sets.
6. Standardize feature values.
7. Train six classification algorithms.
8. Perform 10-fold cross-validation.
9. Compare model performance.
10. Select the best-performing model.
11. Generate predictions on unseen test data.
12. Evaluate final accuracy.

---

## 🔍 Key Learnings

* Supervised Binary Classification
* Feature Scaling using StandardScaler
* Cross-Validation Techniques
* Model Selection Strategies
* Healthcare AI Applications
* Performance Evaluation of ML Models

---

## 🚀 Future Enhancements

* Hyperparameter Optimization using GridSearchCV
* ROC-AUC Curve Analysis
* Precision, Recall, and F1-Score Evaluation
* Ensemble Learning Methods
* Feature Importance Analysis
* Deployment using Flask or Streamlit
* Deep Learning-based Classification

---

## ⚠️ Disclaimer

This project is developed for educational and research purposes only.

The predictions generated by this model should **not** be used for real-world medical diagnosis, treatment decisions, or clinical applications without professional medical validation and regulatory approval.

---

## 👨‍💻 Author

**Lithesh**

Machine Learning Enthusiast | AI Developer | Data Science Learner

If you found this project useful, consider giving it a ⭐ on GitHub.
