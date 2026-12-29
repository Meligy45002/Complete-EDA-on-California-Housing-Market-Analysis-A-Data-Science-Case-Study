# California Housing Market — Complete EDA Case Study

**A 45-cell exploratory data analysis of the California housing market using pandas, Plotly, Seaborn and scikit-learn's built-in dataset.**

[Interactive project page](https://meligy45002.github.io/Complete-EDA-on-California-Housing-Market-Analysis-A-Data-Science-Case-Study/) · [Notebook](House%20price%20Data%20EDA.ipynb)

## Dataset

`sklearn.datasets.fetch_california_housing()` — **20,640 block groups**, 8 numeric features plus the median house value target:

| Feature | Meaning |
| --- | --- |
| `MedInc` | Median income in the block group (tens of thousands of USD) |
| `HouseAge` | Median house age |
| `AveRooms` / `AveBedrms` | Average rooms / bedrooms per household |
| `Population` / `AveOccup` | Block population / average occupants per household |
| `Latitude` / `Longitude` | Geographic coordinates |
| `MedHouseVal` | Median house value (target, capped at $500k) |

## What the notebook covers

1. **Data loading & inspection** — dataset description, shape `(20640, 9)`, dtypes, `describe()`, duplicates and missing values (none).
2. **Data cleaning** — missing-value and duplicate checks.
3. **Univariate analysis** — interactive Plotly histograms with marginal box plots for `MedInc`, `HouseAge`, `AveRooms`, `AveBedrms`, `Population`, `AveOccup` and `MedHouseVal`.
4. **Outlier detection & treatment** — IQR-based outlier ratios per feature (e.g. `MedInc` ~3%, `AveBedrms` ~7%, `Population` ~6%, `MedHouseVal` ~5%) and capping/dropping experiments (≈5.2% then ≈8.0% of rows are dropped at the two stages the notebook prints).
5. **GroupBy & aggregation** — grouped summaries and pivot-style comparisons.
6. **Bivariate analysis** — income vs house value, house age vs value, location scatter plots and correlation analysis.
7. **Multivariate analysis** — scatter-matrix and correlation heatmap.
8. **Feature engineering** — derived features and PCA-style compression experiments.

All visualisations are preserved as interactive Plotly figures in the notebook (hence its ~13.5 MB size).

## Key takeaways

- **Median income is the dominant driver** of median house value (strong positive relationship); location (latitude/longitude) adds strong spatial structure — coastal areas command much higher values.
- Many features are **heavily right-skewed** with long tails (`Population`, `AveOccup`, `AveRooms`); the target is **capped at $500k**, which shows up as a spike at the maximum.
- Outliers in this dataset are often real (dense urban block groups or luxury districts), so dropping/capping them removes signal as well as noise — treat them with care before modelling.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook "House price Data EDA.ipynb"
```

The dataset is fetched through scikit-learn (no download needed).

## Tech stack

`Python` · `pandas` · `NumPy` · `Plotly` · `Matplotlib` · `Seaborn` · `scikit-learn` · `geopy` · Jupyter

## License

[MIT](LICENSE)
