# Used-Car Price Drivers

## Summary

This project uses CRISP-DM to examine 426,880 used-car listings and identify listing attributes associated with asking price. A 393,330-row modeling table is created after excluding 32,895 listings with non-positive prices and 655 listings above $100,000. The cleaned data's median asking price is $15,000.

The analysis finds large differences among vehicle segments: pickup listings have a $27,999 median asking price, compared with $10,995 for sedans. The estimated pickup-minus-sedan median gap is $17,004 (95% bootstrap percentile interval: $16,997–$17,592). In a reproducible 30,000-listing sample, a tuned random forest achieved a holdout MAE of **$4,731**, improving on the median-only baseline MAE of **$11,225**. Year and odometer were the two most important grouped random-forest inputs in this sample.

These are associations in asking-price data, not evidence of consumer preferences, sale prices, or causal effects. Treat the model as a screening aid, not an automatic pricing rule.

## Deliverable

- [Analysis notebook](prompt_II.ipynb) — data understanding, preparation, visualization, cross-validation, grid search, model evaluation, and recommendations.

## Method and model results

The analysis keeps listings priced from $1 to $100,000, imputes missing feature values within model pipelines, and uses 11 predictors: year, odometer, manufacturer, condition, cylinders, fuel, title status, transmission, drive, body type, and state. ID, VIN, region, and model name are omitted from this compact baseline. A seeded 30,000-row sample is split into 24,000 training and 6,000 holdout listings; training uses shuffled three-fold cross-validation.

MAE is the primary metric because it is an average prediction error in dollars. RMSE gives greater weight to larger misses, and R² is a complementary measure of explained variation.

| Model | Cross-validation MAE | Holdout MAE | Holdout RMSE | Holdout R² |
|---|---:|---:|---:|---:|
| Median-price baseline | $11,166 | $11,225 | $14,939 | -0.062 |
| Ridge regression (best alpha = 10) | $7,623 | $7,705 | $11,036 | 0.420 |
| Random forest | $4,941 | $4,731 | $7,752 | 0.714 |

## Recommendations for dealers

1. Use segment-specific pricing and acquisition benchmarks. The cleaned data's median asking price is $27,999 for pickups and $10,995 for sedans, with an estimated median gap of $17,004 (95% bootstrap interval: $16,997–$17,592); compare like with like rather than applying a single price target across inventory.
2. Record model year, mileage, manufacturer, body type, drivetrain, fuel, title status, and state consistently. Year and odometer contributed most to grouped random-forest importance; these fields support more useful comparisons.
3. Verify condition and mileage at intake. Condition is missing for 38.4% of cleaned listings, and raw category medians vary substantially. Treat condition labels as one input among several, not as a standalone pricing rule.
4. Review unusual or high-value vehicles manually. The forest's holdout average absolute error is still about $4,700, and the model has not been validated against completed sales.

## Limitations and next steps

The source has substantial missingness, including condition (40.8% before filtering), drive (30.6%), and type (21.8%). The model uses a random listing sample and random holdout, excludes zero-price and above-$100,000 listings, and omits trim, detailed model, exact location, seller, accident history, and sale outcomes. Its scores may not hold for future markets or individual vehicle segments. Before operational use, evaluate on newer listings and actual transaction prices, review subgroup errors, and add reliable vehicle-history and trim-level data.

## Run the notebook

Open `prompt_II.ipynb` in Jupyter or VS Code with a Python environment containing pandas, seaborn, matplotlib, scikit-learn, and IPython. Run all cells from the starter folder so `data/vehicles.csv` resolves correctly.
