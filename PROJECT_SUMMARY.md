# Corporate AI Adoption Trends (2015–2035) — Project Summary

## Objective
Analyze 200,000 company-year records to understand how AI adoption has evolved over time, and whether it varies meaningfully by industry or country.

## Process
1. **Loaded & profiled** the dataset (200,000 rows × 13 columns) using Pandas and a Pandas Profiling report to get an initial data quality baseline.
2. **Cleaned & pre-processed**: confirmed zero missing values and zero full-row duplicates; converted `industry`/`country` to category dtype; engineered three new columns — `roi_ratio`, `adoption_tier`, and `time_period` (Historical vs Projected, split at 2026).
3. **Investigated `company_id`** and found it repeats ~25x per value but does **not** consistently map to one company — the same ID appears with different industries/countries, including within the same year. Treated as a synthetic-data limitation, not an error to fix.
4. **Explored the data** across univariate, bivariate, and multivariate angles — value counts, correlations, groupby comparisons, and pivot tables.
5. **Visualized findings** with 12 charts across Matplotlib, Seaborn, and Plotly — bar, pie, histograms, box plot, line/multi-line trends, correlation heatmap, pivot heatmap, scatter, subplot grid, and an interactive line chart.

## Key Insights
1. **Time is the dominant driver of adoption**, not industry — average adoption level roughly doubles from Historical years (~0.37) to Projected years (~0.73), and this pattern holds consistently across every industry.
2. **Industry differences are small** — average adoption clusters tightly between 0.52–0.53 across all 10 industries; sector alone explains little of the variance in this dataset.
3. **Investment doesn't guarantee returns** — `ai_investment_usd` correlates with `revenue_impact` at only 0.67, and the engineered `roi_ratio` ranges from -1.84 to +8.99 with strong right-skew, meaning a small number of companies see outsized returns while many see modest or negative impact.
4. **Several metrics move together almost identically** — `automation_rate`, `productivity_gain`, `ai_maturity_score`, and `deployment_count` all correlate 0.90+ with `ai_adoption_level`, confirming the multicollinearity flagged in the initial profiling report.
5. **`company_id` is not a reliable entity key** — a data quality finding independent of the profiling report's automated checks, made by manually inspecting repeated IDs.

## Conclusion
The dataset is best understood as a **synthetic company-year panel** where adoption growth is driven primarily by simulated time progression rather than sector-specific behavior. Recommended next step for further analysis: model `roi_ratio` against `ai_maturity_score` and `employee_ai_training_hours` specifically, since these are less collinear with the main adoption cluster and may better isolate what actually drives strong ROI outcomes.
