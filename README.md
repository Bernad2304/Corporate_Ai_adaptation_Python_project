<div align="center">

# 🤖 Corporate AI Adoption Analysis
## *Decoding How Businesses Are Adopting AI — 2015 to 2035*

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=2EA3F7&center=true&vCenter=true&width=750&lines=200%2C000+Company-Year+Records+Analyzed;Raw+Data+%E2%86%92+Cleaned+%E2%86%92+Explored+%E2%86%92+Visualized+%E2%86%92+Reported;Built+End-to-End+in+Python+%7C+Pandas+%7C+Seaborn+%7C+Plotly;A+Business+Intelligence+Story%2C+Not+Just+Code" alt="Typing SVG" />

<img src="https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white">
<img src="https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas&logoColor=white">
<img src="https://img.shields.io/badge/NumPy-Vectorized%20Math-013243?logo=numpy&logoColor=white">
<img src="https://img.shields.io/badge/Matplotlib-Plotting-11557c">
<img src="https://img.shields.io/badge/Seaborn-Statistical%20Viz-4C72B0">
<img src="https://img.shields.io/badge/Plotly-Interactive-3F4F75?logo=plotly&logoColor=white">
<img src="https://img.shields.io/badge/Status-Complete-success">
<img src="https://komarev.com/ghpvc/?username=Bernad2304&label=Repo%20Views&color=blueviolet&style=flat">

</div>

<br>

<div align="center">

## 🗺️ Table of Contents

| | | |
|:---:|:---:|:---:|
| 🎯 [Project Overview](#-project-overview) | 🔄 [The Process](#-the-process--how-this-came-together) | 🗂️ [Repository Structure](#-repository-structure) |
| 📊 [Dataset at a Glance](#-dataset-at-a-glance) | 🧭 [Methodology](#-methodology--section-by-section) | 💡 [Key Insights](#-key-insights) |
| 🔥 [Correlation Deep-Dive](#-correlation-deep-dive) | 🏢 [Business Intelligence & Outlook](#-business-intelligence--future-outlook) | 📸 [Visual Gallery](#-visual-gallery) |
| 🧠 [Skills Applied](#-skills-applied) | 🚀 [About Me](#-about-me) | 📫 [Let's Connect](#-lets-connect) |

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
