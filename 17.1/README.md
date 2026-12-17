# Practical Application III: Comparing Classifiers

This project uses the UCI Bank Marketing dataset to compare Logistic Regression, K-Nearest Neighbors, Decision Tree, and Support Vector Machine classifiers for predicting whether a client subscribes to a term deposit.

## Files

- [Completed notebook](./prompt_III.ipynb) — data checks, visual exploration, feature preparation, baseline, model comparison, cross-validation, grid search, interpretation, and recommendations.

## Summary

The data contains 41,188 customer-contact records and 20 input features. There are 4,640 `yes` outcomes (about 11.27%) and 36,548 `no` outcomes, with no blank fields in the supplied CSV. A majority-class classifier therefore reaches about 88.73% accuracy while finding no subscribers, which is why the notebook also reports balanced accuracy, precision, recall, and F1 for `yes`.

The business objective is to help prioritize pre-call outreach. The model deliberately excludes `duration`, because call length is only known after the call and would leak outcome information. The `pdays=999` sentinel is represented with a separate “previously contacted” indicator. The default-model timing comparison and cross-validation use the same stratified training sample to keep the default RBF SVM computationally practical; the primary Logistic Regression and tuned Decision Tree use the full training split.

The notebook's final recommendation is to treat model scores as a ranking aid, test them in a randomized campaign pilot, choose thresholds based on outreach capacity and error costs, and validate on current data before operational use. The records are historical and specific to one bank, so results should not be assumed to transfer unchanged to a modern campaign.

## Run order

Open `prompt_III.ipynb` from this folder and run the cells from top to bottom. The CSV path in the notebook is relative to this folder: `data/bank-additional-full.csv`. Model scores and timing values are calculated when the notebook runs.

## Data source

UCI Machine Learning Repository, [Bank Marketing dataset](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing). The assignment references the accompanying study by Moro, Cortez, and Rita (2014).
