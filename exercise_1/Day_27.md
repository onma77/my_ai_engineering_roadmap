Statistics for Machine Learning

1. Descriptive Statistics

Statistics helps me understand data and determine whether a model’s performance is genuine or just random.

I studied the main measures:

* Mean = Sum of values / Number of values
* Median = Middle value after sorting.
* Mode = Most repeated value.
* Variance = Measures data spread.
* Standard deviation = √Variance.
* IQR = Q3 − Q1 (middle 50% spread).

Rough work:

Data = [2, 4, 6, 8, 10]

Mean = 30/5 = 6

Median = 6

Range = 10 − 2 = 8

For sample variance, I use (n−1) instead of n. This is called Bessel’s correction.

2. Correlation and Covariance

Correlation measures how two variables move together.

* Pearson: Measures linear relationships.
* Spearman: Measures monotonic relationships using ranks.

Correlation range = [-1, +1]

+1 = Positive relationship
-1 = Negative relationship
0 = No linear relationship.

Covariance measures how variables change together. I also learned that a covariance matrix stores relationships between features and is important in PCA.

3. Hypothesis Testing

Used to determine whether an observed result is statistically meaningful.

* H0 = Null hypothesis (no effect).
* H1 = Alternative hypothesis (effect exists).

p-value < 0.05 → Reject H0.

p-value ≥ 0.05 → Fail to reject H0.

A p-value of 0.03 means there is a 3% chance of observing results this extreme, assuming H0 is true. It does not mean there is a 3% probability that H0 is true.

4. Statistical Tests

* T-test: Compares means.
* Welch’s t-test: Compares two independent means without assuming equal variances.
* Paired t-test: Compares related measurements.
* Chi-squared: Compares observed and expected frequencies.

5. Confidence Intervals

A confidence interval gives a range of plausible values for an estimate.

95% CI = Mean ± 1.96 × (Standard Error)

Standard Error = σ/√n

Larger samples generally give smaller standard errors and more precise estimates.

6. Bootstrap Resampling

Bootstrap estimates uncertainty by repeatedly sampling data with replacement.

Steps:

1. Select samples with replacement.
2. Calculate the required statistic.
3. Repeat 1,000–10,000 times.
4. Use the 2.5th and 97.5th percentiles for a 95% confidence interval.

Useful for evaluating accuracy, F1 and AUC without assuming a normal distribution.

7. Statistical vs Practical Significance

A result can be statistically significant but practically unimportant.

Example:

Model A = 0.9234
Model B = 0.9237

Difference = 0.0003

Even with p = 0.001, the improvement may not justify deploying a new model.

Cohen’s d measures effect size:

0.2 = Small
0.5 = Medium
0.8 = Large

8. Central Limit Theorem

The CLT states that as sample size increases, the distribution of sample means approaches a normal distribution, assuming independent observations and finite variance.

SE = σ/√n

This explains why larger samples generally produce more stable estimates.

9. Other Important Concepts

* Bonferroni correction: Adjusts the significance level when performing multiple tests.

Rough work:

α = 0.05, Number of tests = 20

Adjusted α = 0.05/20 = 0.0025

* Type I error = False positive.
* Type II error = False negative.
* Statistical power = 1 − Type II error rate.
* Parametric tests make distributional assumptions.
* Non-parametric tests make fewer distributional assumptions.

My understanding: Statistics helps me avoid trusting model results blindly. A higher accuracy does not automatically mean a better model. I need to examine uncertainty, statistical evidence and practical improvement before making a decision.
