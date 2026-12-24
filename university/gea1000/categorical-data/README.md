# Chapter 2: Categorical Data and Association

## Frequency and proportion

A frequency table counts how often each category occurs. Proportions divide category counts by the relevant total.

For two categorical variables, a contingency table displays their joint counts. From it, we can calculate:

- **Marginal proportions:** proportions for one variable without conditioning on the other.
- **Joint proportions:** proportions for combinations of categories.
- **Conditional proportions:** proportions within a specified group, written \(P(A\mid B)\).

The denominator matters. Always identify the group to which a proportion refers.

## Visualising categorical data

Bar charts display category frequencies or proportions. A grouped (dodged) bar chart places category bars side by side, while a stacked bar chart places categories within a common bar. Percentage bars can help compare distributions across groups of different sizes.

## Association and causation

An association indicates that the distribution of one variable differs across values or categories of another variable. An association observed in an observational study does not by itself establish a causal relationship. Confounding, selection effects, and other variables may explain some or all of the pattern.

## Risk and incidence proportion

In a cohort study or experiment where groups are followed over time, an incidence proportion can be calculated as the proportion of each group that experiences the outcome during the specified period.

The **risk ratio (RR)** compares incidence proportions:

\[
RR = \frac{\text{risk in exposed group}}{\text{risk in unexposed group}}
\]

Interpretation:

- \(RR=1\): the observed risks are equal.
- \(RR>1\): the outcome is more common in the exposed group.
- \(RR<1\): the outcome is less common in the exposed group.

The ratio describes the relative difference in risk. It does not by itself establish that the exposure caused the outcome.

## Odds and odds ratio

Odds compare the probability that an event occurs with the probability that it does not:

\[
\text{Odds} = \frac{P(\text{event})}{1-P(\text{event})}
\]

An odds ratio compares the odds between two groups:

\[
OR = \frac{\text{odds in exposed group}}{\text{odds in unexposed group}}
\]

An odds ratio of 1 indicates equal odds. Values above or below 1 indicate higher or lower odds in the exposed group.

Odds and risks are different quantities. When an outcome is common, an odds ratio can differ substantially from a risk ratio.

## Choosing RR or OR

Risk ratios require incidence proportions, which are available in designs that follow groups and record new outcomes, such as cohort studies and randomised experiments.

Case-control studies select participants based on outcome status and look back at exposure. Since the numbers of cases and controls are set by the study design, incidence risks generally cannot be calculated directly from the sample. Odds ratios are therefore commonly used.

## Simpson's paradox

Simpson's paradox occurs when an association observed within each subgroup changes or reverses after the subgroups are combined. A confounding variable can explain the difference.

When an overall association seems surprising:

1. Identify variables that may define meaningful subgroups.
2. Calculate or visualise the association within each subgroup.
3. Compare subgroup sizes and distributions.
4. Consider whether the combined result is being influenced by unequal group composition.

The overall result and subgroup results answer different questions. The appropriate interpretation depends on the study question and design.

## Confounding

A confounder is associated with both the exposure and outcome and can distort the observed relationship between them. Stratifying or slicing data can help reveal confounding, although statistical adjustment and study design require careful consideration.

Random assignment can reduce confounding in experiments by balancing factors across groups on average. It does not guarantee perfect balance in every realised sample.
