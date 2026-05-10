# 🎓 Student Dropout Prediction using Machine Learning

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge"/>
</p>

> A machine learning project that predicts whether a higher-education student is likely to **drop out** or **graduate**, using demographic, academic, and socioeconomic features. Multiple classification algorithms are benchmarked and compared to identify the best-performing model.

---

## 📌 Table of Contents

- [Problem Statement](#-problem-statement)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Models Used](#-models-used)
- [Results](#-results)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Key Insights](#-key-insights)
- [Future Work](#-future-work)
- [Author](#-author)

---

## 🎯 Problem Statement

Student dropout is a critical challenge in higher education institutions, impacting both students' futures and institutional performance. Early identification of at-risk students enables timely interventions.

This project builds a **binary classification model** to predict whether a student will:
- ✅ **Graduate** — successfully complete their program
- ❌ **Drop Out** — leave before completing their degree

> *Note: Students currently "Enrolled" are excluded from the dataset to keep the prediction binary and actionable.*

---

## 📊 Dataset

- **Source:** [Higher Education Predictors of Student Retention](https://www.kaggle.com/datasets/thedevastator/higher-education-predictors-of-student-retention) — Kaggle
- **Features:** 34 input features covering:
  - 📋 **Demographics** — Age, gender, nationality, marital status
  - 📚 **Academic Background** — Previous qualifications, admission grades, curricular units
  - 💰 **Socioeconomic Factors** — Tuition fee status, scholarship holder, debtor status, parents' education & occupation
  - 📈 **Macroeconomic Indicators** — Unemployment rate, inflation rate, GDP
- **Target Classes:** `Graduate` / `Dropout`

---

## 🔄 Project Workflow

```
Data Loading (KaggleHub)
        ↓
Exploratory Data Analysis (EDA)
        ↓
Data Preprocessing
  ├── Remove 'Enrolled' class
  ├── Label Encoding (Target variable)
  └── Feature Scaling (StandardScaler)
        ↓
Feature Selection (Pearson Correlation Heatmap)
        ↓
Train / Test Split (80% / 20%)
        ↓
Model Training & Evaluation
  ├── Naive Bayes
  ├── Logistic Regression
  ├── Random Forest
  └── Support Vector Classifier (SVC)
        ↓
Performance Comparison (Accuracy, Precision, Recall, F1)
```

---

## 🤖 Models Used

| Model | Description |
|---|---|
| **Gaussian Naive Bayes** | Probabilistic classifier assuming feature independence |
| **Logistic Regression** | Linear model for binary classification |
| **Random Forest** | Ensemble of decision trees for robust predictions |
| **Support Vector Classifier (SVC)** | Linear kernel SVM for high-dimensional separation |

Each model is evaluated using:
- ✅ Accuracy
- ✅ Precision
- ✅ Recall
- ✅ F1 Score
- ✅ Confusion Matrix
- ✅ Full Classification Report

---

## 📈 Results

Model performance was compared side-by-side using a horizontal bar chart. The **Random Forest** and **Logistic Regression** classifiers were among the top performers, with the Support Vector Classifier (linear kernel, C=0.1) providing a strong regularized baseline.

> 📌 Detailed metrics (per-class precision, recall, F1) are available in the notebook output for each model.

---

## 🛠 Tech Stack

| Category | Tools |
|---|---|
| **Language** | Python 3.8+ |
| **Data Handling** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Machine Learning** | Scikit-learn |
| **Dataset Access** | KaggleHub |
| **Environment** | Jupyter Notebook |

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Dinesh69069/EDTECH-RETENTION_MODEL.git
cd EDTECH-RETENTION_MODEL
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kagglehub
```

### 3. Set Up Kaggle API (for dataset access)

Make sure you have your `kaggle.json` API token configured:

```bash
# Place kaggle.json in ~/.kaggle/
mkdir -p ~/.kaggle
cp kaggle.json ~/.kaggle/
chmod 600 ~/.kaggle/kaggle.json
```

### 4. Run the Notebook

```bash
jupyter notebook Student_Dropout_Prediction.ipynb
```

---

## 📁 Project Structure

```
student-dropout-prediction/
│
├── Student_Dropout_Prediction.ipynb   # Main notebook with full pipeline
├── README.md                          # Project documentation
└── requirements.txt                   # (Optional) dependency list
```

---

## 💡 Key Insights

- **Class Imbalance Check:** The dataset was explored for distribution balance between Graduate and Dropout classes before modeling.
- **Pearson Correlation:** A full correlation heatmap was used to understand feature relationships and their correlation with the target variable.
- **Feature Scaling:** All 34 features were standardized using `StandardScaler` before model training to ensure fair comparison across models.
- **Filtering Strategy:** The "Enrolled" class was deliberately excluded to create a clean binary prediction task — making the model practically deployable for at-risk student identification.

---

## 🔭 Future Work

- [ ] Hyperparameter tuning using `GridSearchCV` or `RandomizedSearchCV`
- [ ] Address class imbalance using SMOTE or class weights
- [ ] Add XGBoost / Gradient Boosting models for comparison
- [ ] Build an interactive web dashboard using Streamlit or Flask
- [ ] Deploy model as a REST API for institutional use

---

## 👤 Author

**Dinesh Kumar**
- 💼 [LinkedIn](https://www.linkedin.com/in/dineshkumarcs0014/)
- 🐙 [GitHub](https://github.com/Dinesh69069)
- 📧 dineshkumarcs0014@gmail.com

---

<p align="center">
  If you found this project useful, please consider giving it a ⭐ on GitHub!
</p>
