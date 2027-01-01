
# Bedtime Consistency and Sleep Quality Analysis

## Project Overview

This project investigates whether bedtime consistency is more strongly associated with self-reported sleep quality than average bedtime.

Using sleep diary data from 45 eligible participants, this study combines data cleaning, feature engineering, exploratory data analysis, statistical modeling, and interactive data visualization to examine the relationship between sleep habits and sleep quality.

## Research Question

Is bedtime consistency more strongly associated with sleep quality than average bedtime?

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Tableau
- Jupyter Notebook
- Git and GitHub

## Dataset

The dataset consists of daily sleep diary records containing information about participants' bedtime, sleep quality, caffeine consumption, exercise, screen time, and other daily behaviors.

Participants with at least seven valid bedtime records and seven valid sleep quality records were included in the participant-level analysis.

- Total participants identified: 47
- Participants included in the analysis: 45
- Sleep quality scale: 1–10

## Project Workflow

### 1. Data Cleaning

- Standardized column names and participant identifiers.
- Identified duplicate records and inconsistent dates.
- Handled missing values.
- Standardized sleep quality scores.
- Corrected suspected time-format inconsistencies.
- Converted bedtime records into numeric minutes while accounting for midnight.

### 2. Feature Engineering

Created participant-level features:

| Feature | Description |
|---|---|
| mean_bedtime | Average bedtime |
| bedtime_sd | Within-participant standard deviation of bedtime |
| mean_sleep_quality | Average self-reported sleep quality |
| n_bedtime_records | Number of valid bedtime records |
| n_sleep_quality_records | Number of valid sleep quality records |

A lower bedtime standard deviation represents greater bedtime consistency.

### 3. Exploratory Data Analysis

- Examined distributions of bedtime and sleep quality.
- Visualized relationships between bedtime characteristics and sleep quality.
- Calculated correlations.
- Identified potentially influential observations.

### 4. Statistical Analysis

- Pearson correlation analysis
- Spearman correlation analysis
- Multiple linear regression
- Standardized regression coefficients
- Bootstrap confidence intervals
- Regression diagnostics
- HC3 heteroskedasticity-robust standard errors
- Sensitivity analysis

## Statistical Results

### Correlation Analysis

| Variable | Pearson r | P-value | Spearman rho | P-value |
|---|---:|---:|---:|---:|
| Mean Bedtime | -0.1042 | 0.4960 | -0.1837 | 0.2270 |
| Bedtime Variability | -0.1747 | 0.2510 | -0.2335 | 0.1227 |

Bedtime variability showed a stronger negative correlation with sleep quality than mean bedtime in the observed sample. However, neither correlation was statistically significant.

### Multiple Linear Regression

| Variable | Coefficient | P-value |
|---|---:|---:|
| Mean Bedtime | -0.0010 | 0.7736 |
| Bedtime Variability | -0.0062 | 0.3383 |

- R-squared: 0.0325
- Adjusted R-squared: -0.0136
- Overall model p-value: 0.5001

The regression model did not provide sufficient evidence of a statistically significant association between either predictor and sleep quality.

### Sensitivity Analysis

Participant 46 was identified as a highly influential observation using Cook's distance.

| Metric | All Participants | Excluding Participant 46 |
|---|---:|---:|
| Sample Size | 45 | 44 |
| Mean Bedtime Correlation | -0.104 | -0.136 |
| Bedtime Variability Correlation | -0.175 | -0.377 |
| Regression R-squared | 0.0325 | 0.1449 |
| Bedtime Variability OLS P-value | 0.3383 | 0.0181 |
| Bedtime Variability HC3 P-value | 0.728 | 0.123 |

Excluding Participant 46 strengthened the observed association. However, the result was not statistically significant using HC3 robust standard errors.

The bootstrap confidence interval for the difference in absolute correlations also included zero.

These results highlight the sensitivity of the findings to influential observations and statistical assumptions.

## Interactive Tableau Dashboard

The interactive dashboard presents:

- Participant-level summary metrics
- Bedtime variability versus sleep quality
- Mean bedtime versus sleep quality
- Distributions of bedtime variability and sleep quality
- Interactive filtering for sensitivity analysis

[View Interactive Tableau Dashboard](https://public.tableau.com/app/profile/hyeonjae.park/viz/BedtimeConsistencySleepQualityAnalysis/SleepQualityAnalysisDashboard)

![Sleep Quality Analysis Dashboard](visualizations/dashboard.png)

## Key Findings

- Bedtime variability showed a stronger negative association with sleep quality than average bedtime in the observed sample.
- Neither variable demonstrated a statistically significant association in the full-sample analysis.
- The results were sensitive to an influential participant.
- There was insufficient statistical evidence to conclude that bedtime consistency was more strongly associated with sleep quality than average bedtime.

## Limitations

- Small participant-level sample size.
- Self-reported sleep diary data.
- Unequal numbers of observations across participants.
- Uncertainty in some time-format corrections and sleep quality score conversions.
- Potential unmeasured confounding variables.
- Sensitivity to influential observations.

The observational nature of this study does not support causal conclusions.

## Repository Structure

```text
Bedtime-Consistency-and-Sleep-Quality-Analysis/
├── data/
├── tableau/
│   └── sleep_quality_dashboard.twbx
├── visualizations/
│   └── dashboard.png
├── 01_data_cleaning.ipynb
├── 02_feature_engineering.ipynb
├── 03_exploratory_data_analysis.ipynb
├── 04_statistical_analysis.ipynb
└── README.md
```

## Author

**Hyeonjae Park**

Statistics & Data Science | UCLA

This project was developed using sleep diary data from the NSDC Zero Variance project.

[GitHub Profile](https://github.com/hyeonjae-park-analytics)
