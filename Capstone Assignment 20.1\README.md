# Predictive Maintenance: Initial EDA and Baseline

**Author:** Roshan Joseph Vincent

## Executive summary

This project explores whether routine machine readings can help identify machine failure in the AI4I 2020 Predictive Maintenance dataset. The dataset contains 10,000 records and 14 columns. It has 339 failure records (3.39%) and 9,661 non-failure records. There are no missing cells or exact duplicate rows in the downloaded CSV.

Exploratory analysis found meaningful differences worth testing further: mean torque (+26.6%) and tool wear (+34.8%) were higher among failed records, and the 201+ minute tool-wear band had a 15.49% failure rate versus approximately 2.2%–2.9% in the lower bands. These are associations in this dataset, not causal findings. The 1.5×IQR audit flagged 418 rotational-speed and 69 torque values; because 89.9% of the torque outliers are failures, these observations were retained rather than removed.

A stratified 80/20 holdout evaluation of class-weighted Logistic Regression on raw readings plus engineered features (the baseline) caught 62 of 68 failures (91.2% recall), with 240 false alarms and 20.5% precision. Failure-class F1 was 0.335; average precision was 0.435 and ROC-AUC was 0.936. The engineered features improved every failure-class metric over a raw-readings-only model (recall 0.824, F1 0.242, average precision 0.382, ROC-AUC 0.907). The recall is promising for screening, but the low precision means the baseline would generate many false alerts. It is not ready for deployment.

## Rationale

Unexpected machine breakdowns can interrupt production and require unplanned repairs. Predicting elevated risk from operating measurements could help prioritize inspections, but missed failures and unnecessary inspections have different costs. This analysis establishes an initial evidence base and a baseline model to compare with later approaches.

## Research question

Can we predict whether an industrial machine is about to fail using its everyday operating readings—temperature, rotational speed, torque, and tool wear—early enough for maintenance to be scheduled?

## Data sources

The analysis uses the AI4I 2020 Predictive Maintenance dataset (`ai4i2020.csv`), downloaded from Kaggle/UCI and included in this folder. It is a publicly available **synthetic** dataset that reflects real predictive-maintenance data from industry, and it includes product type, five operating readings, the overall `Machine failure` label, and five failure-mode flags.

**Acknowledgement and sources**

- Dataset: Matzka, S. (2020). *AI4I 2020 Predictive Maintenance Dataset* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5HS5C> (licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- UCI repository: <https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset>
- Kaggle: <https://www.kaggle.com/datasets/stephanmatzka/predictive-maintenance-dataset-ai4i-2020>
- Introductory paper: Matzka, S. (2020). *Explainable Artificial Intelligence for Predictive Maintenance Applications.* 2020 Third International Conference on Artificial Intelligence for Industries (AI4I).

## Methodology

1. Check data quality: column types, missing values, exact duplicates, impossible readings, and consistency between `Machine failure` and the failure-mode flags. Clean by dropping duplicates and rows with a missing target (none were found, so no rows were removed).
2. Audit numeric outliers with the 1.5×IQR rule and |z| > 3, and measure the failure rate among flagged rows; retain unusual observations unless there is evidence they are data errors.
3. Engineer process-minus-air temperature, mechanical power (torque × rotational speed × 2π/60), a wear-torque product, and tool-wear bands.
4. Compare distributions and failure rates across sensor readings, product types, tool-wear bands, and failure modes using histograms, box plots, scatter plots, bar charts and a correlation heatmap.
5. Fit a class-weighted Logistic Regression pipeline on a stratified 80/20 train/test split (random state 42). Numeric values are median-imputed and standardized; categorical values are mode-imputed and one-hot encoded. Preprocessing is fitted on training data only. Model A uses raw readings only; Model B adds the engineered features and is the baseline.
6. Exclude UDI, Product ID, and the five failure-mode flags from predictors. IDs are not operating measurements, and failure-mode flags reveal information about the outcome.
7. **Evaluation metric:** recall on the failure class, reported together with precision, F1 and average precision. With only 3.4% failures, accuracy is misleading (always predicting "no failure" scores 96.6%), a missed failure is costlier than a false alarm, and precision-recall measures stay informative under imbalance. ROC-AUC and the confusion matrix are also reported.

## Results

- **Class balance:** 339/10,000 records indicate failure (3.39%).
- **Data quality:** no missing cells, no exact duplicate rows and no impossible readings were found, so the cleaning step removed no rows. 27 rows have a `Machine failure` label that disagrees with the failure-mode flags (9 failures with no mode, 18 non-failures with a mode); they were kept and documented.
- **Outliers:** the IQR screen flagged 418 rotational-speed readings (failure rate 8.4% vs. 3.2% otherwise), 69 torque readings (failure rate 89.9% vs. 2.8%), and 0 air-temperature, process-temperature, or tool-wear readings. Outliers were kept because they carry the strongest failure signal.
- **Failure-rate pattern:** failure rate was highest for low-type products (3.92%), followed by medium (2.77%) and high (2.09%). The 201+ minute tool-wear band had 118 failures among 762 records (15.49%). This band is smaller than the lower bands and should be interpreted with that denominator in mind.
- **Correlation with failure:** torque 0.19, wear-torque product 0.19, power 0.18, temperature difference −0.11, tool wear 0.11.
- **Model comparison** (2,000 stratified test records, 68 failures, threshold 0.5):

  | Metric (failure class) | A: raw readings only | B: raw + engineered (baseline) |
  |---|---|---|
  | Precision | 0.142 | 0.205 |
  | Recall | 0.824 | 0.912 |
  | F1 | 0.242 | 0.335 |
  | Average precision | 0.382 | 0.435 |
  | ROC-AUC | 0.907 | 0.936 |

- **Baseline confusion matrix:** 62 failures caught, 6 missed, 240 false alarms, and 1,692 true negatives.
- **Threshold trade-off:** raising the threshold from 0.5 to 0.8 cuts false alarms from 240 to 91 (precision 0.36) but lowers recall from 0.91 to 0.75.
- **Interpretation:** the baseline catches most failures but creates substantial inspection workload (about 1 in 5 alerts is a real failure). A decision threshold should be selected with maintenance staff based on the cost of a missed failure versus a false alarm. The dataset is synthetic with known failure rules, so engineered power and wear features may overstate real-world gains.

## Next steps

- Compare Decision Tree and k-Nearest Neighbors models using the same split and metrics.
- Tune the probability threshold against an explicit maintenance-capacity or cost target.
- Validate on a time-ordered or independent dataset and test for performance drift.
- Review data provenance and feature availability at the exact time an alert would be issued.
- Treat the benchmark findings as hypotheses until confirmed on real operational data.

## Outline of project

- [EDA and baseline notebook](./Predictive_Maintenance_EDA.ipynb)

## Contact and further information
roshan_jv@hotmail.com
