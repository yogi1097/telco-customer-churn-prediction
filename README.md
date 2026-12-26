# Telco Customer Churn Prediction

Predicting customer churn using machine learning, identifying
factors associated with customer attrition, and evaluating
opportunities for targeted retention strategies.

**Author:** Yogesh Kumar

**Technologies:** Python | Pandas | NumPy | Scikit-learn | Matplotlib | Seaborn

---

## Project Overview

Customer churn presents a significant challenge for subscription-based
businesses. Identifying customers at risk of leaving can help organizations
prioritize retention efforts and improve customer engagement.

This project analyzes telecommunications customer data and compares
five machine learning algorithms to predict customer churn.

The analysis covers data preprocessing, exploratory data analysis,
feature engineering, model evaluation, feature importance and
classification threshold analysis.

---

## Key Results

| Metric | Result |
|---|---:|
| Machine Learning Models Evaluated | 5 |
| Highest Accuracy | 80.55% |
| Highest ROC-AUC | 0.8420 |
| Highest F1 Score | 0.6040 |
| Month-to-Month Churn Rate | 42.71% |
| One-Year Contract Churn Rate | 11.27% |
| Two-Year Contract Churn Rate | 2.83% |

---

## Business Questions

- Which customer characteristics are associated with churn?
- How does contract duration relate to customer retention?
- Which classification model provides the strongest predictive performance?
- How should classification thresholds be selected when prediction errors have different costs?
- How can predictive analytics support customer retention decisions?

---

## Dataset

The project uses the Telco Customer Churn dataset available on Kaggle.

[Download Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

The dataset contains information about:

- Customer demographics
- Contract types
- Customer tenure
- Internet and telephone services
- Monthly and total charges
- Payment methods
- Customer churn status

The target variable is `Churn`, which indicates whether a customer
left the service.

---

## Project Architecture

```mermaid
flowchart TD
    A[Raw Customer Data] --> B[Data Cleaning]
    B --> C[Exploratory Data Analysis]
    C --> D[Train-Test Split]
    D --> E[Feature Preprocessing]
    E --> F[Model Training]
    F --> G[Model Evaluation]
    G --> H[Feature Importance]
    G --> I[Threshold Analysis]
    H --> J[Business Recommendations]
    I --> J
```

---

## Exploratory Data Analysis

### Customer Churn by Contract Type

| Contract Type | Retention Rate | Churn Rate |
|---|---:|---:|
| Month-to-month | 57.29% | 42.71% |
| One year | 88.73% | 11.27% |
| Two year | 97.17% | 2.83% |

Month-to-month customers exhibited substantially higher churn rates
than customers with longer-term contracts.

This finding suggests that contract type may be useful when
segmenting customers for retention campaigns. Further experimentation
would be necessary to establish whether changing contract terms
directly reduces churn.

---

## Machine Learning Models

Five supervised classification algorithms were evaluated.

| Algorithm | Purpose |
|---|---|
| Logistic Regression | Interpretable classification baseline |
| K-Nearest Neighbors | Similarity-based classification |
| Decision Tree | Rule-based prediction |
| Random Forest | Ensemble learning |
| Neural Network | Nonlinear pattern recognition |

---

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | **80.55%** | 0.6572 | 0.5588 | **0.6040** | 0.8419 |
| K-Nearest Neighbors | 78.14% | 0.5948 | 0.5535 | 0.5734 | 0.8223 |
| Decision Tree | 79.84% | 0.6347 | **0.5668** | 0.5989 | 0.8282 |
| Random Forest | 79.99% | **0.6586** | 0.5107 | 0.5753 | **0.8420** |
| Neural Network | 79.49% | 0.6412 | 0.5160 | 0.5719 | 0.8412 |

### Model Accuracy Comparison

![Model Accuracy Comparison](images/model_comparison.png)

Logistic Regression achieved the highest accuracy and F1 score among
the evaluated models.

Its interpretability also makes it a practical candidate for
business applications where understanding predictions is important.

### ROC Curve Comparison

![ROC Curve Comparison](images/roc_curve.png)

Random Forest achieved the highest ROC-AUC of 0.8420, closely
followed by Logistic Regression at 0.8419.

The difference between these two models is minimal, so model
selection should also consider interpretability, operating costs,
and performance at the intended classification threshold.

### Feature Importance

![Random Forest Feature Importance](images/feature_importance.png)

Random Forest feature importance was used to examine which variables
contributed most to the model's predictions.

Feature importance describes predictive contribution and should
not be interpreted as proof of causation.

---

## Business Recommendations

### 1. Prioritize Month-to-Month Customers

Consider targeted retention campaigns for customers on
month-to-month contracts because this segment demonstrated
the highest observed churn rate.

### 2. Evaluate Long-Term Contract Incentives

Test loyalty programs and voluntary contract incentives to
determine whether they improve retention.

### 3. Implement Risk-Based Customer Segmentation

Use predicted churn probabilities to prioritize customers
for further evaluation and personalized outreach.

### 4. Optimize Classification Thresholds

Evaluate the business costs associated with false positives
and false negatives before selecting a classification threshold.

### 5. Measure Retention Campaign Effectiveness

Use controlled experiments to determine whether retention
interventions improve outcomes and justify their costs.

---

## Technical Skills Demonstrated

- Data cleaning and preprocessing
- Exploratory data analysis
- Categorical feature encoding
- Feature scaling
- Machine learning pipelines
- Binary classification
- Cross-validation
- Model comparison
- Confusion matrix analysis
- ROC-AUC evaluation
- Feature importance analysis
- Classification threshold optimization
- Business interpretation of analytical results

---

## Repository Structure

```text
telco-customer-churn-prediction/
│
├── data/
│   └── README.md
│
├── images/
│   ├── feature_importance.png
│   ├── model_comparison.png
│   └── roc_curve.png
│
├── notebooks/
│   └── telco_churn_prediction.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/yogi1097/telco-customer-churn-prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd telco-customer-churn-prediction
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Download the Dataset

Download the dataset from Kaggle and place the CSV file
inside the `data` directory.

Expected file location:

```text
data/WA_Fn-UseC_-Telco-Customer-Churn.csv
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the following notebook and run all cells:

```text
notebooks/telco_churn_prediction.ipynb
```

---

## Limitations

- Model performance was evaluated using historical customer data.
- Churn predictions do not establish the causes of customer attrition.
- Accuracy alone does not fully capture performance on the churn class.
- Actual financial benefits would require real-world validation.
- Model performance may change as customer behavior evolves.

---

## Future Improvements

- Evaluate additional ensemble learning algorithms.
- Perform systematic hyperparameter optimization.
- Develop an interactive customer churn prediction application.
- Incorporate model explainability techniques such as SHAP.
- Monitor model performance and data drift over time.

---

## View the Analysis

[Open Jupyter Notebook](notebooks/telco_churn_prediction.ipynb)

---

## Author

**Yogesh Kumar**

MS in Information Systems – Business Data Analytics  
Central Michigan University

[LinkedIn](https://www.linkedin.com/in/yogeshkumar1097/) |
[GitHub](https://github.com/yogi1097)