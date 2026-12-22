# Experimental Results and Evaluation Outputs

This folder contains the experimental results, cross-validation predictions, model performance summaries, class-wise evaluation metrics, and statistical comparison outputs generated during the smartphone addiction risk classification study.

Four classification models were evaluated:

1. Support Vector Machine (SVM)
2. TabTransformer
3. ACAT – Adaptive Class-Aware TabTransformer
4. CAFO-HL – Stacking Ensemble

## 1. Model Performance Results

| File | Description |
|---|---|
| `Final_Four_Model_Performance.csv` | Overall performance comparison of all four models. |
| `Overall_Performance_Summary.csv` | Summary of model evaluation metrics. |
| `Foldwise_Performance.csv` | Performance metrics for individual cross-validation folds. |

## 2. Cross-Validation Results

The models were evaluated using repeated stratified 5-fold cross-validation (5 repetitions), resulting in 25 evaluation folds.

| File | Description |
|---|---|
| `SVM_Corrected_25Fold_Results.csv` | SVM cross-validation performance results. |
| `SVM_Corrected_25Fold_Results (3).csv` | Additional SVM result file; verify against the other SVM file before treating it as final. |
| `TabTransformer_Corrected_25Fold_Results.csv` | TabTransformer cross-validation performance results. |
| `ACAT_25fold_results_corrected.csv` | ACAT cross-validation performance results. |

## 3. Out-of-Fold Prediction Files

These files contain the out-of-fold predictions generated during repeated cross-validation.

| File | Description |
|---|---|
| `TabTransformer_Corrected_25Fold_Predictions.csv` | TabTransformer prediction outputs across 25 folds. |
| `ACAT_25fold_predictions_corrected (2).csv` | ACAT prediction outputs across 25 folds. |
| `CAFO_HL_proposed_25fold_predictions.csv` | CAFO-HL prediction outputs across 25 folds. |

Each prediction file contains repeated evaluation predictions. The 15,000 prediction rows per model represent 3,000 records evaluated over five repetitions, not 15,000 independent records.

## 4. Class-Wise Performance

| File | Description |
|---|---|
| `CAFO_HL_Classwise_Performance.csv` | Class-wise evaluation results for CAFO-HL. |
| `Final_Classwise_Comparison.csv` | Class-wise comparison across the evaluated models. |
| `Final_Per_Class_Performance.csv` | Per-class precision, recall, and F1-score results. |

The four target categories are:

- Absence
- Mild
- Moderate
- Severe

## 5. Statistical Test Results

| File | Description |
|---|---|
| `FINAL_VERIFIED_STATISTICAL_TESTS.csv` | Verified statistical comparison results. |
| `Final_Four_Model_Statistical_Tests.csv` | Statistical comparisons among the four classification models. |
| `Final_Statistical_Significance_Tests.csv` | Statistical significance evaluation outputs. |

Corrected paired statistical testing and Holm adjustment were used to assess model performance differences across the repeated cross-validation folds.

## 6. Evaluation Metrics

The experimental results include:

- **Accuracy:** Overall proportion of correctly classified records.
- **Macro-F1 Score:** Average F1-score across all four classes, giving equal weight to each class.
- **Balanced Accuracy:** Average recall across the four classes.
- **Precision:** Proportion of predicted class instances that are correct.
- **Recall:** Proportion of actual class instances correctly identified.
- **F1-score:** Harmonic mean of precision and recall.

## 7. Important Notes

- Results were generated using repeated stratified 5-fold cross-validation with five repetitions.
- Prediction files contain repeated out-of-fold predictions.
- Statistical comparisons account for repeated cross-validation using a corrected testing approach and Holm adjustment.
- These results represent classification performance on the dataset used in this study.
- The results should not be interpreted as clinical diagnosis or proof of real-world screening effectiveness.

