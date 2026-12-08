# Machine Learning Case Study 5
## Fairness-Aware Machine Learning: Bias Detection, Mitigation & Explainability

### 📌 Project Overview

This project explores fairness and explainability in Machine Learning through a simulated job recruitment scenario.

The objective is to identify and reduce gender-based bias in hiring predictions while maintaining model performance and improving transparency in decision-making.

A synthetic dataset of **10,000 job applicants** is generated with features such as education, experience, skills, interview scores, employment gaps, referrals, and gender.

The project uses fairness-aware machine learning techniques to evaluate bias, mitigate discrimination, and explain model predictions.

### 🎯 Objectives

- Generate a synthetic dataset representing job applicants.
- Identify gender-based bias in hiring decisions.
- Build a baseline Logistic Regression model.
- Evaluate model performance using fairness metrics.
- Apply bias mitigation techniques.
- Compare fairness before and after mitigation.
- Interpret model predictions using SHAP.

### 🛠️ Technologies & Libraries

- **Python** – Programming language
- **NumPy** – Numerical computations
- **Pandas** – Data manipulation and analysis
- **Scikit-learn** – Model training and preprocessing
- **AI Fairness 360 (AIF360)** – Bias detection and mitigation
- **SHAP** – Model explainability

### 📂 Project Workflow

**1. Dataset Generation**

- Created a synthetic dataset containing 10,000 job applicants.
- Included features such as education, experience, skills, interview scores, employment gaps, referrals, and gender.
- Introduced intentional gender-based bias to simulate an unfair hiring environment.

**2. Data Preprocessing & Model Training**

- Selected relevant input features.
- Applied StandardScaler for feature scaling.
- Split the dataset into training and testing sets.
- Trained a Logistic Regression classification model.

**3. Bias Detection & Fairness Evaluation**

Evaluated the baseline model using the following fairness metrics:

- Demographic Parity Difference
- Disparate Impact
- Equalized Odds Difference
- Accuracy

**4. Bias Mitigation**

Implemented two fairness-aware techniques:

- **Reweighing:** Adjusts sample weights during model training to reduce bias in the training data.
- **Equalized Odds Post-processing:** Adjusts model predictions to improve fairness across protected groups.

**5. Model Explainability using SHAP**

- Used SHAP (SHapley Additive exPlanations) to understand model predictions.
- Identified the most influential features.
- Analyzed individual applicant decisions and their contributing factors.

### 📊 Key Concepts Covered

- Algorithmic Bias
- Fairness in Machine Learning
- Protected Attributes
- Logistic Regression
- Demographic Parity
- Disparate Impact
- Equalized Odds
- Bias Mitigation
- Model Explainability
- SHAP Values

### 📦 Installation

Install the required libraries using:

```bash
pip install numpy pandas scikit-learn aif360 shap
```

### ▶️ How to Run

1. Clone this repository:

```bash
git clone https://github.com/your-username/ML-Case-Study-5.git
```

2. Navigate to the project folder:

```bash
cd ML-Case-Study-5
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook Ahana_Case_Study_5.ipynb
```

4. Run all cells sequentially to execute the analysis.

### 📁 Repository Structure

```text
ML-Case-Study-5/
│
├── Ahana_Case_Study_5.ipynb
└── README.md
```

### 💡 Conclusion

This case study demonstrates how machine learning models can unintentionally reproduce societal biases and why fairness evaluation is important in automated decision-making systems.

By implementing Reweighing and Equalized Odds Post-processing, the project explores different approaches to reducing gender-based discrimination.

SHAP provides additional transparency by explaining the factors influencing model predictions.

**The project highlights the importance of building machine learning systems that are not only accurate but also fair, transparent, and accountable.**

---

**Author:** Ahana Singh  
**Project:** Machine Learning Case Study 5  
**Domain:** Artificial Intelligence & Machine Learning
