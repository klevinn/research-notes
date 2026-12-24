# Chapter 3: Numerical Data and Exploratory Analysis

## Univariate and bivariate data

**Univariate analysis** examines one variable at a time. It describes the distribution using graphs and summary statistics.

**Bivariate analysis** examines the relationship between two variables. For two numerical variables, a scatterplot is a useful starting point.

## Measures of centre

- **Mean:** sum of the observations divided by the number of observations.
- **Median:** middle value after sorting the observations; for an even number of observations, it is the average of the two middle values.
- **Mode:** most frequently occurring value.

The mean is sensitive to extreme observations. The median is more resistant and can better represent the centre of a strongly skewed distribution.

For a roughly symmetric distribution without strong outliers, the mean and median are often relatively close.

## Measures of spread

- **Range:** maximum minus minimum.
- **Variance:** average squared deviation from the mean, with the denominator depending on whether the data are treated as a population or sample.
- **Standard deviation (SD):** square root of the variance.
- **Interquartile range (IQR):** third quartile minus first quartile.

The IQR describes the spread of the middle 50% of the observations. Standard deviation describes spread around the mean and is sensitive to extreme values.

### Coefficient of variation

The coefficient of variation compares standard deviation with the mean:

\[
CV = \frac{SD}{\text{Mean}}
\]

It expresses relative spread and can help compare variability across measurements with different scales, provided the mean is meaningful and not near zero.

## Properties of summary statistics

Adding a constant to every observation shifts the mean and median by that constant but does not change standard deviation or IQR.

Multiplying every observation by a constant multiplies the mean and median by that constant. Standard deviation and IQR are multiplied by the absolute value of the constant.

## Histograms and distribution shape

A histogram displays the distribution of a numerical variable by grouping values into bins.

Describe a distribution in terms of:

- **Shape:** symmetric or skewed, unimodal or multimodal.
- **Centre:** a typical or central value.
- **Spread:** how dispersed the values are.
- **Unusual features:** gaps, clusters, and outliers.

A right-skewed distribution has a longer tail towards larger values; a left-skewed distribution has a longer tail towards smaller values. In a strongly right-skewed distribution, the mean is often greater than the median. In a strongly left-skewed distribution, the mean is often smaller than the median.

Histogram appearance depends on bin width. Very wide bins can hide structure; very narrow bins can make a distribution appear noisy. Try sensible alternatives before drawing conclusions.

## Boxplots and outliers

A boxplot summarises a distribution using the five-number summary: minimum, first quartile, median, third quartile, and maximum. The box spans the middle 50% of the data.

A common rule flags observations as potential outliers if they are:

\[
x < Q_1 - 1.5(IQR)
\]

or

\[
x > Q_3 + 1.5(IQR)
\]

A flagged point is not necessarily an error. It may be a valid unusual observation that deserves investigation.

## Bivariate numerical analysis

A scatterplot helps assess the relationship between two numerical variables. Describe its:

- **Direction:** positive or negative.
- **Form:** linear or non-linear.
- **Strength:** how closely points follow the pattern.
- **Unusual observations:** outliers or influential points.

## Correlation

The correlation coefficient \(r\) measures the direction and strength of a linear association. It lies between -1 and 1.

- \(r>0\): positive linear association.
- \(r<0\): negative linear association.
- \(r=0\): no linear association, although a non-linear relationship may still exist.
- Values closer to -1 or 1 indicate a stronger linear relationship.

Correlation is symmetric in the two variables and is unaffected by adding constants to either variable. Multiplying one variable by a positive constant does not change the correlation; multiplying by a negative constant reverses its sign.

Correlation does not imply causation. Outliers can strongly affect the value of \(r\), so inspect the scatterplot as well.

## Linear regression

A simple linear regression model has the form:

\[
\hat{y} = a + bx
\]

where \(b\) is the slope and \(a\) is the intercept. The least-squares method chooses the line that minimises the sum of squared residuals, where each residual is the observed value minus the predicted value.

Interpret the slope in the context and units of the variables. Avoid extrapolating beyond the range of the observed data, where the relationship may not continue.

## Ecological and atomistic fallacies

- **Ecological fallacy:** using relationships observed for groups to make conclusions about individuals.
- **Atomistic fallacy:** using individual-level relationships to make unsupported conclusions about groups.

The level of analysis must match the level of the conclusion.
