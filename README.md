# Nguyen Hoang Thanh Tam

Hi, I'm Tam — a Data Analyst working with SQL, Power BI, and Python.  
This GitHub is where I keep my end-to-end analytics projects, from raw Excel/API ingestion, Star Schemas, SQL, and Power BI reporting to statistical modeling and applied machine learning.

- LinkedIn: [linkedin.com/in/thanhtam1306](https://www.linkedin.com/in/thanhtam1306/)
- Email: tamnguyen130620004@gmail.com

---

## Projects

### 1. [Vietnam Equity Intelligence Analytics](https://github.com/thanhtam1306/vietnam-equity-intelligence-analytics) · [Live Demo](https://vn30-equity.onrender.com)
Stock market and foreign flow analysis on 30 VN30 tickers (HOSE & HNX).
- Collected 246 trading sessions (Nov 2025 – Nov 2026) from CafeF and 7 quarters of financial ratios from Simplize.
- Modeled into a Star Schema (4 Dim, 3 Fact) in PostgreSQL and DuckDB, with 17 SQL analysis queries.
- Added statistical & risk modeling (scipy, statsmodels, scikit-learn): hypothesis tests, Markowitz optimization, Monte Carlo & EWMA VaR/CVaR, Fair P/B Huber regression, and K-Means clustering across 5 DuckDB quant marts.
- Built a 6-page Power BI report (81 DAX measures) and a Flask + ECharts web app for stock lookup and backtesting.

### 2. [Dak Lak Ethnic Socioeconomic Analytics](https://github.com/thanhtam1306/daklak-ethnic-socioeconomic-analytics)
Socioeconomic analysis of 53 ethnic minority groups across 15 districts and 146 communes in Dak Lak Province.
- Cleaned and unpivoted 8 multi-header Excel survey files (91 sheets) into Parquet files and built a Star Schema (4 Dim, 12 Fact, 5 SQL Window Views) in PostgreSQL and DuckDB.
- Added quantitative modeling & legal-constrained policy optimization (scipy, statsmodels, scikit-learn) on KY_2024 ground-truth: nested Fractional Logit / Huber RLM (5-Fold CV R² up to 0.638), 9 non-parametric hypothesis tests, EWM/PCA & K-Means clustering, MILP budget optimization (+29.6% impact at 500B VND vs proportional split), and Monte Carlo sensitivity across 5 DuckDB/PostgreSQL quant marts.
- Built a 4-page Power BI dashboard (100 DAX measures) and a Flask + ECharts local workbench with live MILP policy tuning and SQL-guarded Q&A.

### 3. [Airline Operations Analytics](https://github.com/thanhtam1306/airline-operations-analytics)
Flight delay and operations analysis using US DOT BTS data (3.45M+ flight records).
- Built a data pipeline with Great Expectations checks and dbt models on DuckDB / PostgreSQL / Snowflake.
- Compared 5 ML models (scikit-learn, LightGBM, XGBoost, CatBoost) for delay prediction and built a 4-page Power BI report.

### 4. [Dak Nong Poverty Data Analysis](https://github.com/thanhtam1306/Dak-Nong-Poverty-Data-Analysis)
Analysis of age structure and poor/near-poor household classification in Dak Nong Province from district/commune Excel files.
- Data cleaning, feature engineering, EDA, statistical tests (`scipy`, `statsmodels`), household clustering, XGBoost, and Power BI charts.

---

## Tools I Use

- **SQL & Databases:** PostgreSQL, DuckDB, dbt
- **BI & Visualization:** Power BI, DAX, ECharts, Matplotlib, Seaborn
- **Python:** pandas, numpy, pyarrow, scipy, statsmodels, scikit-learn, xgboost, Flask
- **Others:** Excel, Git/GitHub, Great Expectations
