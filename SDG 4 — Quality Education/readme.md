# 🎓 Student Dropout Prediction

## 📌 About the Project

**Student Dropout Prediction** is a Machine Learning-based system designed to identify students who may be at risk of dropping out of school.

The project analyzes various **academic, attendance, financial, and accessibility-related factors** such as attendance percentage, marks, homework completion, distance to school, tuition fee status, transportation fee status, scholarship availability, and transportation availability.

The main objective is to provide an **early warning system** that can help schools, teachers, and parents identify students who may need additional support and take preventive actions to reduce dropout rates.

---

## 🎯 Objectives

* Predict whether a student is likely to drop out.
* Identify important factors associated with student dropout.
* Analyze academic and financial conditions affecting students.
* Compare multiple Machine Learning classification algorithms.
* Select the best-performing model based on accuracy.
* Enable early intervention for students at higher risk.
* Support better educational outcomes through data-driven insights.

---

## 🧠 Machine Learning Approach

The project uses a supervised **Machine Learning classification** approach.

The dataset contains student-related academic, financial, and accessibility features as input variables, while the **`dropout`** column is used as the target variable.

### Input Features

* Gender
* Age
* Attendance Percentage
* Marks
* Homework Completion Percentage
* Distance to School
* Tuition Fee Status
* Transportation Fee Status
* Scholarship Availability
* Transportation Availability

### Target

* **`dropout`** — Indicates whether the student is predicted/classified as a dropout or non-dropout.

---

## 📊 Dataset Information

The dataset contains student demographic, academic, financial, and transportation-related information used to predict student dropout.

### Dataset Features

| Feature                     | Description                                     |
| --------------------------- | ----------------------------------------------- |
| `gender`                    | Gender of the student                           |
| `age`                       | Age of the student                              |
| `attendance_pct`            | Student attendance percentage                   |
| `marks`                     | Academic marks/score                            |
| `homework_completion_pct`   | Percentage of completed homework                |
| `distance_to_school`        | Distance between student's home and school      |
| `Tution_fee_status`         | Tuition fee payment/status indicator            |
| `Transportation_fee_status` | Transportation fee status indicator             |
| `has_schlorship`            | Indicates whether the student has a scholarship |
| `has_transportation`        | Indicates whether transportation is available   |
| `dropout`                   | Target variable representing dropout status     |

### Data Preprocessing

The dataset was prepared before model training using appropriate preprocessing techniques, including:

* Data cleaning
* Handling categorical variables
* Feature encoding
* Feature preparation
* Train-test splitting
* Preparation of input and target variables

---

## 🛠️ Tech Stack & Tools

### Programming Language

* **Python**

### Libraries

* **Pandas** — Data manipulation and analysis
* **NumPy** — Numerical computations
* **Scikit-learn** — Machine Learning models and evaluation
* **Matplotlib** — Data visualization
* **Seaborn** — Exploratory Data Analysis and visualization
* **XGBoost** — Gradient boosting-based Machine Learning

### Machine Learning Algorithms

The following classification algorithms were evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Naive Bayes
4. Decision Tree
5. Support Vector Machine
6. Random Forest
7. Gradient Boosting
8. XGBoost

### Development Environment

* Jupyter Notebook / Google Colab
* Git & GitHub

---

## 🏗️ System Architecture

The overall workflow of the Student Dropout Prediction system is:

```text
                 ┌──────────────────────┐
                 │   Student Dataset    │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   Data Preprocessing │
                 │ Cleaning & Encoding  │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Feature Preparation  │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │    Train/Test Split  │
                 └──────────┬───────────┘
                            │
                            ▼
        ┌────────────────────────────────────────┐
        │       Classification Models            │
        │                                        │
        │ Logistic Regression │ KNN              │
        │ Naive Bayes         │ Decision Tree    │
        │ SVM / SVC           │ Random Forest    │
        │ Gradient Boosting   │ XGBoost          │
        └────────────────────┬───────────────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │  Model Evaluation   │
                  │      Accuracy       │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │    Best Model       │
                  │      XGBoost        │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │ Dropout Prediction  │
                  └─────────────────────┘
```

---

## 📈 Model Results

The classification models were evaluated using **Accuracy**.

| Model               |  Accuracy  |
| ------------------- | :--------: |
| Logistic Regression |   76.93%   |
| KNN                 |   79.32%   |
| Naive Bayes         |   79.55%   |
| Decision Tree       |   73.45%   |
| SVM / SVC           |   81.07%   |
| Random Forest       |   81.02%   |
| Gradient Boosting   |   81.68%   |
| **XGBoost**         | **81.77%** |

### 🏆 Best Classifier

**XGBoost** achieved the highest accuracy of **81.77%** among all the evaluated models.

Therefore, **XGBoost was selected as the best-performing classifier for the Student Dropout Prediction project**.

---

## 🌍 SDG Alignment

### SDG 4 — Quality Education

The Student Dropout Prediction project is directly aligned with:

> **United Nations Sustainable Development Goal 4 (SDG 4): Quality Education**

SDG 4 focuses on ensuring **inclusive and equitable quality education and promoting lifelong learning opportunities for all**.

Student dropout is an important barrier to achieving quality and inclusive education. This project addresses the problem by using Machine Learning to identify students who may be at risk of dropping out.

The system considers factors such as:

* Attendance
* Academic performance
* Homework completion
* Distance from school
* Tuition fee status
* Transportation fee status
* Scholarship availability
* Transportation availability

By identifying students at risk at an early stage, schools and other stakeholders can take preventive measures such as:

* Providing academic support
* Connecting students with scholarship opportunities
* Providing financial assistance
* Improving transportation support
* Communicating with parents/guardians
* Providing additional mentoring

Thus, the project uses **data-driven prediction and early intervention** to support students in continuing their education and contributes to the objective of **SDG 4 — Quality Education**.

---

## 🔮 Future Improvements

Future versions of the project can include:

* Real-time student risk prediction.
* Integration with school management systems.
* Parent/teacher notification system.
* Scholarship recommendation system.
* Personalized intervention strategies.
* Explainable AI to identify the major factors behind a student's risk.
* Web or mobile application for easier access.
* Larger and more diverse datasets for improved generalization.

---

## 📁 Project Structure

```text
SDG 4 — Quality Education/
│── student_dropout.csv
│── dropout_prediction.ipynb
├── README.md
├── requirements.txt
```

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/semicolonSimp/1m1b-project.git
cd Student-Dropout-Prediction
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the project

If the project contains an application:

If the project is implemented as a notebook, open:

```text
dropout_prediction.ipynb
```

using Jupyter Notebook or Google Colab.

---

## 📦 Requirements

The main dependencies used in the project are:

```text
numpy
pandas
scikit-learn
matplotlib
seaborn
xgboost
jupyter
ipykernel
```

---

## 👨‍💻 Project Information

**Project Name:** Student Dropout Prediction
**Domain:** Education + Machine Learning
**Type:** Supervised Machine Learning — Classification
**Best Model:** XGBoost
**Best Accuracy:** 81.77%
**SDG:** SDG 4 — Quality Education

---

## 🔗 Project Links

**GitHub Repository:** https://github.com/semicolonSimp/1m1b-project/tree/main/SDG%204%20%E2%80%94%20Quality%20Education

**Made by Roshan Jain**
B.Tech — Artificial Intelligence & Data Science
2nd Year Student

---

## 📜 Disclaimer

This project is developed for **educational and research purposes**. The predictions should be used as a decision-support mechanism and should not be treated as the sole basis for making decisions about a student's education.