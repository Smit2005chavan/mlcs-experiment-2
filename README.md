# Phishing Dataset Preparation & Validation

**MLCS Experiment 02** · Machine Learning for Cyber Security

A machine-learning-for-cybersecurity lab experiment focused on preparing and validating a dataset for **phishing website classification**. This stage concentrates on data quality, feature understanding, and readiness for model experimentation.

## Objective

Build a documented workflow to identify a cybersecurity classification problem, select a public dataset, inspect its quality, and prepare it for supervised machine learning.

## Dataset described in this experiment

- **Dataset:** Phishing Website Detector dataset (Kaggle)
- **Samples:** 11,430
- **Features:** 30 numerical attributes
- **Format:** CSV
- **Target column:** `class`
- **Class proportions reported in the original experiment:** 53.87% phishing and 46.13% legitimate

Dataset versions and preprocessing can change these figures. Refer to the included data and experiment outputs when reproducing the work.

## Workflow

1. Define phishing website detection as a binary classification task.
2. Load the public dataset.
3. Check missing values, duplicate rows, data types, outliers, and class balance.
4. Explore relationships between selected features and the target.
5. Consider resampling and synthetic-data options; the original experiment did not apply SMOTE because the observed class distribution was considered sufficiently balanced.
6. Train a Random Forest validation model to check that the prepared data can support a basic supervised-learning workflow.

## Reported validation

The original README reports an 80/20 stratified split and **96.78% validation accuracy** for a Random Forest check, with a confusion matrix:

| Measure | Reported count |
|---|---:|
| True negatives | 1,054 |
| False positives | 23 |
| False negatives | 51 |
| True positives | 1,158 |

This is a dataset-validation experiment, not evidence of production readiness. Reproduce the split and inspect the code before comparing results; ensure preprocessing is fitted only on training data and use a separate untouched test set for final evaluation.

## Technology

**Python** · **Pandas** · **NumPy** · **Scikit-learn** · **Google Colab** · **Kaggle**

## Learning outcomes

- Structured dataset selection and validation.
- Handling missing values, duplicates, and class imbalance.
- Understanding URL and domain-related phishing indicators.
- Using a baseline model to validate a machine-learning data workflow.
- Documenting evaluation assumptions and limitations.

## Responsible use

Use the dataset for defensive research and education. Do not use model outputs as the sole basis for blocking users or declaring a site malicious.


## Related phishing-detection work

These repositories document related parts of the phishing and malicious-URL research work. They are separate academic experiments, not a claim of one shared production pipeline or identical datasets.

- [Phishing Dataset Preparation & Validation — Experiment 02](https://github.com/Smit2005chavan/mlcs-experiment-2)
- [Phishing URL Feature Engineering & Analysis — Experiment 04](https://github.com/Smit2005chavan/mlcs-experiment-4)
- [Phishing Detection Model Benchmark — Experiment 05](https://github.com/Smit2005chavan/mlcs-experiment-5)
- [Malicious URL Detection Pipeline — Experiment 07](https://github.com/Smit2005chavan/mlcs-experiment-7)
- [Phishing Website Detection — ML System Design](https://github.com/Smit2005chavan/phishing-detection-ml)

---

MLCS academic experiment by [Smit Chavan](https://github.com/Smit2005chavan).
