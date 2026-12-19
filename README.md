# House Price Analysis and Prediction

A statistical data analysis project investigating the property features associated with house prices and evaluating multiple linear regression as a prediction model.

## Research question

Which housing features are associated with house prices, and how well can those features predict prices for unseen properties?

## Dataset

The [Housing Prices Dataset](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset) from Kaggle contains 545 housing records and 13 original variables, including price, area, bedrooms, bathrooms, stories, parking, air conditioning and furnishing status.

The quality checks found no missing values, exact duplicate rows, non-positive prices or non-positive areas. The original 545 records were retained.

Download `Housing.csv` from the source and place it beside the notebook. The dataset is not included in this repository; consult the source for its usage terms.

## Methods

- Data validation and descriptive statistics
- Scatterplots, correlation heatmap and categorical boxplots
- Pearson correlation analysis
- Mann–Whitney U and Kruskal–Wallis hypothesis tests (5% significance level)
- One-hot encoding and multiple linear regression
- 80/20 train-test split (436 training and 109 testing observations; random state 42)
- Held-out model evaluation and residual diagnostics

## Key findings

| Feature | Pearson correlation with price |
| --- | ---: |
| Area | 0.536 |
| Bathrooms | 0.518 |
| Stories | 0.421 |
| Parking | 0.384 |
| Bedrooms | 0.366 |

Area had the strongest positive linear association with price among the numerical predictors examined.

Both the Mann–Whitney U test (air conditioning; U = 50,292, p = 1.549 × 10⁻²⁶) and the Kruskal–Wallis test (furnishing status; H = 69.583, p = 7.767 × 10⁻¹⁶) indicated statistically significant differences in price distributions. These associations do not establish causation, and the Kruskal–Wallis result does not identify which furnishing groups differ without follow-up comparisons.

## Model performance

| Test-set metric | Value |
| --- | ---: |
| R² | 0.6529 |
| MAE | 970,043.40 |
| RMSE | 1,324,506.96 |

The model accounts for approximately 65.29% of observed price variation on the held-out test set. Errors are expressed in the dataset's original price units.

## Limitations and future work

- The sample size and available predictors limit generalizability.
- Detailed location, property age and market conditions are not recorded.
- Test-set residuals show right skew and possible non-constant error variance; some high-priced properties are substantially underestimated.
- A single random train-test split provides limited evidence about generalization.
- Future work could include examining training-set regression diagnostics, cross-validation, log-price transformations and comparison with nonlinear models.

## Getting started

1. Download or clone this repository.
2. Download `Housing.csv` from the linked Kaggle dataset and place it in the repository root.
3. Install the required packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Start Jupyter Notebook:

   ```bash
   python -m notebook
   ```

5. Open `house_price_analysis.ipynb` and run the cells in order.

## Tools

Python, Pandas, NumPy, Matplotlib, SciPy, Scikit-learn and Jupyter Notebook.
