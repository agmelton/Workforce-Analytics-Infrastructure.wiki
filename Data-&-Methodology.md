# Data & Methodology

### Overview
All analyses are implemented in Python using `pandas`, `numpy`, `matplotlib`, `seaborn`, and, where needed, `scikit-learn`.

### Projects at a glance
| Project | Key Focus | Data Volume |
|----------|------------|-------------|
| Workforce Analytics Infrastructure | HR efficiency – time-to-fill metrics | 340 rows |
| Retail & Manufacturing Analytics | SKU forecasting & inventory | ~5 000 records |
| Donor Intelligence System | Donor segmentation & LTV | 1 650 donors |
| Digital Compliance Framework | PII detection & engagement | 200 comments |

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
