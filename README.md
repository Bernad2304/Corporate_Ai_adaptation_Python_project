<div align="center">

# 🤖 Corporate AI Adoption Analysis
### A Full Python Data Analytics Project — 2015 to 2035, 200,000 Rows, Zero Shortcuts

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=2EA3F7&center=true&vCenter=true&width=700&lines=200%2C000+Rows+%7C+13+Columns+%7C+2015-2035;Raw+Data+%E2%86%92+Cleaned+%E2%86%92+Explored+%E2%86%92+Visualized;Pandas+%2B+NumPy+%2B+Matplotlib+%2B+Seaborn+%2B+Plotly;Caught+a+Data+Flaw+No+Auto-Report+Found" alt="Typing SVG" />

<img src="https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white">
<img src="https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas&logoColor=white">
<img src="https://img.shields.io/badge/NumPy-Vectorized%20Math-013243?logo=numpy&logoColor=white">
<img src="https://img.shields.io/badge/Matplotlib-Plotting-11557c">
<img src="https://img.shields.io/badge/Seaborn-Statistical%20Viz-4C72B0">
<img src="https://img.shields.io/badge/Plotly-Interactive-3F4F75?logo=plotly&logoColor=white">
<img src="https://img.shields.io/badge/Status-Complete-success">
<img src="https://komarev.com/ghpvc/?username=Bernad2304&label=Repo%20Views&color=blueviolet&style=flat">

</div>

---

