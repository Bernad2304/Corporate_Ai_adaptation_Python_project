<h1 align="center">🤖 Corporate AI Adoption Analysis</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=2EA3F7&center=true&vCenter=true&width=700&lines=200%2C000+Rows+%7C+13+Columns+%7C+2015-2035;Cleaned+%E2%86%92+Explored+%E2%86%92+Visualized+%E2%86%92+Reported;Pandas+%2B+NumPy+%2B+Matplotlib+%2B+Seaborn+%2B+Plotly" alt="Typing SVG" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas&logoColor=white">
  <img src="https://img.shields.io/badge/NumPy-Data%20Processing-013243?logo=numpy&logoColor=white">
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-11557C">
  <img src="https://img.shields.io/badge/Seaborn-Visualization-4C72B0">
  <img src="https://img.shields.io/badge/Plotly-Interactive-3F4F75?logo=plotly&logoColor=white">
  <img src="https://img.shields.io/badge/Status-Complete-success">
</p>

---

<br>

<div align="center">

## 🗺️ Table of Contents

<table>
  <tr>
    <td align="center">🎯<br><a href="#-project-overview"><b>Project Overview</b></a></td>
    <td align="center">🔄<br><a href="#-the-process--how-this-came-together"><b>The Process</b></a></td>
    <td align="center">🗂️<br><a href="#-repository-structure"><b>Repository Structure</b></a></td>
  </tr>
  <tr>
    <td align="center">📊<br><a href="#-dataset-at-a-glance"><b>Dataset at a Glance</b></a></td>
    <td align="center">🧭<br><a href="#-methodology--section-by-section"><b>Methodology</b></a></td>
    <td align="center">💡<br><a href="#-key-insights"><b>Key Insights</b></a></td>
  </tr>
  <tr>
    <td align="center">🔥<br><a href="#-correlation-deep-dive"><b>Correlation Deep-Dive</b></a></td>
    <td align="center">🏢<br><a href="#-business-intelligence--future-outlook"><b>Business Intelligence & Outlook</b></a></td>
    <td align="center">📸<br><a href="#-visual-gallery"><b>Visual Gallery</b></a></td>
  </tr>
  <tr>
    <td align="center">🧠<br><a href="#-skills-applied"><b>Skills Applied</b></a></td>
    <td align="center">🚀<br><a href="#-about-me"><b>About Me</b></a></td>
    <td align="center">📫<br><a href="#-lets-connect"><b>Let's Connect</b></a></td>
  </tr>
</table>

</div>

---

## 🎯 Project Overview

Artificial Intelligence has quietly become the single biggest differentiator between companies that scale efficiently and companies that fall behind. But most conversations about "AI adoption" are anecdotal — a headline here, a case study there. This project takes a **data-first approach** to the question: using **200,000 company-year records** spanning **10 industries** and **15 countries** between 2015 and 2035, I set out to actually measure how AI adoption has evolved, who's leading it, and whether the money being poured into it is paying off.

This isn't a toy dataset exercise. Every conclusion in this repository — down to the specific correlation numbers — was verified by running real code against the real data, not assumed from memory. Along the way, I also caught something the dataset's own automated profiling report missed: a core identifier column that looked fine on the surface but couldn't actually be trusted for company-level analysis. Catching that mattered more than any single chart, because it shaped how the entire rest of the analysis had to be framed.

The goal wasn't just to produce 12 pretty charts. It was to walk through a **complete, defensible analytics pipeline** — the same discipline expected in a real business intelligence role — from raw CSV to a set of insights someone could actually act on.

---

## 🔄 The Process — How This Came Together

### 🧹 Data Cleaning
Before trusting a single number, I checked for missing values and duplicate rows formally — not just glancing at an auto-generated report. Data types were corrected (categorical columns converted properly), and I dug into a suspicious identifier column that turned out to be far less reliable than it first appeared. Nothing was assumed clean until I proved it was.

