# 🩺 PRCP-1027 — Skin Disorder Classification
**Multi-class prediction of erythemato-squamous skin diseases using clinical & histopathological features**

## 📘 Overview
This project focuses on building a **machine learning–based diagnostic support system** for classifying **six erythemato-squamous skin diseases** using 34 patient attributes (clinical features, histopathology observations, and age).

Accurate early identification of these diseases is clinically challenging because many share overlapping symptoms like **erythema** and **scaling**. This model aims to support dermatologists by providing **data-driven predictions** and highlighting **important diagnostic features**.

## 🎯 Project Goals

### **Task 1 — Data Analysis (EDA)**
- Explore distributions, correlations, and feature patterns  
- Detect dominant clinical & histopathological indicators  
- Understand class balance and disease overlaps  

### **Task 2 — Predictive Modeling**
- Build ML models to classify patients into 6 disease types  
- Models tested: Logistic Regression, Random Forest, XGBoost, SVM, KNN  
- Evaluate using accuracy, precision, recall, F1-score, & confusion matrix  

### **Task 3 — Recommendations for Doctors**
- Provide feature-based insights for early diagnosis  
- Highlight red-flag symptom combinations  
- Offer interpretable results to support clinical decision-making  

## 🧬 Dataset Summary

The dataset contains **34 attributes**:

### **Clinical Features (12 variables, 0–3 values)**
- erythema  
- scaling  
- definite borders  
- itching  
- koebner phenomenon  
- polygonal papules  
- follicular papules  
- oral mucosal involvement  
- knee & elbow involvement  
- scalp involvement  
- family history (0/1)  
- age (numeric)

### **Histopathological Features (22 variables, 0–3 values)**  
Examples include:  
- melanin incontinence  
- acanthosis  
- hyperkeratosis  
- parakeratosis  
- clubbing of rete ridges  
- munro microabscess  
- band-like infiltrate  
- vacuolisation  
…and more.

### **Target Classes (6 skin diseases)**
1. Psoriasis  
2. Seborrheic Dermatitis  
3. Lichen Planus  
4. Pityriasis Rosea  
5. Chronic Dermatitis  
6. Pityriasis Rubra Pilaris  

## 🛠️ Tech Stack

| Category | Tools |
|---------|-------|
| **Language** | Python |
| **Data Analysis** | Pandas, NumPy, Seaborn, Matplotlib |
| **Models** | Scikit-Learn, XGBoost, Random Forest, SVM |
| **Imbalance Handling** | imbalanced-learn (SMOTE) |
| **Evaluation** | Classification report, Confusion Matrix, ROC |

## 📊 Workflow / Pipeline

1. **Data Loading & Cleaning**  
2. **Exploratory Data Analysis (EDA)**  
3. **Preprocessing & Scaling**  
4. **Model Training**  
5. **Hyperparameter Tuning**  
6. **Evaluation & Interpretation**  
7. **Clinical Insights & Recommendations**  

## 🚀 How to Run This Project

### 1️⃣ Install packages
```bash
pip install -r requirements.txt
```

### 2️⃣ Launch notebook
```bash
jupyter notebook Skin_disorder.ipynb
```

### 3️⃣ Run cells sequentially

## 📁 Project Structure
```
PRCP-1027-Skin-Disorder/
│
├── Skin_disorder.ipynb
├── README.md
├── requirements.txt
│
├── data/
├── models/
├── reports/
```

## 👨‍⚕️ Clinical Recommendations
- Symptom combinations like **erythema + scaling + definite borders** are strong indicators.  
- Histopathology provides major support when symptoms overlap early.  
- Model outputs can **assist**, not replace, dermatologist judgment.  

## ⚠️ Ethical Note
This ML system is strictly a **decision-support prototype**.  
Clinical deployment requires dermatology expert validation and regulatory approval.