## 📖 Table of Contents
- [Project Overview](#-project-overview)
- [The Journey — From Scratch to Finish](#-the-journey--from-scratch-to-finish)
- [Repository Structure](#-repository-structure)
- [Dataset at a Glance](#-dataset-at-a-glance)
- [Methodology — Section by Section](#-methodology--section-by-section)
- [Key Insights](#-key-insights--in-one-line-each)
- [Correlation Snapshot](#-correlation-snapshot)
- [Visual Gallery](#-visual-gallery)
- [Skills Applied](#-skills-applied)
- [Skills Sharpened](#-skills-sharpened-along-the-way)
- [How to Run This Yourself](#-how-to-run-this-yourself)
- [About Me](#-about-me)

---

## 🎯 Project Overview
This project analyzes **200,000 company-year records** spanning **10 industries** and **15 countries** to answer one core question:

> **How has corporate AI adoption evolved over time — and does it actually differ by industry or country?**

Every step, from the first `.info()` call to the final chart, was run against the **real dataset** — not assumptions, not "typical" values. Along the way, I caught a data-integrity issue the automated profiling tool missed entirely.

---

## 🛠 The Journey — From Scratch to Finish
Nothing here was copy-pasted blind — every output was run, checked, and explained before moving to the next step.

---

## 🗂 Repository Structure
---

## 📊 Dataset at a Glance

| Metric | Value |
|---|---|
| Rows | 200,000 |
| Columns | 13 (10 numeric, 2 categorical, 1 text) |
| Missing values | 0 |
| Full-row duplicates | 0 |
| Year range | 2015 – 2035 |
| Industries | 10 |
| Countries | 15 |
| Memory (after cleaning) | 26.9 MB *(down from 48.8 MB)* |

---

## 🧭 Methodology — Section by Section

<details>
<summary><b>1. Problem Definition</b></summary>
Defined the core question, scoped the domain (Corporate Tech/Business Analytics), and documented dataset structure before writing a single line of cleaning code.
</details>

<details>
<summary><b>2. Data Loading & Overview</b></summary>
Loaded via Pandas, inspected shape, dtypes, <code>head()</code>, <code>info()</code>, and <code>describe()</code> to form initial hypotheses.
</details>

<details>
<summary><b>3. Data Pre-processing</b></summary>
Verified nulls and duplicates formally rather than trusting the profiling report blindly. Converted categorical columns to <code>category</code> dtype. Engineered <code>roi_ratio</code>, <code>adoption_tier</code>, and <code>time_period</code> — each tied directly to the project's core question.
</details>

<details>
<summary><b>4. Exploratory Data Analysis</b></summary>
Univariate distributions, bivariate correlations, and multivariate pivot tables (industry × time period) — surfacing the "time beats industry" finding before a single chart was drawn.
</details>

<details>
<summary><b>5. Visualizations (12 total)</b></summary>
Bar, pie, histograms, box plot, line & multi-line trends, two heatmaps, scatter plot, a 2×2 subplot grid, and one interactive Plotly chart — each chosen to test a specific finding, not for decoration.
</details>

<details>
<summary><b>6. Insights & Summary</b></summary>
Five insights, written in plain language, backed by the exact numbers that produced them — see <a href="./PROJECT_SUMMARY.md">PROJECT_SUMMARY.md</a>.
</details>

---

## 💡 Key Insights — In One Line Each
- ⏳ **Time beats industry** — adoption nearly *doubles* from historical (~0.37) to projected years (~0.73), across every sector
- 🏭 **Industries barely differ** — average adoption sits tightly between 0.52–0.53 across all 10 sectors
- 💸 **Investment ≠ guaranteed ROI** — correlation of only 0.67 with revenue impact; ROI ratio ranges -1.84x to +8.99x, heavily right-skewed
- 🔗 **Metrics move in lockstep** — automation rate, productivity gain, maturity score & deployment count all correlate 0.90+ with adoption level
- 🕵️ **Hidden data flaw found** — `company_id` repeats ~25x per value but isn't a real company key; caught by manual inspection, not the automated report

---

## 🔥 Correlation Snapshot

| Variable Pair | Correlation |
|---|---|
| `ai_adoption_level` ↔ `automation_rate` | 0.93 |
| `ai_adoption_level` ↔ `productivity_gain` | 0.95 |
| `ai_adoption_level` ↔ `ai_maturity_score` | 0.94 |
| `ai_investment_usd` ↔ `revenue_impact` | 0.67 |
| `revenue_impact` ↔ `roi_ratio` | 0.81 |

---

## 📸 Visual Gallery

<p align="center">
  <img src="./images/chart_06_line_adoption_year.png" width="420">
  <img src="./images/chart_08_heatmap_corr.png" width="420">
</p>
<p align="center">
  <img src="./images/chart_07_multiline_industry.png" width="420">
  <img src="./images/chart_10_scatter_invest_revenue.png" width="420">
</p>
<p align="center">
  <img src="./images/chart_05_box_roi_industry.png" width="420">
  <img src="./images/chart_11_subplot_grid.png" width="420">
</p>

*(Full set of 11 static charts inside [`/images`](./images) — the 12th, an interactive Plotly chart, lives inside the notebook itself)*

---

## 🧠 Skills Applied
`Data Cleaning` &nbsp;`Feature Engineering` &nbsp;`EDA` &nbsp;`Correlation Analysis` &nbsp;`Pivot Tables` &nbsp;`GroupBy Aggregation` &nbsp;`Data Visualization` &nbsp;`Statistical Reasoning` &nbsp;`Data Quality Auditing` &nbsp;`Notebook Documentation`

## 📚 Skills Sharpened Along the Way
- Writing **vectorized Pandas/NumPy** logic instead of manual loops
- Layering **Seaborn on top of Matplotlib** for cleaner statistical charts with less code
- Building **interactive Plotly** visuals for deeper, hoverable exploration
- Spotting **synthetic-data red flags** (future years, unreliable ID columns) without being told to look
- Structuring a notebook so **markdown explains logic**, not just code comments

---

## ▶️ How to Run This Yourself

```python
import pandas as pd

df = pd.read_csv(
    "https://raw.githubusercontent.com/Bernad2304/Corporate_Ai_adaptation_Python_project/main/corporate_ai_adoption_dataset.csv"
)
print(df.shape)
```

Open `Corporate_AI_Adoption_Analysis.ipynb` in Jupyter or Google Colab and run all cells top to bottom — every output is reproducible from the raw CSV.

---

## 👋 About Me

I'm **Bernad** — transitioning from medical billing into data analytics, one project at a time. B.Sc. Mathematics background, hands-on learner, and someone who'd rather understand *why* a line of code works than just copy-paste it.

**My approach:** clean before I visualize, question the data before I trust it, and explain my logic like I'm teaching it to someone else — because that's genuinely how I learn it myself.

**Where I'm headed:** landing an entry-level Data/BI/Business Analyst role, building a portfolio that shows real judgment, not just tool familiarity.

📫 **Connect:** [GitHub](https://github.com/Bernad2304) · [LinkedIn](https://www.linkedin.com/in/bernad-meckenzi-s)

<div align="center">

⭐ **If this project helped you understand a real EDA workflow, drop a star!**

</div>
