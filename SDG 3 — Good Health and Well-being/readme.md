# 🏥 NovaGen — Health Risk Prediction System

## 📌 About the Project

**NovaGen** is a Machine Learning-based **Health Risk Prediction System** designed to predict whether a person is at risk of a particular health condition based on various **health, lifestyle, medical, and demographic-related factors**.

The system analyzes features such as **BMI, blood pressure, cholesterol, glucose level, heart rate, sleep duration, exercise hours, water intake, stress level, smoking, alcohol consumption, diet, mental health, physical activity, medical history, allergies, and blood group**.

The main objective of NovaGen is to use machine learning for **early identification of health risks**, which can help in taking timely preventive measures and encourage healthier lifestyle choices.

> ⚠️ **Disclaimer:** NovaGen is an ML-based prediction project for educational and research purposes. It is not a replacement for professional medical diagnosis or medical advice.

---

## 🎯 Objectives

* Predict potential health risks using Machine Learning.
* Analyze the impact of lifestyle and health-related factors.
* Compare multiple classification algorithms.
* Select the best-performing model based on **Recall**.
* Support early identification of individuals who may require further attention.
* Demonstrate the application of Machine Learning in healthcare.

---

## 🧠 Machine Learning Approach

NovaGen follows a supervised **classification** approach.

The dataset contains multiple health and lifestyle features that are used as input variables, while the **Target** column is used as the prediction target.

### Input Features

The model uses the following features:

* BMI
* Blood Pressure
* Cholesterol
* Glucose Level
* Heart Rate
* Sleep Hours
* Exercise Hours
* Water Intake
* Stress Level
* Smoking
* Alcohol
* Diet
* Mental Health
* Physical Activity
* Medical History
* Allergies
* Diet Type — Vegan
* Diet Type — Vegetarian
* Blood Group — AB
* Blood Group — B
* Blood Group — O

### Target

* **Target** — Classification label representing the health-risk outcome.

---

## 📊 Dataset Information

The dataset contains health-related, lifestyle-related, and medical-history features used to train and evaluate the classification models.

### Dataset Features

| Feature                 | Description                      |
| ----------------------- | -------------------------------- |
| `BMI`                   | Body Mass Index                  |
| `Blood_Pressure`        | Blood pressure measurement       |
| `Cholesterol`           | Cholesterol level                |
| `Glucose_Level`         | Blood glucose level              |
| `Heart_Rate`            | Heart rate                       |
| `Sleep_Hours`           | Average sleep duration           |
| `Exercise_Hours`        | Exercise duration                |
| `Water_Intake`          | Daily water intake               |
| `Stress_Level`          | Stress level                     |
| `Smoking`               | Smoking status                   |
| `Alcohol`               | Alcohol consumption status       |
| `Diet`                  | Dietary information              |
| `MentalHealth`          | Mental-health-related indicator  |
| `PhysicalActivity`      | Physical activity information    |
| `MedicalHistory`        | Previous medical history         |
| `Allergies`             | Allergy-related information      |
| `Diet_Type__Vegan`      | Vegan diet indicator             |
| `Diet_Type__Vegetarian` | Vegetarian diet indicator        |
| `Blood_Group_AB`        | Blood group AB indicator         |
| `Blood_Group_B`         | Blood group B indicator          |
| `Blood_Group_O`         | Blood group O indicator          |
| `Target`                | Prediction/classification target |

### Data Preprocessing

The dataset was prepared before model training using appropriate preprocessing techniques such as:

* Data cleaning
* Handling categorical variables
* Feature encoding
* Feature preparation/scaling where required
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

### Machine Learning Algorithms

The following classification models were evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Random Forest
4. Gradient Boosting
5. Voting Classifier

### Development Environment

* Jupyter Notebook / Google Colab
* Git & GitHub

---

## 🏗️ System Architecture

The overall workflow of NovaGen can be represented as:

```text
                 ┌─────────────────────┐
                 │     Health Dataset  │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │   Data Preprocessing│
                 │  Cleaning & Encoding│
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Feature Preparation │
                 │   & Transformation  │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │  Train/Test Split   │
                 └──────────┬──────────┘
                            │
                            ▼
        ┌────────────────────────────────────────┐
        │          ML Classification Models      │
        │                                        │
        │ Logistic Regression │ KNN              │
        │ Random Forest       │ Gradient Boosting│
        │ Voting Classifier   │                  │
        └────────────────────┬───────────────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │ Model Evaluation    │
                  │ Recall / Accuracy   │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │   Best Model        │
                  │  Random Forest      │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │ Health Risk         │
                  │ Prediction          │
                  └─────────────────────┘
```

