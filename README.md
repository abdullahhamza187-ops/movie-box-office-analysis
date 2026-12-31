# Movie Box Office Analysis (Python)

## Overview
An exploratory data analysis (EDA) of 7,600+ films using Python, Pandas, Matplotlib, and Seaborn to identify what drives box office gross revenue and studio return on investment (ROI).

## Tools & Libraries
* **Python** (Jupyter Notebook / VS Code)
* **Pandas & NumPy** – Data cleaning, regex extraction, ROI calculation, and correlation analysis
* **Matplotlib & Seaborn** – Regression scatter plots and correlation heatmaps

## Data Cleaning & Limitations
* **Missing budgets:** About **28%** of records (`[missing_budget]` of `[total_films]` films) are missing `budget` data. Rather than dropping those films or imputing synthetic budgets, `NaN` values were preserved so each metric uses all valid records available:
  * **Budget vs. Gross correlation:** `n = [n_budget_gross]` films
  * **Votes vs. Gross correlation:** `n = [n_votes_gross]` films
  * **Studio ROI comparison (10+ films with valid budget & gross):** `n = [n_budget_gross]` films
  * **Country Gross comparison (10+ films):** `n = [n_gross]` films
* **Release years:** Extracted accurate release years from `released` strings and filled 2 missing values using the `year` column.
* **Small-sample bias:** Studio and country tables are filtered to groups with at least **10 films** (`film_count >= 10`).

## Key Findings
* **Budget vs. Gross ($r = 0.74$, $n = [n_budget_gross]$):** Production budget has the strongest positive correlation with gross revenue.
* **Votes vs. Gross ($r = 0.63$, $n = [n_votes_gross]$):** Audience vote count is the second strongest predictor of gross earnings.
* **Studio Returns (ROI, 10+ films):** Ranking by median ROI rather than raw gross highlights studios that generate stronger returns relative to budget—led by **[Top Studio 1] (`[X]%` median ROI, `[N]` films)** and **[Top Studio 2] (`[X]%` median ROI, `[N]` films)**.
* **Top Countries (10+ films):** **[Top Country 1]** (`[N]` films) and **[Top Country 2]** (`[N]` films) lead in average gross revenue.
