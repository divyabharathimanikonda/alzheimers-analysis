# alzheimers-analysis

This repository contains three Jupyter notebooks for analyzing cognitive diagnosis outcomes using MMSE-based features and machine learning models. Each notebook focuses on one diagnosis outcome and follows a similar workflow: data preprocessing, exploratory analysis, model training, evaluation, and decision tree visualization. Based on the finalized ADRD notebook structure you shared, all three notebooks are organized around the same analysis pipeline. :contentReference[oaicite:0]{index=0}

## Repository contents

### `ADRD_analysis.ipynb`
This notebook focuses on **ADRD classification**.

It includes:
- preprocessing of the encoded dataset
- creation and cleanup of derived variables such as:
  - `ATTENTION_SCORE`
  - `THREE_STAGE_COMMAND`
- exploratory analysis of:
  - variable types
  - missing values
  - summary statistics
  - sex distribution
  - age-group distribution
  - correlations between MMSE-related variables and diagnosis labels
- feature selection and removal of non-modeling columns
- train/test split for ADRD prediction
- model training using:
  - Logistic Regression
  - Decision Tree
  - Random Forest
- model evaluation using:
  - confusion matrix
  - classification report
  - ROC AUC
  - sensitivity
  - specificity
- feature importance analysis
- ROC curve comparison for Decision Tree vs Random Forest
- final clean decision tree figure export for ADRD

### `ACD_analysis.ipynb`
This notebook focuses on **all-cause dementia classification** using the `ALL_CAUSE_DEMENTIA` target.

It includes:
- preprocessing of the encoded dataset
- generation of derived MMSE-related variables
- summary statistics and missing-value checks
- exploratory plots for age and sex distributions
- overlap checks between diagnosis labels such as:
  - MCI
  - ADRD
  - ALL_CAUSE_DEMENTIA
- feature preparation for modeling
- train/test split for all-cause dementia prediction
- model training using:
  - Logistic Regression
  - Decision Tree
  - Random Forest
- model evaluation using:
  - confusion matrix
  - classification report
  - ROC AUC
  - sensitivity
  - specificity
- feature importance analysis
- ROC curve comparison for Decision Tree vs Random Forest
- final clean decision tree figure export for ACD

### `MCI_analysis.ipynb`
This notebook focuses on **MCI classification**.

It includes:
- preprocessing of the encoded dataset
- construction of derived MMSE-based features
- data inspection including:
  - descriptive statistics
  - missing-value summaries
  - data types
- exploratory analysis of age and sex distributions
- feature preparation for MCI prediction
- train/test split for MCI classification
- model training using:
  - Logistic Regression
  - Decision Tree
  - Random Forest
- model evaluation using:
  - confusion matrix
  - classification report
  - ROC AUC
  - sensitivity
  - specificity
- feature importance analysis
- ROC curve comparison for Decision Tree vs Random Forest
- final clean decision tree figure export for MCI

## Common workflow across notebooks

Each notebook generally follows this sequence:

1. Load the dataset  
2. Preprocess and clean variables  
3. Create derived MMSE subdomain scores  
4. Explore distributions and diagnosis relationships  
5. Select modeling features  
6. Train machine learning models  
7. Evaluate performance  
8. Generate publication-style decision tree figures  
9. Save final figures for reporting

## Output figures
The notebooks generate high-resolution figures for reporting, including:
- decision tree visualizations
- ROC curves
- exploratory plots

These figures are saved in publication-ready format for manuscript or presentation use.

## Notes
- `ADRD_analysis.ipynb` is for ADRD prediction
- `ACD_analysis.ipynb` is for all-cause dementia prediction
- `MCI_analysis.ipynb` is for MCI prediction
- all notebooks use a similar code structure so results can be compared consistently across diagnoses

## Requirements
Typical Python packages used in the notebooks include:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Suggested repository use
This repository is useful for:
- comparing diagnosis-specific classification pipelines
- studying MMSE-derived predictors
- generating interpretable decision tree figures
- reproducing analysis results for ADRD, ACD, and MCI