---

## 📈 Model Results

The different classification models were evaluated primarily using **Recall**.

| Model               |   Recall   |
| ------------------- | :--------: |
| Logistic Regression |  **82.8%** |
| KNN                 |  **88.3%** |
| Random Forest       |  **95.8%** |
| Gradient Boosting   |  **94.9%** |
| Voting Classifier   | **93.07%** |

### 🏆 Best Classifier

**Random Forest** achieved the highest Recall of **95.8%** among the evaluated models.

The reported accuracy of the Random Forest model is **93.7%**.

Therefore, **Random Forest was selected as the best classifier for NovaGen based on Recall**.

### Why Recall?

In a health-risk prediction system, Recall is an important metric because the objective is to identify as many potentially at-risk cases as possible.

A model with high Recall reduces the chances of **missing individuals who may actually belong to the positive/risk class**.

---

## 🌍 SDG Alignment

### SDG 3 — Good Health and Well-being

NovaGen is directly aligned with:

> **United Nations Sustainable Development Goal 3 (SDG 3): Good Health and Well-being**

SDG 3 focuses on ensuring healthy lives and promoting well-being for people of all ages.

NovaGen contributes to this goal by applying Machine Learning to health-related data for **early identification of potential health risks**.

The system analyzes factors such as:

* BMI
* Blood pressure
* Cholesterol
* Glucose level
* Heart rate
* Physical activity
* Exercise
* Sleep
* Stress
* Smoking and alcohol consumption
* Medical history
* Diet

By identifying potentially high-risk cases, NovaGen can support **early awareness and preventive action**. This demonstrates how data-driven technologies can contribute to better health awareness and well-being.

### SDG Connection

```text
                 SDG 3
        Good Health & Well-being
                   │
                   ▼
              ┌─────────┐
              │ NovaGen │
              └────┬────┘
                   │
       ┌───────────┼───────────┐
       ▼           ▼           ▼
   Risk         Health      Lifestyle
 Prediction     Analysis     Factors
       │           │           │
       └───────────┼───────────┘
                   ▼
          Early Health Awareness
                   │
                   ▼
          Preventive Action
```

---

## 🚀 Future Improvements

Future versions of NovaGen can include:

* Integration with real-time health monitoring devices.
* Deployment as a web or mobile application.
* Explainable AI to show why a prediction was made.
* Personalized health recommendations.
* Integration with electronic health records where appropriate.
* Continuous model improvement using larger and more diverse datasets.
* Probability-based risk scoring.
* Model monitoring and periodic retraining.

---

## 📁 Project Structure

```text
SDG 3 — Good Health and Well-being/
│── novagen_dataset.csv
│── novagen.ipynb
├── README.md
├── requirements.txt
```

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/semicolonSimp/1m1b-project.git
cd NovaGen
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the project

If the project contains a Python application:

```bash
python app.py
```

If the project is implemented as a notebook, open:

```text
NovaGen.ipynb
```

in Jupyter Notebook or Google Colab.

---

## 📦 Requirements

Example dependencies:

```text
pandas
numpy
scikit-learn
matplotlib
seaborn
```

---

## 👨‍💻 Project Information

**Project Name:** NovaGen
**Domain:** Healthcare + Machine Learning
**Type:** Supervised Machine Learning — Classification
**Best Model:** Random Forest
**Best Recall:** 95.8%
**Reported Accuracy:** 93.7%
**SDG:** SDG 3 — Good Health and Well-being

---

## 🔗 Project Links

**GitHub Repository:** https://github.com/semicolonSimp/1m1b-project/tree/main/SDG%203%20%E2%80%94%20Good%20Health%20and%20Well-being

**Made by Roshan Jain**
B.Tech — Artificial Intelligence & Data Science
2nd Year Student


---

## 📜 Disclaimer

NovaGen is developed for **educational and research purposes**. The predictions generated by the system should not be considered a medical diagnosis. Users should consult qualified healthcare professionals for medical advice, diagnosis, or treatment.
