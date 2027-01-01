
# Bedtime Consistency and Sleep Quality Analysis

**UCLA National Student Data Corps (NSDC) | Zero Variance Project**

## Project Overview

This project originated from a student-led research project conducted through the National Student Data Corps (NSDC) at the University of California, Los Angeles (UCLA).

Students self-reported their sleep habits, sleep quality, and lifestyle behaviors over a planned 15-day data collection period.

This repository presents my independent analysis of the collected dataset, covering data cleaning, feature engineering, exploratory data analysis, statistical modeling, and interactive data visualization.

The objective is to investigate whether bedtime consistency is more strongly associated with self-reported sleep quality than average bedtime.

## Research Question

**Is bedtime consistency more strongly associated with sleep quality than average bedtime?**

Bedtime consistency was measured using the within-participant standard deviation of bedtime. A lower standard deviation indicates a more consistent bedtime schedule.

## Interactive Tableau Dashboard

[View Interactive Tableau Dashboard](https://public.tableau.com/app/profile/hyeonjae.park/viz/BedtimeConsistencySleepQualityAnalysis/SleepQualityAnalysisDashboard)

![Sleep Quality Analysis Dashboard](visualizations/dashboard.png)

The dashboard includes:

- Participant-level summary statistics
- Bedtime variability versus sleep quality
- Mean bedtime versus sleep quality
- Distribution of bedtime variability
- Distribution of mean sleep quality
- Interactive filtering for sensitivity analysis

## Key Findings

- Bedtime variability showed a stronger negative correlation with sleep quality than mean bedtime in the observed sample (r = -0.175 vs. -0.104).
- Neither correlation was statistically significant in the full-sample analysis.
- Excluding a highly influential participant strengthened the negative association between bedtime variability and sleep quality (r = -0.377).
- The sensitivity analysis demonstrated that the findings were dependent on influential observations and statistical assumptions.
- There was insufficient statistical evidence to conclude that bedtime consistency was more strongly associated with sleep quality than average bedtime.

## Dataset

The dataset was collected as part of the UCLA NSDC Zero Variance project through daily self-reported sleep diaries.

| Item | Description |
|---|---|
| Data Source | UCLA National Student Data Corps (NSDC) |
| Study Design | Observational Study |
| Planned Collection Period | 15 Days |
| Collection Method | Self-Reported Daily Sleep Diaries |
| Total Participants Identified | 47 |
| Participants Included in Analysis | 45 |
| Sleep Quality Scale | 1–10 |
| Unit of Analysis | Individual Participant |

The original dataset contains information about:

- Planned bedtime
- Actual bedtime
- Wake-up time
- Sleep quality
- Caffeine consumption
- Exercise duration and intensity
- Screen time before bed
- Study hours
- Class hours

Participants with at least seven valid bedtime records and seven valid sleep quality records were included in the participant-level analysis.

## Tools and Technologies

**Programming and Data Processing**
- Python
- Pandas
- NumPy

**Statistical Analysis**
- SciPy
- Statsmodels

**Data Visualization**
- Matplotlib
- Seaborn
- Tableau

**Development and Version Control**
- Jupyter Notebook
- Visual Studio Code
- Git
- GitHub

## Project Workflow

### 1. Data Cleaning

[View Data Cleaning Notebook](01_data_cleaning.ipynb)

- Standardized column names and participant identifiers.
- Identified duplicate records and inconsistent dates.
- Examined and handled missing values.
- Standardized sleep quality scores.
- Corrected suspected bedtime format inconsistencies.
- Converted bedtime records into numeric minutes while accounting for midnight.

### 2. Feature Engineering

[View Feature Engineering Notebook](02_feature_engineering.ipynb)

Aggregated daily sleep diary records into participant-level features.

| Feature | Description |
|---|---|
| participant_id | Unique participant identifier |
| mean_bedtime | Average bedtime in minutes |
| bedtime_sd | Within-participant standard deviation of bedtime |
| mean_sleep_quality | Average self-reported sleep quality |
| n_bedtime_records | Number of valid bedtime records |
| n_sleep_quality_records | Number of valid sleep quality records |

Participants with insufficient valid observations were excluded from the participant-level analysis.

### 3. Exploratory Data Analysis

[View Exploratory Data Analysis Notebook](03_exploratory_data_analysis.ipynb)

- Examined participant-level distributions.
- Visualized relationships between bedtime and sleep quality.
- Calculated correlation coefficients.
- Investigated potentially influential observations.
- Compared correlations with and without an influential participant.

### 4. Statistical Analysis

[View Statistical Analysis Notebook](04_statistical_analysis.ipynb)

The following statistical methods were applied:

- Pearson correlation analysis
- Spearman correlation analysis
- Multiple linear regression
- Standardized regression coefficients
- Bootstrap confidence intervals
- Regression diagnostics
- Variance inflation factor (VIF)
- Cook's distance
- HC3 heteroskedasticity-robust standard errors
- Sensitivity analysis

### 5. Interactive Data Visualization

Developed an interactive Tableau dashboard to communicate statistical findings, explore participant-level patterns, and demonstrate the sensitivity of the results to influential observations.

## Statistical Results

### Pearson and Spearman Correlations

| Variable | Pearson r | P-value | Spearman rho | P-value |
|---|---:|---:|---:|---:|
| Mean Bedtime | -0.1042 | 0.4960 | -0.1837 | 0.2270 |
| Bedtime Variability | -0.1747 | 0.2510 | -0.2335 | 0.1227 |

Both methods indicated a stronger negative association for bedtime variability than mean bedtime in the observed sample. However, neither association was statistically significant.

### Multiple Linear Regression

**Dependent Variable:** Mean Sleep Quality

| Predictor | Coefficient | P-value |
|---|---:|---:|
| Mean Bedtime | -0.0010 | 0.7736 |
| Bedtime Variability | -0.0062 | 0.3383 |

Model performance:

- Sample Size: 45
- R-squared: 0.0325
- Adjusted R-squared: -0.0136
- Overall Model P-value: 0.5001

Neither predictor demonstrated a statistically significant association with mean sleep quality after accounting for the other predictor.

### Regression Diagnostics

Regression assumptions and model reliability were evaluated using:

- Residuals versus fitted values
- Normal Q-Q plots
- Variance inflation factors
- Cook's distance
- HC3 robust standard errors

Participant 46 was identified as a highly influential observation using Cook's distance.

### Sensitivity Analysis

| Metric | All Participants | Excluding Participant 46 |
|---|---:|---:|
| Sample Size | 45 | 44 |
| Mean Bedtime Pearson r | -0.104 | -0.136 |
| Bedtime Variability Pearson r | -0.175 | -0.377 |
| R-squared | 0.0325 | 0.1449 |
| Adjusted R-squared | -0.0136 | 0.1032 |
| Bedtime Variability OLS P-value | 0.3383 | 0.0181 |
| Bedtime Variability HC3 P-value | 0.728 | 0.123 |

Excluding Participant 46 strengthened the observed negative association between bedtime variability and sleep quality.

Although the conventional OLS coefficient became statistically significant after excluding this participant, the association was not statistically significant when HC3 robust standard errors were applied.

The influential participant was retained in the primary analysis. The reduced-sample analysis was conducted to evaluate the robustness of the findings.

### Bootstrap Analysis

Bootstrap resampling was performed to evaluate the difference in absolute correlation strength between mean bedtime and bedtime variability.

The bootstrap confidence interval included zero, indicating insufficient evidence that one variable was more strongly associated with sleep quality than the other.

## Limitations

- Relatively small participant-level sample size.
- Self-reported data may contain reporting and measurement errors.
- Unequal numbers of valid observations across participants.
- Uncertainty associated with some time-format corrections and sleep quality score conversions.
- Potential unmeasured confounding variables.
- Sensitivity to influential observations.
- Limited generalizability beyond the participating student sample.

Because this was an observational study, the results should not be interpreted as causal relationships.

## Conclusion

This project examined whether bedtime consistency was more strongly associated with sleep quality than average bedtime.

Although bedtime variability demonstrated a stronger negative association with sleep quality in the observed sample, the statistical analyses did not provide sufficient evidence to support a definitive conclusion.

The sensitivity analysis further demonstrated the importance of regression diagnostics, influential observations, and robust statistical methods when interpreting results from small observational datasets.

## My Contributions

- Independently cleaned and standardized the collected sleep diary data.
- Developed participant-level features to measure bedtime consistency.
- Conducted exploratory data analysis and statistical modeling.
- Evaluated regression assumptions and influential observations.
- Performed bootstrap resampling and sensitivity analyses.
- Developed and published an interactive Tableau dashboard.
- Documented the analytical workflow using Python, Jupyter Notebook, and GitHub.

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

## Acknowledgments

This project uses student-reported sleep diary data collected through the UCLA National Student Data Corps (NSDC) Zero Variance project.

I would like to acknowledge the project team and participating students for their contributions to the study and data collection.

The analytical workflow, statistical evaluation, and Tableau dashboard presented in this repository represent my independent analysis of the collected dataset.

## Author

**Hyeonjae Park**

Statistics & Data Science  
University of California, Los Angeles (UCLA)

[GitHub Profile](https://github.com/hyeonjae-park-analytics)
