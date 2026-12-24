# Chapter 4: Probability and Statistical Inference

## Probability foundations

A probability experiment is a repeatable process with a well-defined set of possible outcomes.

- **Sample space (\(S\)):** the set of all possible outcomes.
- **Outcome:** one element of the sample space.
- **Event:** a subset of the sample space.
- **Probability:** a value between 0 and 1 describing the likelihood of an event.

The basic rules include:

\[
0 \leq P(A) \leq 1, \qquad P(S)=1
\]

For mutually exclusive events \(A\) and \(B\):

\[
P(A\cup B)=P(A)+P(B)
\]

If all outcomes are equally likely, the probability of an event is the number of favourable outcomes divided by the total number of outcomes.

## Conditional probability

The probability of event \(A\) given event \(B\) is:

\[
P(A\mid B)=\frac{P(A\cap B)}{P(B)}
\]

provided \(P(B)>0\). Conditioning restricts attention to the cases in which \(B\) occurs.

## Independence

Events \(A\) and \(B\) are independent if knowing that one occurs does not change the probability of the other:

\[
P(A\cap B)=P(A)P(B)
\]

Mutually exclusive events with positive probabilities are not independent: if one occurs, the other cannot occur.

## Random variables

A random variable assigns a numerical value to each outcome.

- **Discrete random variable:** takes values from a countable set.
- **Continuous random variable:** takes values over a continuum.

For a continuous random variable, probabilities are represented by areas under a density curve. The total area is 1, and the probability of an interval is the area over that interval.

## Sampling distributions and the Central Limit Theorem

A sampling distribution describes how a statistic varies across repeated samples drawn using the same sampling process.

The Central Limit Theorem states, under suitable conditions, that the distribution of sample means becomes approximately Normal as sample size grows, even when the population distribution is not Normal. The exact conditions and sample size required depend on the population distribution and sampling design.

The standard error describes the variability of a statistic across repeated samples. For a sample mean, when the population standard deviation is \(\sigma\):

\[
SE(\bar{x})=\frac{\sigma}{\sqrt{n}}
\]

When \(\sigma\) is unknown, the sample standard deviation \(s\) is commonly used as an estimate.

## Statistical inference

Statistical inference uses sample data to draw conclusions about population parameters. Two common approaches are confidence intervals and hypothesis tests.

### Point and interval estimates

A point estimate is a single sample-based estimate of a population parameter. An interval estimate gives a range of plausible values and includes a margin of error.

A general confidence interval has the form:

\[
\text{estimate} \pm \text{critical value}\times SE
\]

### Confidence intervals for a proportion

A commonly introduced Normal-approximation interval is:

\[
\hat{p}\pm z^*\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}
\]

where \(\hat{p}\) is the sample proportion, \(n\) is the sample size, and \(z^*\) is the standard Normal critical value.

Common critical values are approximately 1.645 for 90%, 1.96 for 95%, and 2.576 for 99% confidence.

### Confidence intervals for a mean

If the population standard deviation is known, a Normal-based interval is:

\[
\bar{x}\pm z^*\frac{\sigma}{\sqrt{n}}
\]

If the population standard deviation is unknown, a t-based interval is commonly used:

\[
\bar{x}\pm t^*\frac{s}{\sqrt{n}}
\]

The t-distribution accounts for the additional uncertainty from estimating the population standard deviation.

### Interpreting confidence

A 95% confidence procedure captures the true parameter in approximately 95% of intervals over repeated samples, assuming the method's conditions hold.

It is not correct to say that the fixed population parameter has a 95% probability of lying in one already calculated interval. The confidence level describes the long-run performance of the procedure.

Larger samples generally reduce standard error and narrow intervals. Higher confidence levels require wider intervals, all else equal.

## Hypothesis testing

A hypothesis test evaluates whether sample data provide sufficient evidence against a specified null hypothesis.

1. State the null hypothesis \(H_0\) and alternative hypothesis \(H_1\).
2. Choose a significance level \(lpha\).
3. Calculate the relevant sample statistic and test statistic.
4. Obtain the p-value under the null model.
5. State the conclusion in context.

The null hypothesis is the reference claim used to calculate the p-value. The alternative represents the direction or difference being investigated.

- **Two-sided test:** the alternative considers departures in either direction.
- **One-sided test:** the alternative specifies a direction.

The p-value is the probability, assuming the null hypothesis and model assumptions are true, of obtaining a result at least as extreme as the observed result in the direction(s) specified by the test.

If \(p\leq\alpha\), reject \(H_0\). If \(p>\alpha\), fail to reject \(H_0\). Failing to reject does not prove that the null hypothesis is true.

Statistical significance is not the same as practical importance. Interpret the result using the effect size, uncertainty, study design, and context.
