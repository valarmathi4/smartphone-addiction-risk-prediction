# Smartphone Addiction Risk Prediction Using SVM, CAFO-HL and ACAT

## 1. Project Overview

This research project investigates machine-learning and hybrid classification approaches for predicting smartphone-addiction risk levels among teenagers using smartphone usage and behavioural data.

Three classification approaches are evaluated:

1. Support Vector Machine (SVM)
2. CAFO-HL
3. ACAT

The objective is to compare their classification performance, particularly their ability to identify different addiction-risk categories.

**Note:** The target categories represent dataset-derived risk labels and should not be interpreted as clinically validated diagnoses.

## 2. Research Objectives

- Develop classification models for smartphone-addiction risk prediction.
- Implement and evaluate SVM, CAFO-HL and ACAT.
- Apply consistent preprocessing and validation procedures.
- Address class imbalance during model development.
- Compare models using multiple evaluation metrics.
- Examine class-wise classification performance.

## 3. Dataset

**Dataset:** Teen Smartphone Usage and Addiction Impact

**Source:** Kaggle  
https://www.kaggle.com/datasets/sumedh1507/teen-phone-addiction

**Creator:** sumedh1507

**Licence:** CC0 – Public Domain (as displayed on the Kaggle dataset page).

The dataset contains information relating to:
- Smartphone usage patterns
- Addiction levels
- Academic performance
- Time distribution across activities
- Behavioural and related indicators

Place the downloaded dataset in the `dataset/` directory.

Expected filename:

`teen_phone_addiction_dataset.csv`

## 4. Methodology

The research workflow consists of:

1. Dataset loading
2. Data inspection and preprocessing
3. Feature preparation
4. Class imbalance handling
5. Model training
6. Repeated stratified cross-validation
7. Performance evaluation
8. Comparative analysis

### 4.1 Data Preprocessing

The implementation uses preprocessing procedures including:

- Feature scaling using StandardScaler.
- Handling numerical and categorical features.
- Exclusion of identifier and non-predictive columns.
- Class imbalance handling using SVM-SMOTE, where specified in the model pipeline.

Preprocessing and resampling should be performed within the training folds to avoid data leakage.

### 4.2 Classification Models

**SVM – Support Vector Machine**

A supervised classification approach used to identify decision boundaries between addiction-risk categories.

**CAFO-HL**

A hybrid classification approach evaluated as part of the comparative research.

**ACAT**

An additional classification approach evaluated against SVM and CAFO-HL using the same validation framework.

Refer to the implementation notebook for the exact architecture, training procedures and hyperparameters of each model.

## 5. Experimental Validation

The models are evaluated using:

- Stratified 5-fold cross-validation
- 5 repetitions
- 25 evaluation folds in total

All three models use the same validation framework for a fair comparison.

## 6. Evaluation Metrics

The following metrics are used:

- Accuracy
- Macro Precision
- Macro Recall
- Macro F1-score
- Balanced Accuracy
- Class-wise Precision, Recall and F1-score

Macro F1-score is particularly important because the dataset contains imbalanced class distributions.

## 7. Repository Structure

```text
smartphone-addiction-risk-prediction/
│
├── README.md
├── .gitignore
├── requirements.txt
│
├── smartphone_addiction_risk_prediction.ipynb
│
├── dataset/
│   ├── README.md
│   └── teen_phone_addiction_dataset.csv
│
└── results/
    ├── README.md
    ├── ACAT_25fold_results_corrected.csv
    ├── CAFO_HL_Classwise_Performance.csv
    └── SVM_Corrected_25Fold_Results.csv
```

## 8. Installation and Execution

Clone the repository:

```bash
git clone https://github.com/valarmathi4/smartphone-addiction-risk-prediction.git
```

Navigate to the project directory:

```bash
cd smartphone-addiction-risk-prediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook using Jupyter:

```bash
jupyter notebook
```

Alternatively, open the notebook in Google Colab.

Ensure the dataset is placed in the expected location before running the notebook.

## 9. Experimental Results

The repository includes selected experimental result files for SVM, CAFO-HL and ACAT.

The results are intended to support comparison of classification performance across the evaluated models.

Refer to the `results/` directory for the available CSV files.

## 10. Reproducibility

For reproducibility:

- Use the same dataset version.
- Follow the preprocessing steps documented in the notebook.
- Maintain the same cross-validation strategy.
- Use the same model configurations.
- Refer to the notebook for implementation details and evaluation procedures.

## 11. Limitations

The target addiction-risk categories are derived from the dataset's `Addiction_Level` variable. The original scoring methodology is not fully documented.

Therefore, the classification output should be understood as prediction of dataset-defined categories rather than clinical diagnosis.

## 12. Author

**Research Project:** Smartphone Addiction Risk Prediction

**Researcher:** Valarmathi S.

**GitHub Repository:**  
https://github.com/valarmathi4/smartphone-addiction-risk-prediction

## 13. Dataset Citation

Sumedh1507. *Teen Smartphone Usage and Addiction Impact Dataset*. Kaggle.

https://www.kaggle.com/datasets/sumedh1507/teen-phone-addiction

## 14. Acknowledgement

The author acknowledges the dataset contributor for making the dataset available through Kaggle and the open-source Python community for the tools used in this research.
