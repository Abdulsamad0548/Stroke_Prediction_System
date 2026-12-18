# 🧠 NeuroRisk Analytics: A Computational Stroke Prediction Architecture

## 📌 Project Overview

NeuroRisk Analytics is a machine learning-based stroke prediction system designed to analyse patient health and lifestyle information and estimate the possibility of stroke.

The system uses multiple machine learning algorithms to identify patterns in patient data and compare their prediction performance. It also explores explainable AI techniques to improve the transparency and interpretability of model predictions.

## 🎯 Objectives

- Develop a machine learning-based stroke prediction system.
- Analyse patient health and lifestyle attributes.
- Handle imbalanced datasets using SMOTE.
- Identify important features using feature selection techniques.
- Compare different machine learning algorithms.
- Improve model interpretability using Explainable AI.

## ⚙️ Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| ML Algorithms | Random Forest, SVM, KNN, XGBoost, CatBoost |
| Data Balancing | SMOTE |
| Feature Selection | Chi-Square, Mutual Information, ANOVA |
| Explainable AI | SHAP, LIME |
| Visualization | Matplotlib, Seaborn |
| GUI | Tkinter |

## 🧠 Machine Learning Algorithms

The project explores the following algorithms:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Support Vector Machine (SVM)
5. K-Nearest Neighbors (KNN)
6. XGBoost
7. CatBoost

Random Forest achieved the highest reported accuracy of approximately 95% in the project experiments.

## 🔍 Methodology

### 1. Data Collection
Patient health and lifestyle information is collected from a stroke prediction dataset.

### 2. Data Preprocessing
Missing values, categorical attributes and numerical features are processed.

### 3. Handling Class Imbalance
SMOTE is used to address the imbalance between stroke and non-stroke records. The original dataset had an approximate 19:1 class ratio.

### 4. Feature Selection
Chi-Square, Mutual Information and ANOVA techniques are explored to identify important features.

### 5. Model Training
Multiple machine learning algorithms are trained and compared.

### 6. Explainable AI
SHAP and LIME are explored to understand the contribution of different features to model predictions.

### 7. Performance Evaluation
Models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## 📊 Results

Random Forest achieved approximately 95% accuracy in the reported project experiments.

The models are compared using evaluation metrics to understand their classification performance.

*Note: Results depend on the dataset and evaluation procedure. Please refer to the research paper for detailed experimental results.*

## 📄 Research Publication

The project was presented through a co-authored research paper published in:

**International Journal of Versatile Research and Analysis (IJVRA)**

- Volume: 4
- Issue: 4
- Publication: April 2026
- ISSN: 2984-8903

## 🖥️ Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/Abdulsamad0548/Stroke_Prediction_System.git
```

### Step 2: Open the Project Folder

```bash
cd Stroke_Prediction_System
cd StrokePrediction/StrokePrediction
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
python Main.py
```

## 🚀 Future Enhancements

- Develop a web-based application.
- Improve prediction performance and validation.
- Integrate advanced explainable AI visualizations.
- Improve user interface and experience.
- Deploy the application for research demonstrations.

## 👨‍💻 Author

**Shaik Abdul Samad**

B.Tech – Computer Science and Engineering  
CMR Technical Campus, Hyderabad (2023–2027)

[GitHub Profile](https://github.com/Abdulsamad0548)

[Project Repository](https://github.com/Abdulsamad0548/Stroke_Prediction_System)

---

⭐ If you find this project interesting, consider giving it a star!
