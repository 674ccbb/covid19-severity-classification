# Do Immune Cell Proportions Improve Classification of COVID-19 Severity Beyond Age and Sex?

## Overview

This project investigates whether immune cell proportions provide additional information for classifying COVID-19 severity beyond age and sex.

Using publicly available single-cell RNA sequencing (scRNA-seq) data from Ren et al. (2021), I compared three logistic regression models at the patient level.

## Research Questions

1. How do immune cell proportions differ between patients with mild/moderate and severe/critical COVID-19?
2. How well can immune cell proportions alone distinguish between the two severity groups?
3. Does adding immune cell proportions improve classification beyond age and sex?

## Dataset

- Source: Ren et al. (2021), Cell
- Data type: Single-cell RNA sequencing
- Sample type: Peripheral blood mononuclear cells (PBMCs)
- Patients: 57
  - Mild/Moderate: 18
  - Severe/Critical: 39

Four immune cell populations were included:

- T cells
- B cells
- Natural killer (NK) cells
- Monocytes

## Methods

- Patient-level feature aggregation
- Exploratory data analysis
- L2-regularized logistic regression
- Repeated stratified 5-fold cross-validation (20 repeats)
- Model evaluation using ROC-AUC
- Sensitivity analysis adjusting for sample type and sampling day

## Results

| Model | Features | Mean ROC-AUC |
|-------|----------|--------------|
| Baseline | Age + Sex | 0.8964 |
| Immune only | Immune cell proportions | 0.6265 |
| Combined | Age + Sex + Immune cell proportions | 0.9271 |

The combined model improved mean ROC-AUC by 0.0308 compared with the baseline model. The improvement was positive across all 20 repetitions.

After adjusting for sample type and sampling day, the improvement decreased to 0.0212.

### Model Performance

![Model Performance](figures/auc.png)

*Figure 1. Distribution of ROC-AUC scores across 100 validation folds for the three logistic regression models.*

### Incremental Value of Immune Cell Proportions

![Incremental Value](figures/delta.png)

*Figure 2. Distribution of ΔAUC across 20 cross-validation repetitions in the primary and sensitivity analyses. The dashed line represents no improvement over the corresponding baseline model.*

## Conclusion

Age and sex alone showed strong classification performance in this cohort. Adding immune cell proportions led to a modest improvement, although the gain was smaller after accounting for sampling characteristics.

Given the small sample size, these findings should be interpreted with caution and require further validation in independent cohorts.

## Tools

- Python
- Pandas
- NumPy
- Scanpy
- Scikit-learn
- Matplotlib
- Seaborn

## Data Availability

The original dataset is publicly available through CZ CELLxGENE Discover. Raw data are not included in this repository.

## Reference

Ren, X. et al. (2021).
COVID-19 immune features revealed by a large-scale single-cell transcriptome atlas.
*Cell*, 184(7), 1895–1913.e19.

https://doi.org/10.1016/j.cell.2021.01.053
