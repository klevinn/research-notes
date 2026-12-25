# Excel Demonstration - Regression Analysis

## Overview

The `Excel demo.xlsx` workbook contains annual population and food establishment data, alongside an Excel regression-analysis summary.

The dataset covers the period from 1993 to 2017.

## 1. Dataset

The dataset in `Sheet2` contains three columns:

| Field | Description |
|---|---|
| Year | Calendar year |
| Population | Recorded population |
| Number of Food Establishments | Recorded number of food establishments |

The dataset contains 25 annual observations, from 1993 to 2017.

## 2. Regression Analysis

The workbook includes an Excel regression summary with the following statistics:

| Statistic | Value |
|---|---:|
| Multiple R | 0.9635 |
| R Square | 0.9283 |
| Adjusted R Square | 0.9251 |
| Standard Error | 1,268.03 |
| Observations | 25 |
| F-statistic | 297.5807 |
| Significance F | 1.1824 × 10⁻¹⁴ |

### Regression Coefficients

| Variable | Coefficient | P-value |
|---|---:|---:|
| Intercept | -321.1016 | 0.8417 |
| X Variable 1 | 0.006016 | 1.1824 × 10⁻¹⁴ |

The regression output also includes standard errors, t-statistics and 95% confidence intervals.

## 3. Interpreting the Output

### R-squared

The R-squared value is approximately 0.9283.

This indicates that approximately 92.83% of the variation in the dependent variable is explained by the fitted regression model, based on the model's assumptions.

### Regression Significance

The reported Significance F is approximately 1.18 × 10⁻¹⁴.

The X Variable 1 coefficient also has a very small reported p-value.

These results indicate a statistically significant fitted relationship in the recorded regression output.

### Intercept

The intercept has a p-value of approximately 0.8417.

This does not provide sufficient evidence to conclude that the intercept differs significantly from zero at the conventional 5% significance level.

## 4. Important Limitations

The regression output labels the predictor as `X Variable 1` and does not identify its corresponding dataset column.

The data sheet labels Population as dependent and Number of Food Establishments as independent, but the regression output alone does not establish that the same variable configuration was used.

Before interpreting the coefficient as a relationship between population and food establishments, verify the original regression input ranges and variable selection.

The workbook also does not provide enough information to establish causation. A statistically significant association does not necessarily mean that one variable causes changes in the other.

## 5. Study Topics

The workbook provides an example for reviewing:

- Simple linear regression
- Regression coefficients
- Interpreting R-squared
- ANOVA in regression
- F-statistics
- P-values
- Confidence intervals
- Statistical significance

The available archive does not contain further explanations or exercises for these topics.