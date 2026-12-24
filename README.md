# Diabetes Prediction Model

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Google Colab](https://img.shields.io/badge/Environment-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

An end-to-end machine learning project that predicts whether a patient has diabetes based on diagnostic medical measurements from the **Pima Indians Diabetes** dataset (`pima-data.xlsx`). Built as a structured, reproducible workflow covering data ingestion, exploratory data analysis (EDA), preprocessing, model training, and performance evaluation.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset Description](#dataset-description)
- [Workflow & Methodology](#workflow--methodology)
- [Key Results](#key-results)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

---

## Project Overview

Diabetes is a chronic metabolic condition where early screening significantly improves patient outcomes. This project applies supervised machine learning in Python to classify diagnostic records into diabetic (`True`) and non-diabetic (`False`) cases using patient health indicators such as glucose concentration, BMI, insulin levels, and age.

**Core Objectives:**
- Perform structured exploratory data analysis and inspect feature distributions and data types.
- Clean and preprocess clinical data for reliable model training.
- Build and evaluate a baseline classification pipeline and document the resulting test accuracy.

---

## Dataset Description

- **File:** `pima-data.xlsx`
- **Dimensions:** **768 rows × 11 columns**
- **Data Types:** 7 `int64`, 3 `float64`, 1 `bool`
- **Target Variable:** `diabetes` (`True` / `False`)

| Feature | Data Type | Description |
| :--- | :--- | :--- |
| `num_preg` | `int64` | Number of times pregnant |
| `glucose_conc` | `int64` | Plasma glucose concentration (2 hours in an oral glucose tolerance test) |
| `diastolic_bp` | `int64` | Diastolic blood pressure (mm Hg) |
| `thickness` | `int64` | Triceps skin fold thickness (mm) |
| `insulin` | `int64` | 2-Hour serum insulin (mu U/ml) |
| `bmi` | `float64` | Body mass index (weight in kg / height in m²) |
| `diab_pred` | `float64` | Diabetes pedigree function |
| `age` | `int64` | Age (years) |
| `diabetes_orig` | `int64` | Original numeric encoding of diabetes outcome (`1` = Diabetic, `0` = Non-diabetic) |
| `skin` | `float64` | Derived skin thickness feature |
| `diabetes` | `bool` | Target class label (`True` = Diabetic, `False` = Non-diabetic) |

---

## Workflow & Methodology

1. **Data Loading & Inspection**
   - Loaded `pima-data.xlsx` into a pandas DataFrame using `pd.read_excel()`.
   - Verified dataset shape (`768, 11`), column names, null counts, and data types via `df.info()`.
2. **Exploratory Data Analysis (EDA) & Preprocessing**
   - Inspected feature correlations, zero/missing clinical values (e.g., `glucose_conc`, `diastolic_bp`, `thickness`, `insulin`, `bmi`), and target class balance.
   - Separated features (`X`) and target (`y`) and prepared train/test splits.
3. **Model Training & Evaluation**
   - Trained a supervised classification model on the processed dataset.
   - Evaluated predictive performance on unseen test data.

---

## Key Results

| Metric | Value |
| :--- | :--- |
| **Dataset Size** | 768 samples, 11 columns |
| **Test Accuracy** | **75.32%** |

---

## Repository Structure

```text
Diabetes-Prediction-Model/
├── Diabetes_Model_new_final.ipynb   # Complete EDA, preprocessing, modeling & evaluation notebook
├── pima-data.xlsx                   # Pima Indians Diabetes dataset (768 rows × 11 columns)
└── README.md                        # Project documentation
Getting Started
Prerequisites
Python 3.8+

Libraries: pandas, numpy, matplotlib, openpyxl, scikit-learn

Option 1: Run in Google Colab (Recommended)
Download pima-data.xlsx from this repository.

Open Diabetes_Model_new_final.ipynb in Google Colab.

In the left sidebar, open the Files tab and upload pima-data.xlsx to session storage.

Select Runtime → Run all to reproduce all outputs.

Option 2: Run Locally
Bash
# Clone the repository
git clone [https://github.com/ChikotiRaja/Diabetes-Prediction-Model.git](https://github.com/ChikotiRaja/Diabetes-Prediction-Model.git)
cd Diabetes-Prediction-Model

# Install dependencies
pip install pandas numpy matplotlib openpyxl scikit-learn jupyter

# Launch Jupyter Notebook
jupyter notebook Diabetes_Model_new_final.ipynb
Future Enhancements
Model Comparison: Benchmark additional classifiers (Logistic Regression, Random Forest, XGBoost, SVM) using stratified k-fold cross-validation.

Imbalance & Metrics: Add Precision, Recall, F1-Score, Confusion Matrix, and ROC-AUC curves alongside accuracy—especially important in medical screening where false negatives carry high risk.

Hyperparameter Tuning: Optimize top-performing models with GridSearchCV / RandomizedSearchCV.

Deployment: Wrap the trained pipeline in a lightweight interactive web app (e.g., Streamlit or FastAPI).

Author
Chikoti Naga Raja

GitHub: @ChikotiRaja

Focus: Data Analytics & Machine Learning
