
### Overview
All analyses are implemented in Python using `pandas`, `numpy`, `matplotlib`, `seaborn`, and, where needed, `scikit-learn`.


### Common pipeline
1. **Ingestion** – load `.csv` data from `/data/`.  
2. **Validation** – check for nulls, outliers, type mismatches.  
3. **Transformation** – feature engineering, grouping, normalization.  
4. **Visualization** – high-resolution PNGs (300 dpi) in `/visuals/`.  
5. **Reporting** – embedded in `README.md` and `/dashboard/index.html`.

### Analytical highlights
- Time-series smoothing for monthly metrics.  
- Grouped descriptive stats & boxplots for categorical comparisons.  
- Simple predictive modeling (ARIMA / ensemble) for demand trends.  
- KPI-oriented summaries: retention %, MAPE, turnaround days.
