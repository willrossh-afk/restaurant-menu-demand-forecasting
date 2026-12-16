# Restaurant Menu Demand Forecasting

The study examines product-level demand in a food-service setting. Its two analysis branches organize the menu and model sales at weekly or monthly resolution, with an emphasis on how model scale affects interpretation.

## Data and evaluation

The commercial source links menu products to sales and price over time. The documentation distinguishes product catalog information, monthly summaries, and weekly demand. The commercial identity and underlying transactions are withheld.

## Method

The historical notebooks use agglomerative clustering for menu items, Poisson generalized linear models in the sales analysis, and OLS specifications in the log-demand analysis. Later blocks evaluate held-out observations.

## Historical notebooks

- [Menu clustering and Poisson modeling](notebooks/menu-clustering-and-poisson.ipynb) preserves Ward clustering, a chronological split, B-splines and forward selection. The historical output is a Cox–Snell pseudo-R² for one anonymized group.
- [Log order demand](notebooks/log-order-demand.ipynb) preserves the historical OLS comparisons and held-out errors on the log order-count scale. Training and test code use different lag construction, which limits interpretation.

These excerpts preserve code and selected aggregate diagnostics from the archived analysis. Source-specific preparation, location details, catalog labels, figures and row-level results are omitted. The notebooks require intermediate variables created from the excluded inputs.

Weather features in the original study used [Open-Meteo historical weather data](https://open-meteo.com/en/docs/historical-weather-api). The excerpts reference feature names from that workflow.

## Interpretation

A log transformation changes how forecast errors and predictions should be read. The archived demand model measures error on log-transformed order counts. The sales specification fits log-transformed net sales, but its evaluation call inherits the demand target. The archived sales-specification error is therefore unsuitable for comparing either model's forecast accuracy. Their evaluation also depends on verifying the timing of inputs and the split.

## Technical environment and access

The historical workflow uses Python, pandas, NumPy, scikit-learn, statsmodels, and plotting libraries. The environment is described from the archive.

Input datasets are excluded. The experiments were not rerun during preparation. Reproduction would require access to the original inputs and environment.

The source is an anonymized academic case study using commercial data. The archived notebook headers do not identify individual contributions.
