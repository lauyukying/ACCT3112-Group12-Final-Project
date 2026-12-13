# Director Tenure and Board Turnover

## Associations with Subsequent Accruals and Stock Returns

**Course:** ACCT3112 Accounting Data Management and Analytics  
**Group:** Group 12  
**Authors:** Lau Yuk Ying and Chiu Yan Tung

## Overview

This project is a panel study of U.S. listed companies from 2007 to 2024. It uses ISS director data, Compustat financial data, and CRSP stock returns to examine whether average director tenure and annual board turnover are associated with next-year accruals and next-year stock returns.

The analysis was conducted in R and R Markdown.

## Main findings

- Longer average director tenure is associated with higher (less negative) next-year accruals, significant at the 1% level.
- The association between average director tenure and next-year stock returns is weak, significant only at the 10% level.
- Board turnover is not associated with either next-year accruals or next-year stock returns.
- These results show associations, not causation.

## Repository contents

- `Project_Group12.pdf` — the completed project report. Code is not shown in the PDF because the R Markdown document sets `echo = FALSE`.
- `Project_Group12.Rmd` — the R Markdown source file containing the report text and the full R code used for data preparation, descriptive statistics, regressions, graphs, and robustness checks.

## Data

The raw data files are not included in this repository because ISS, Compustat, and CRSP data are subject to database access and licensing restrictions.

To reproduce the analysis, users with the appropriate data access need to place the following files in the same directory as `Project_Group12.Rmd`:

- `iss_directors.csv`
- `compustat_full.csv`
- `crsp.csv`

## R packages

The R Markdown file uses the following packages:

- `tidyverse`
- `lubridate`
- `knitr`
- `broom`
- `stargazer`

Rendering the PDF also requires an R Markdown/Pandoc setup with LaTeX support.
