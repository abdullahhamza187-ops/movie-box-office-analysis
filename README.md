# Movie Industry Correlation Analysis (Python)

## Overview
An exploratory data analysis (EDA) project analyzing 7,600+ films to determine which factors—such as production budget, audience votes, and studio—have the strongest relationship with gross box office revenue.

## Tools & Libraries
* **Python** (Jupyter Notebook / VS Code)
* **Pandas & NumPy** – Data cleaning, regex extraction, and correlation modeling
* **Matplotlib & Seaborn** – Scatter plots, regression lines, and correlation heatmaps

## Data Cleaning & Preparation
* Audited missing values across all columns; retained `NaN` values in `budget` to avoid skewing statistical correlations, and patched missing release years using the `year` column.
* Extracted accurate release years from text strings in the `released` column using regex (`yearcorrect`).
* Verified data integrity by checking for exact duplicates as well as same-title/same-year entries across differing studio names.
* Converted data types (`Int64`) for clean numerical processing without dropping valid records.

## Key Findings
* **Budget vs. Gross ($r = 0.74$):** Production budget has the strongest positive correlation with box office revenue.
* **Votes vs. Gross ($r = 0.63$):** Audience engagement (IMDb vote count) shows the second strongest correlation with gross earnings.
* **Studio / Company:** Showed low direct correlation in the numerized matrix, indicating that budget scale and audience reach outweigh studio label alone.
