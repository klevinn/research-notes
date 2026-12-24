# Chapter 1: Data and Study Design

## Quantitative reasoning with data

Quantitative reasoning uses numerical evidence to investigate questions about a population. The PPDAC cycle provides a structured way to approach a data-based problem:

1. **Problem:** define the research question and population of interest.
2. **Plan:** decide on a suitable study design, measurements, and sampling strategy.
3. **Data:** collect the required observations.
4. **Analysis:** explore and analyse the data using appropriate statistical methods.
5. **Conclusion:** interpret the results in the context of the original question.

The cycle is iterative. Exploratory analysis may reveal limitations in the data or suggest that the research question needs refinement.

## Population, sample, and inference

- **Population:** the complete group about which a researcher wants to draw conclusions.
- **Population of interest / target population:** the group to which the researcher intends the conclusions to apply.
- **Population parameter:** a numerical characteristic of the population.
- **Sample:** the subset of units observed in a study.
- **Sample statistic:** a numerical characteristic calculated from the sample.
- **Sampling frame:** the list or mechanism from which the sample is selected.
- **Census:** an attempt to collect data from every unit in the population.

A census can be expensive, slow, or impractical. Sampling is often more efficient, but the sample must support the intended generalisation.

## Generalisability

Generalisability concerns whether findings from a sample can reasonably be extended to the target population. Consider:

- Whether the sampling frame covers the target population.
- Whether a probability-based sampling method was used.
- Whether the sample size is adequate for the question.
- The response rate and possible non-response bias.
- Whether measurements and data collection are accurate.

A large sample does not automatically guarantee representativeness. A very large biased sample can still produce misleading estimates.

## Sampling error and bias

A sample statistic can differ from the population parameter because of random sampling variation and systematic bias.

- **Selection bias:** some members of the target population are more or less likely to enter the sample, often because the sampling frame or selection method is inadequate.
- **Non-response bias:** selected individuals do not participate or do not answer particular questions, and their responses differ systematically from those who do.
- **Response bias:** answers are systematically inaccurate, for example because of question wording, recall, or social desirability.

Increasing sample size can reduce random sampling error, but it does not automatically remove bias.

## Probability sampling

Probability sampling uses a random mechanism so that units have known, non-zero selection probabilities.

### Simple random sampling
Units are selected randomly from the sampling frame. Each possible sample of the specified size has an equal chance of selection under the usual design.

### Systematic sampling
A random starting point is selected and then every \(k\)-th unit is chosen. The method is simple to implement, but ordering or periodic patterns in the frame can affect representativeness.

### Stratified sampling
The population is divided into strata based on relevant characteristics, and random samples are selected within each stratum. This can ensure adequate representation of important subgroups.

### Cluster sampling
The population is divided into clusters, a random selection of clusters is made, and observations are collected from the selected clusters. It can reduce logistical costs, although estimates may be less precise when sampled clusters differ substantially.

## Non-probability sampling

Non-probability sampling does not use a random selection mechanism. Examples include:

- **Convenience sampling:** selecting units that are readily available.
- **Volunteer sampling:** relying on individuals who choose to participate.
- **Quota sampling:** recruiting until specified subgroup quotas are reached.
- **Judgement sampling:** selecting units based on the researcher's judgement.

These methods may be practical, but selection probabilities are unknown and generalisation can be difficult.

## Variables and data types

A variable is an attribute recorded for each individual or unit.

- **Categorical variables** assign observations to labels.
  - **Nominal:** categories have no natural order.
  - **Ordinal:** categories have a meaningful order, but differences between labels are not necessarily numerical.
- **Numerical variables** represent quantities for which arithmetic is meaningful.
  - **Discrete:** values are countable, often whole-number counts.
  - **Continuous:** values can meaningfully take any value in an interval.

A variable coded with numbers is not automatically numerical. For example, a rating category coded 1 to 5 may be ordinal.

In a study, the **independent variable** is the factor treated as a potential explanatory variable, while the **dependent variable** is the outcome being studied. These labels do not by themselves prove causation.

## Study designs

### Experimental studies
Researchers assign or manipulate an exposure or treatment and observe its effect on an outcome. In a controlled experiment, treatment and control groups provide a comparison.

Random assignment uses chance to allocate participants to groups. It helps balance known and unknown confounding factors on average. Blinding can reduce the influence of expectations on participants, researchers, or assessors. A placebo may help maintain blinding when appropriate.

Experiments can provide evidence about causal effects when their design and implementation support that conclusion. Ethical and practical constraints may prevent researchers from manipulating some exposures.

### Observational studies
Researchers observe exposures and outcomes without assigning the exposure. Observational studies can identify associations, but confounding and other alternative explanations may prevent causal conclusions.

Common designs include cross-sectional studies, cohort studies, and case-control studies. Their time direction and sampling approach affect which quantities can be estimated.

## Exploratory data analysis

Exploratory data analysis (EDA) uses visualisations and summary statistics to understand the data, identify patterns, detect unusual observations, and refine research questions. Common visualisations include bar charts, histograms, boxplots, and scatterplots.
