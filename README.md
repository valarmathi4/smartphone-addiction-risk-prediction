# Smartphone Addiction Risk Prediction Using Machine Learning and Deep Learning

## Project Overview

This project explores the classification of smartphone-use risk categories using machine learning and deep learning techniques. It compares four classification approaches to investigate how effectively different models classify records into four categories: **Absence, Mild, Moderate, and Severe**.

The study evaluates conventional machine learning, transformer-based learning, an adaptive class-aware transformer approach, and a stacking ensemble.

The project is intended for research and educational purposes. Its predictions represent dataset-derived categories and should not be interpreted as clinical diagnoses of smartphone addiction or nomophobia.

## Objectives

- Classify smartphone-use risk into four categories.
- Compare machine learning and deep learning classification models.
- Address class imbalance during model development.
- Evaluate models using repeated stratified cross-validation.
- Compare predictive performance using statistical tests.
- Examine the strengths and limitations of different classification approaches.

## Dataset

**Dataset:** Teen Smartphone Usage and Addiction Impact Dataset  
**Source:** [Kaggle – Sumedh Patil](https://www.kaggle.com/datasets/sumedh1507/teen-phone-addiction)

The dataset was obtained from Kaggle and contains information related to smartphone usage and behavioural characteristics.

The downloaded version used in this project contains:

- **Records:** 3,000
- **Original columns:** 25
- **Input features after preprocessing:** 15
- **Target variable:** `Addiction_Level`
- **Classification categories:** 4

The original numerical `Addiction_Level` variable was converted into four classification categories. The original target score was excluded from the input features to avoid direct target leakage.

### Target Categories

| Category | Description |
|---|---|
| Absence | Lowest score range |
| Mild | Mild risk category |
| Moderate | Moderate risk category |
| Severe | Highest score range |

The class distribution in the downloaded dataset was:

| Category | Number of records |
|---|---:|
| Absence | 42 |
| Mild | 193 |
| Moderate | 517 |
| Severe | 2,248 |
| **Total** | **3,000** |

The dataset is a secondary data source. The dataset creator's description reports survey-based data collection; however, the original collection procedure and consent documentation have not been independently verified.

## Data Preprocessing

The following preprocessing activities were performed:

1. Dataset loading and inspection.
2. Removal of identifier and irrelevant columns.
3. Target-category generation using `Addiction_Level`.
4. Exclusion of the original numerical target from the predictor set.
5. Handling of missing values.
6. Encoding of categorical variables.
7. Feature scaling where required by the model.
8. Class-imbalance handling during model training.
9. Preparation of the final dataset containing 15 input features.

Preprocessing was incorporated into the model evaluation workflow to reduce the risk of information leakage between training and testing data.

## Models Implemented

Four classification models were evaluated:

### 1. Support Vector Machine (SVM)

A conventional machine learning classifier used as a baseline model for comparing the performance of more advanced approaches.

### 2. TabTransformer

A transformer-based deep learning model designed to learn contextual representations of categorical features.

### 3. ACAT – Adaptive Class-Aware TabTransformer

An adaptive class-aware transformer-based approach designed to improve classification performance across imbalanced risk categories.

### 4. CAFO-HL – Stacking Ensemble

A stacking-based ensemble approach that combines model predictions to generate the final classification output.

## Experimental Setup

- **Cross-validation:** Stratified 5-fold cross-validation repeated 5 times.
- **Total evaluation folds:** 25.
- **Evaluation approach:** Repeated out-of-fold predictions.
- **Evaluation metrics:** Accuracy, Macro-F1 Score, and Balanced Accuracy.
- **Statistical analysis:** Corrected paired statistical tests with Holm adjustment for multiple comparisons.

The repeated evaluation produces 15,000 out-of-fold prediction rows per model. These are repeated predictions across evaluation runs, not 15,000 independent participants.

## Performance Comparison

The following table presents the mean and standard deviation obtained across the 25 evaluation folds.

| Model | Accuracy (%) | Macro-F1 (%) | Balanced Accuracy (%) |
|---|---:|---:|---:|
| SVM | 89.38 ± 1.40 | 76.27 ± 3.81 | 77.16 ± 3.94 |
| TabTransformer | **94.89 ± 1.11** | **86.52 ± 3.30** | 87.39 ± 3.57 |
| ACAT | 94.23 ± 1.23 | 84.69 ± 4.17 | **87.64 ± 4.84** |
| CAFO-HL | 92.70 ± 1.11 | 79.72 ± 3.46 | 85.63 ± 3.26 |

### Key Observations

- TabTransformer achieved the highest mean accuracy and Macro-F1 score.
- ACAT achieved the highest mean balanced accuracy.
- CAFO-HL demonstrated competitive accuracy and balanced accuracy.
- The results show that model performance differs across evaluation metrics.
- Statistical comparisons were conducted to examine whether observed performance differences were significant.

## Statistical Analysis

Corrected paired statistical tests were used to compare model performance across the repeated cross-validation folds.

Holm adjustment was applied to account for multiple comparisons.

The statistical analysis considered:

- Accuracy
- Macro-F1 Score
- Balanced Accuracy

The results indicate that the performance differences between models depend on the evaluation metric. Not every observed numerical improvement was statistically significant.

## Repository Structure

```text
smartphone-addiction-risk-prediction/
│
├── dataset/
│   └── teen_phone_addiction_dataset.csv
│
├── results/
│   ├── ACAT_25fold_predictions_corrected (2).csv
│   ├── ACAT_25fold_results_corrected.csv
│   ├── CAFO_HL_Classwise_Performance.csv
│   ├── CAFO_HL_proposed_25fold_predictions.csv
│   ├── FINAL_VERIFIED_STATISTICAL_TESTS.csv
│   ├── Final_Classwise_Comparison.csv
│   ├── Final_Four_Model_Performance.csv
│   ├── Final_Four_Model_Statistical_Tests.csv
│   ├── Final_Per_Class_Performance.csv
│   ├── Final_Statistical_Significance_Tests.csv
│   ├── Foldwise_Performance.csv
│   ├── Overall_Performance_Summary.csv
│   ├── SVM_Corrected_25Fold_Results.csv
│   ├── SVM_Corrected_25Fold_Results (3).csv
│   ├── TabTransformer_Corrected_25Fold_Predictions.csv
│   └── TabTransformer_Corrected_25Fold_Results.csv
│
├── smartphone_addiction_risk_prediction (5).ipynb
├── requirements.txt
└── README.md
```

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- PyTorch
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/valarmathi4/smartphone-addiction-risk-prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd smartphone-addiction-risk-prediction
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Open the Notebook

Open the notebook using Jupyter Notebook or Google Colab:

`smartphone_addiction_risk_prediction (5).ipynb`

### 5. Execute the Notebook

Run the notebook cells in the required order. Ensure that the dataset and any required model-result files are available at the paths referenced in the notebook.

**Reproducibility note:** Some notebook sections may depend on previously generated result files or Google Drive paths. The repository's saved CSV results provide supporting evaluation outputs; a completely fresh run may require updating those file paths and ensuring all required inputs are available.

## Limitations

- The study uses a secondary dataset obtained from Kaggle.
- The original data-collection procedure and consent documentation have not been independently verified.
- The target categories are derived from numerical score ranges and are not independently validated clinical categories.
- The dataset has a substantial class imbalance.
- External-dataset validation has not been established.
- Model performance on this dataset does not establish clinical diagnostic accuracy or generalisation to all adolescent populations.

## Conclusion

This project presents a comparative evaluation of four classification approaches for smartphone-use risk categories. TabTransformer achieved the highest mean accuracy and Macro-F1 score, while ACAT achieved the highest mean balanced accuracy.

The findings provide a basis for further research into classification methods for smartphone-use behavioural data. Additional validation using independently collected and appropriately documented datasets is necessary before considering practical health-related applications.

## Author

**Valarmathi S**

GitHub: [@valarmathi4](https://github.com/valarmathi4)

Repository: [Smartphone Addiction Risk Prediction](https://github.com/valarmathi4/smartphone-addiction-risk-prediction)

---

*This project was developed for academic and research purposes.*