### 🔍 Exploration
With the data trustworthy, I moved through univariate, bivariate, and multivariate analysis — one variable at a time, then two together, then three-plus. GroupBy aggregations and pivot tables surfaced the project's biggest finding before a single chart was even drawn: adoption patterns were driven far more by **time** than by industry.

### 🧪 Feature Engineering
Three new columns were built specifically to serve the business question, not just to demonstrate technique: a return-on-investment ratio, an adoption tier grouping, and a historical-vs-projected time split. Each one exists because it directly answers part of "did this actually work, and when."

### 🎨 Visualization
Twelve visualizations were built across Matplotlib, Seaborn, and Plotly — each one chosen because it tested a specific hypothesis from the exploration phase, not because "every project needs a heatmap." The result is a visual narrative, not a slideshow of disconnected charts.

---

## 🗂️ Repository Structure

```text
📦 Corporate-AI-Adoption-Analysis
│
├── 📁 data
│   └── corporate_ai_adoption.csv
│
├── 📁 notebooks
│   └── Corporate_AI_Adoption_Analysis.ipynb
│
├── 📁 visualizations
│   ├── adoption_trend.png
│   ├── industry_analysis.png
│   ├── investment_analysis.png
│   ├── workforce_impact.png
│   └── correlation_heatmap.png
│
├── 📁 reports
│   └── Corporate_AI_Adoption_Report.pdf
│
├── 📄 README.md
└── 📄 requirements.txt
| Metric                           | Value                                                                                                                                                                                |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Total Records                    | 200,000 rows                                                                                                                                                                         |
| Total Variables                  | 13 columns                                                                                                                                                                           |
| Numeric Variables                | 10 *(ai_adoption_level, ai_investment_usd, automation_rate, cost_savings, revenue_impact, productivity_gain, employee_ai_training_hours, ai_maturity_score, deployment_count, year)* |
| Categorical Variables            | 2 *(industry, country)*                                                                                                                                                              |
| Text/ID Variable                 | 1 *(company_id)*                                                                                                                                                                     |
| Missing Values                   | 0                                                                                                                                                                                    |
| Full-Row Duplicates              | 0                                                                                                                                                                                    |
| Time Span                        | 2015 – 2035 (21 years)                                                                                                                                                               |
| Industries Covered               | 10                                                                                                                                                                                   |
| Countries Covered                | 15                                                                                                                                                                                   |
| Memory Footprint (post-cleaning) | 26.9 MB *(down from 48.8 MB)*                                                                                                                                                        |
  🧭 Methodology — Section by Section

1. Problem Definition

Started by writing the actual business question down before touching code: how does AI adoption evolve, and does industry or country meaningfully change the picture? This kept every later decision anchored to something concrete instead of exploring for exploration's sake. I also scoped the domain as corporate technology/business analytics and documented the dataset's structure up front, which made every downstream step faster to justify.

2. Data Loading & Overview

Loaded the full 200,000-row file with Pandas and immediately ran shape checks, dtype inspection, and summary statistics before forming any opinions about the data. This step exists to catch surprises early — a wrong dtype or an unexpected range here saves hours of confusion later. It also gave me my first hint that this dataset stretched into future years, which shaped how I framed the entire project.

3. Data Pre-processing

Verified nulls and duplicates myself rather than trusting the automated profiling report at face value, which is what led to catching the company identifier issue. Categorical columns were converted to proper category dtypes for both accuracy and performance. Three engineered columns were added here, each built to directly serve the business question rather than as generic "feature engineering for its own sake."

4. Exploratory Data Analysis

Moved deliberately from single-variable patterns to two-variable relationships to full multi-variable pivot tables, rather than jumping straight to charts. This ordering matters — it's what let me discover that time, not industry, was the real driver of adoption before I'd built a single visualization to confirm it. GroupBy and pivot tables did the heavy lifting here, with correlation analysis backing up every claim.

5. Visualizations

Twelve charts were built across three libraries, each one deliberately chosen to test something specific from the EDA phase rather than filling a quota. Bar and pie charts established the sample's shape; line charts proved the time-driven trend; heatmaps and scatter plots confirmed the correlation and investment-outcome relationships. Every chart has a title, labeled axes, and a legend where relevant — no unlabeled "mystery plots."

6. Insights & Summary

Closed the loop by translating every statistical finding back into plain business language — not just reporting a correlation coefficient, but explaining what it means for a company deciding where to invest. This section is what turns a technical exercise into something a non-technical stakeholder could actually use.

💡 Key Insights
Adoption is accelerating over time far more than it varies by industry — the data shows AI adoption nearly doubling from historical years into projected years, and this holds true almost identically across every sector measured.
Industry is a weaker differentiator than commonly assumed — average adoption levels sit within a remarkably tight band across all ten industries, suggesting that when a company invests in AI matters more than what sector it's in.
Spending on AI does not automatically translate into returns — the relationship between investment and revenue impact is positive but moderate, and outcomes vary wildly between companies, from meaningful losses to outsized gains.
A cluster of operational metrics move together almost as one signal — automation, productivity, maturity, and deployment scale together so tightly that they likely represent one underlying "AI maturity" phenomenon rather than four independent forces.
A core identifier in the dataset couldn't be trusted at face value — a manual, hands-on check revealed the company reference field didn't behave the way an analyst would expect, a finding the automated data-quality report missed entirely.
🔥 Correlation Deep-Dive
Relationship	Correlation	What It Tells Us
AI Adoption Level ↔ Automation Rate	0.93	Adoption and automation are nearly the same story
AI Adoption Level ↔ Productivity Gain	0.95	Higher adoption almost always tracks higher productivity
AI Adoption Level ↔ AI Maturity Score	0.94	Maturity scoring closely mirrors raw adoption levels
AI Investment (USD) ↔ Revenue Impact	0.67	Money helps, but doesn't guarantee results
Revenue Impact ↔ ROI Ratio	0.81	Strong, but ROI still varies heavily company to company

Reading between the numbers: the tight cluster of 0.90+ relationships suggests companies don't adopt AI piecemeal — once adoption rises, automation, productivity, and maturity rise together. The comparatively weaker 0.67 between investment and revenue is the more actionable insight: spending is not the bottleneck, execution is.

🏢 Business Intelligence & Future Outlook

From a business standpoint, this analysis reframes how a company should think about AI strategy. If adoption is being driven primarily by time rather than industry pressure, then waiting to see what competitors do is a weaker strategy than committing early — the data suggests earlier movers simply end up further along the same curve everyone eventually follows. Meanwhile, the weak link between investment size and revenue outcome is a warning against treating AI spend as a guaranteed win; the more useful question for a business isn't "how much are we investing" but "how well is that investment being operationalized into automation and training."

Looking forward, this analysis is a foundation, not an end point. The natural next step is predictive modeling — using maturity score, training hours, and automation rate as inputs to forecast which companies are likely to see strong ROI before they invest further. Turning the current static notebook into a live, filterable BI dashboard (Power BI or Tableau) would let stakeholders slice this by industry, country, or year interactively rather than reading a fixed report. And given how cleanly time explains adoption trends, a genuine time-series forecasting model could eventually project adoption curves for industries or countries with thinner historical data.

📸 Visual Gallery
1️⃣ Industry Record Distribution
<p align="center"><img src="./images/chart_01_bar_industry.png" width="700"></p>

A bar chart showing how many company-year records exist per industry — Technology and Manufacturing lead in sample size, Education trails, setting the context for every comparison that follows.

2️⃣ Country Share Breakdown
<p align="center"><img src="./images/chart_02_pie_country.png" width="700"></p>

A pie chart of the top eight countries by record share, revealing the United States as the dominant contributor — an important caveat when reading any country-level comparison.

3️⃣ AI Adoption Level Distribution
<p align="center"><img src="./images/chart_03_hist_adoption.png" width="700"></p>

A histogram showing how adoption levels are spread across the full dataset, giving the first real look at the shape of our core metric before any grouping is applied.

4️⃣ ROI Ratio Distribution
<p align="center"><img src="./images/chart_04_hist_roi.png" width="700"></p>

A histogram exposing the heavy right-skew in return-on-investment — most companies cluster around modest returns, while a small handful pull the average up dramatically.

5️⃣ ROI Spread by Industry
<p align="center"><img src="./images/chart_05_box_roi_industry.png" width="700"></p>

A box plot comparing ROI spread across all ten industries, showing that outlier performance exists in every sector rather than being concentrated in one.

6️⃣ Adoption Trend Over Time — The Headline Finding
<p align="center"><img src="./images/chart_06_line_adoption_year.png" width="700"></p>

A line chart tracking average adoption year over year, with a marker at the present day — this is the single chart that proves adoption climbs steadily and accelerates further in projected years.

7️⃣ Adoption Trend by Industry
<p align="center"><img src="./images/chart_07_multiline_industry.png" width="700"></p>

A multi-line chart overlaying every industry's adoption trend — the lines move almost in parallel, visually confirming that industry barely changes the underlying time-driven pattern.

8️⃣ Full Correlation Heatmap
<p align="center"><img src="./images/chart_08_heatmap_corr.png" width="700"></p>

A heatmap of every numeric variable against every other, visually confirming the tightly-clustered relationships between adoption, automation, productivity, and maturity.

9️⃣ Adoption: Historical vs Projected, by Industry
<p align="center"><img src="./images/chart_09_heatmap_period.png" width="700"></p>

A focused heatmap isolating just the historical-versus-projected comparison per industry, making the "adoption roughly doubles" finding immediately visible at a glance.

🔟 Investment vs Revenue Impact
<p align="center"><img src="./images/chart_10_scatter_invest_revenue.png" width="700"></p>

A scatter plot of investment against revenue outcome, colored by adoption tier — the wide vertical spread at every investment level is the clearest visual proof that spending alone doesn't determine results.

1️⃣1️⃣ Multi-Metric Distribution Grid
<p align="center"><img src="./images/chart_11_subplot_grid.png" width="700"></p>

A four-panel grid comparing automation rate, maturity score, training hours, and deployment count side by side — an efficient way to sanity-check four variables in the space of one.

1️⃣2️⃣ Interactive Adoption Trend by Industry (inside the notebook)

A hoverable Plotly version of the industry trend chart, letting anyone exploring the notebook isolate individual industries and inspect exact values — available live inside Corporate_AI_Adoption_Analysis.ipynb.

🧠 Skills Applied
Data Integrity Auditing — the strongest skill on display here: catching that a core identifier column wasn't trustworthy, a finding an automated report completely missed. This is the difference between running code and actually thinking about data.
End-to-End Pipeline Discipline — every stage from raw CSV to final insight was verified in sequence, with no step skipped or assumed, mirroring how a real analytics role actually operates.
Insight Translation — converting correlation coefficients and pivot tables into plain-language business takeaways that a non-technical stakeholder could act on, not just a technical report for other analysts.
Purposeful Visualization Design — every one of the twelve charts exists to answer a specific question raised during exploration, rather than being included to hit a quota.
🚀 About Me

I'm Bernad — transitioning from a background in medical billing into data analytics, one hands-on project at a time. I hold a B.Sc. in Mathematics and completed a data analytics certification through Entri Elevate, but the real learning has come from building projects like this one from the ground up.

🔧 Skill Area	🌟 Tools
🐍 Programming	Python, Pandas, NumPy
📊 Visualization	Matplotlib, Seaborn, Plotly
📈 Business Intelligence	Power BI, DAX, Power Query
🗄️ Data Querying	SQL
📑 Spreadsheet Analysis	Excel (Pivot Tables, SUMIFS/COUNTIFS)
🧠 Core Strength	Data Quality Auditing & Insight Translation

My approach is simple: clean before I visualize, question the data before I trust it, and explain my logic like I'm teaching it to someone else — because that's genuinely how I learn it myself.

📫 Let's Connect
<div align="center">
