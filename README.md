# HR Employee Attrition Prediction

## 📌 Project Overview
This project analyzes the HR Dataset (v14) — containing 311 employee records from a fictitious company — to understand and predict employee attrition (termination) using machine learning.

## 📊 Dataset
- **Source:** HR Dataset v14 (Kaggle)
- **Records:** 311 employees
- **Features:** 36 columns including Salary, Department, Performance Score, Manager, Engagement Survey, Satisfaction, Absenteeism, and Termination Status

## 🎯 Objectives
- Perform Exploratory Data Analysis (EDA)
- Clean and preprocess HR data
- Build an Employee Attrition Prediction model
- Detect and eliminate data leakage
- Identify key factors influencing employee turnover 

## 🔧 Tools & Technologies
- Python (Google Colab)
- Pandas, NumPy
- Seaborn, Matplotlib
- Scikit-learn (Random Forest Classifier)

## 🔍 Steps Performed
1. **Data Loading & Exploration** — checked shape, data types, nulls, duplicates
2. **Exploratory Data Analysis (EDA)** — analyzed salary distribution by department and sex, termination trends by manager and department, correlation heatmap
3. **Data Preprocessing** — removed identifier and leakage-prone columns, one-hot encoded categorical features
4. **Model Building** — trained a Random Forest Classifier to predict attrition
5. **Data Leakage Detection & Fix** — initial model showed a misleading 98% accuracy due to a leaked feature (`EmpStatusID`); identified and removed it
6. **Model Evaluation** — retrained with `class_weight='balanced'` to handle class imbalance
7. **Feature Importance Analysis** — identified top factors driving attrition

## 📈 Results
- **Final Accuracy:** 73% (honest, leakage-free result)
- **Precision/Recall:** Balanced performance across both Active and Terminated classes
- **Top Predictive Features:**
  - Manager ID (management/leadership impact)
  - Salary
  - Absenteeism
  - Engagement Survey Score
  - Employee Satisfaction

## 💡 Key Insight
Initially, the model achieved 98% accuracy — but this was misleading due to data leakage from a column that directly encoded employment status. After identifying and removing this leakage, the model's honest accuracy came out to 73%, with much more meaningful and trustworthy feature importance results.

**Business takeaway:** HR teams should closely monitor manager assignments, salary equity, absenteeism, and engagement scores, as these show the strongest relationship with employee turnover.

## 📬 Contact
Feel free to connect with me on [LinkedIn](www.linkedin.com/in/sumedha-jawanjal) for feedback or collaboration!
