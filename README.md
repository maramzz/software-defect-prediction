# 🔍 Software Defect Prediction

<p align="center">
  <strong>Machine Learning · Software Quality Assurance · Predictive Analytics</strong>
</p>

<p align="center">
  A machine learning application that predicts whether a software module is likely to contain defects based on its static code metrics.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-Application-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge" />
</p>

---

## Overview

Software defects can increase maintenance costs, compromise reliability, and make software systems difficult to maintain.

**Software Defect Prediction** explores how Machine Learning can help identify potentially defective software modules before they become problematic.

The project uses software complexity and code metrics to train and evaluate classification models. The resulting model is integrated into an interactive Streamlit application where users can enter module characteristics and obtain predictions.

The project covers the complete Machine Learning workflow, from data exploration and preprocessing to model comparison, evaluation, and deployment.

## Objectives

- Explore and understand a real-world software defect dataset.
- Investigate the relationship between software metrics and defect occurrence.
- Prepare data for Machine Learning.
- Address class imbalance and evaluate its impact on model performance.
- Train and compare multiple classification algorithms.
- Evaluate models using appropriate classification metrics.
- Deploy a trained model through an interactive web application.

## Dataset

**NASA JM1 – Software Defect Prediction**

- **Source:** [OpenML – Dataset 1053](https://www.openml.org/search?type=data&id=1053)
- **Original observations:** 10,885 software modules
- **Original features:** 21 predictive attributes
- **Target variable:** `defects`

The dataset contains static software metrics describing characteristics such as:

| Feature | Description |
|---|---|
| `loc` | Lines of code |
| `v(g)` | Cyclomatic complexity |
| `ev(g)` | Essential complexity |
| `iv(g)` | Design complexity |
| `n` | Total number of operators and operands |
| `v` | Volume |
| `d` | Difficulty |
| `e` | Effort |
| `t` | Programming time |
| `branchCount` | Number of branches |
| `defects` | Whether the module contains defects |

The target variable is binary:

- `true`: Defective module.
- `false`: Non-defective module.

## Methodology

The project follows a structured Machine Learning pipeline.

### 1. Data Exploration

- Inspected dataset dimensions and feature types.
- Analyzed missing values and duplicate observations.
- Examined the distribution of the target variable.
- Investigated contradictory duplicate records.
- Explored feature distributions and relationships.

### 2. Data Preprocessing

- Handled missing values.
- Investigated duplicate observations, including conflicting labels.
- Removed duplicate records.
- Separated predictive features from the target variable.
- Split the dataset into training and testing sets.
- Applied feature standardization where required.

**Final dataset after preprocessing:**
- 8,912 observations.
- 21 predictive features.
- 7,129 training observations.
- 1,783 testing observations.

### 3. Model Development

Three classification approaches were evaluated:

| Model | Purpose |
|---|---|
| Majority Class Classifier | Establish a naive baseline |
| Logistic Regression | Linear classification approach |
| Random Forest | Ensemble learning approach |

The models were evaluated using the same test set to ensure a consistent comparison.

### 4. Model Evaluation

Because software defect datasets can exhibit class imbalance, accuracy alone is insufficient to assess model quality.

The evaluation considers:

- **Accuracy:** Overall proportion of correct predictions.
- **Precision:** Proportion of predicted defective modules that are actually defective.
- **Recall:** Proportion of actual defective modules correctly identified.
- **F1-score:** Harmonic mean of precision and recall.
- **Confusion Matrix:** Distribution of true positives, true negatives, false positives, and false negatives.

## Results

The following results were obtained on the test set:

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Majority Class Baseline | 0.775 | 0.000 | 0.000 | 0.000 |
| Logistic Regression | 0.714 | 0.392 | 0.485 | 0.433 |
| Random Forest | 0.776 | 0.507 | 0.174 | 0.259 |

### Key Findings

**Logistic Regression**
- Achieved the highest F1-score (0.433).
- Identified a larger proportion of defective modules.
- Produced more false positives than Random Forest.

**Random Forest**
- Achieved an accuracy of 0.776.
- Obtained higher precision than Logistic Regression.
- Had a considerably lower recall, missing more defective modules.

**Majority Class Baseline**
- Achieved 0.775 accuracy by predicting the majority class.
- Failed to identify defective modules.
- Demonstrated why accuracy alone can be misleading for imbalanced classification problems.

### Interpretation

Although Random Forest achieved slightly higher accuracy, Logistic Regression provided a better balance between precision and recall.

This illustrates an important consideration in software defect prediction: the best model cannot be selected based on accuracy alone. The choice depends on the operational cost of false positives and false negatives.

## Interactive Application

The trained model is integrated into a Streamlit application.

**Main features:**

- Manual input of software metrics.
- Loading predefined examples from the JM1 dataset.
- Prediction of defective or non-defective modules.
- Estimated defect probability when supported by the model.
- Clear presentation of prediction results.

The application allows users to experiment with different software metric values without interacting directly with the training notebook.

## Technology Stack

| Technology | Usage |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Preprocessing, model training and evaluation |
| Joblib | Model serialization |
| Streamlit | Interactive web application |
| Matplotlib / Seaborn | Data visualization |
| Jupyter Notebook / Google Colab | Experimentation and development |

## Project Structure

```text
software-defect-prediction/
│
├── app.py
│   └── Streamlit application
│
├── model.joblib
│   └── Serialized trained model
│
├── requirements.txt
│   └── Project dependencies
│
├── .gitignore
│
└── README.md
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/maramzz/software-defect-prediction.git

cd software-defect-prediction
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch the application

```bash
streamlit run app.py
```

The application will be available locally at:

```text
http://localhost:8501
```

## Limitations and Future Improvements

The project provides an experimental approach to software defect prediction, but several limitations remain:

- Class imbalance affects the detection of defective modules.
- False negatives remain an important concern.
- Predictions depend on the quality and representativeness of the training dataset.
- Historical software metrics may not generalize perfectly to other projects or development environments.
- A predicted probability should not be interpreted as a guarantee that a module contains defects.

Potential improvements include:

- Experimenting with class imbalance handling techniques.
- Hyperparameter optimization.
- Exploring additional ensemble classification algorithms.
- Feature selection and feature importance analysis.
- Evaluating generalization on additional software defect datasets.
- Improving model interpretability.

## Learning Outcomes

Through this project, the following concepts and practical skills were explored:

- End-to-end Machine Learning workflow.
- Exploratory Data Analysis (EDA).
- Data cleaning and preprocessing.
- Binary classification.
- Class imbalance analysis.
- Logistic Regression and Random Forest.
- Model evaluation and comparison.
- Interpretation of classification metrics.
- Model serialization and integration.
- Deployment of Machine Learning applications using Streamlit.

## Project Context

Developed as part of the **Machine Learning course – L3 GLSI, IIT Sfax (2026–2027)**.

The project demonstrates the application of supervised Machine Learning techniques to a real-world software engineering problem.

---

<p align="center">
  <strong>Built with Python and Machine Learning.</strong>
  <br/>
  <sub>Exploring data-driven approaches to software quality assurance.</sub>
</p>
