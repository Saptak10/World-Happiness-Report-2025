# World Happiness Report 2025 – Visualization Project

## Overview

This project analyzes the **World Happiness Report 2025** dataset to explore how national happiness relates to economic and social factors.[file:41][web:55] The focus is on producing clear, well-explained visualizations that satisfy the requirements of a university visualization “master task”.[file:1]

The analysis is implemented in Python using a Jupyter Notebook and standard data science libraries.

---

## Dataset

- **Name:** World Happiness Report 2025 (country–year panel data)[file:41][web:36]  
- **Source:** World Happiness Report (official data, provided here as a CSV covering multiple years).[file:41][web:27]  
- **Granularity:** Country × Year  

**Key variables used:**

- `Country name` – country identifier[file:41]  
- `year` – survey year[file:41]  
- `Life Ladder` – happiness score on a 0–10 scale (subjective life evaluation)[file:41][web:55]  
- `Log GDP per capita` – log of GDP per capita (purchasing power adjusted)[file:41][web:14]  
- `Social support` – perceived availability of social support[file:41][web:6]  
- `Healthy life expectancy at birth` – health-related life expectancy in years[file:41][web:14]  

In the notebook, these columns are renamed to more convenient names such as:

- `country` (from `Country name`)  
- `happiness` (from `Life Ladder`)  
- `log_gdp` (from `Log GDP per capita`)  
- `social_support` (from `Social support`)  
- `life_expectancy` (from `Healthy life expectancy at birth`)  

---

## Project Goals

The project addresses two analytical questions, each supported by visualizations and interpretation:

1. **Q1 – Wealth vs Happiness**  
   *How strongly is a country’s happiness score associated with its logged GDP per capita, and which countries deviate most from this trend?*[web:42][web:48]  

2. **Q2 – Social Support vs Happiness**  
   *Do countries with higher social support tend to be happier, and is this pattern similar across countries and years?*[web:42][web:44]  

These questions are designed to be non‑trivial and analytical, going beyond simple minima, maxima, or averages, as required by the master task description.[file:1]

---

## Methods and Visualizations

### Tools and Libraries

The project is implemented in a Jupyter Notebook using:

- **Python 3**  
- **pandas** – data loading, cleaning, and transformation  
- **matplotlib** and **seaborn** – data visualization  
- **NumPy** – basic numerical operations and simple regression

These tools are standard for exploratory data analysis and are suitable for a visualization-focused academic project.[web:42]

### Data Preparation

Main preparation steps in the notebook:

1. Load `World-happiness-report-2025.csv` with the correct encoding.[file:41]  
2. Rename key columns (`Life Ladder` → `happiness`, `Log GDP per capita` → `log_gdp`, etc.).[file:41]  
3. Drop rows with missing values in the main variables (`happiness`, `log_gdp`, `social_support`).[file:41]  

This yields a clean subset of the data ready for plotting and quantitative analysis.

### Visualizations for Q1 – Wealth vs Happiness

**Goal:** Understand the relationship between economic output and happiness, and detect outliers.

- **Scatter plot:**  
  - X-axis: `log_gdp`  
  - Y-axis: `happiness`  
  - Shows the global pattern of how income relates to life evaluation.[web:42][web:48]  

- **Correlation analysis:**  
  - Pearson correlation between `log_gdp` and `happiness` to quantify the strength of association.[web:42][web:46]  

- **Outlier analysis:**  
  - Fit a simple linear relationship between `happiness` and `log_gdp`.  
  - Compute residuals (actual minus predicted happiness) to identify:
    - Countries happier than their GDP predicts (positive residuals).  
    - Countries less happy than their GDP predicts (negative residuals).[web:42][web:48][web:52]  
  - Highlight selected outliers directly on a scatter plot.

This supports a nuanced answer: income is strongly linked to happiness, but some countries significantly overperform or underperform relative to their economic output.

### Visualizations for Q2 – Social Support vs Happiness

**Goal:** Show how social support relates to happiness across countries.

- **Scatter plot:**  
  - X-axis: `social_support`  
  - Y-axis: `happiness`  
  - Displays how perceived social support is associated with life evaluation.[web:42][web:44]  

- **Correlation analysis:**  
  - Pearson correlation between `social_support` and `happiness`.[web:42][web:6]  

- **Boxplot by social support group:**  
  - Split countries into “High social support” and “Low social support” groups based on the median value.  
  - Compare happiness distributions for the two groups using a boxplot, showing differences in typical (median) happiness levels.[web:42][web:44]  

These results illustrate that social factors, particularly social support, play an important role in explaining national happiness, consistent with the modeling used in the World Happiness Report.[web:6][web:14]

---

## Project Structure

A typical file structure for this project:

```text
.
├── World-happiness-report-2025.csv     # Raw dataset
├── world_happiness_master_task.ipynb   # Main analysis notebook
├── figures/                            # (Optional) Exported plots for slides
└── README.md                           # Project documentation
