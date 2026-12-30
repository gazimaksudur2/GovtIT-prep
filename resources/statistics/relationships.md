# Correlation, regression and inference

[Statistics](README.md) · [Core resources](../README.md)

## Essential — measure association

Covariance describes whether two variables tend to move together. Its magnitude depends on the measurement units. Pearson correlation r standardizes the linear association to a value between −1 and +1 when both variables vary. A value near zero can hide a strong curved relationship. Inspect a scatter plot for curvature and outliers.

## Worked example — fit a straight line

Let x be the number of batches and y the elapsed minutes in four trials. The means are 2.5 and 5.

| x | y | x − 2.5 | y − 5 | Product |
|---:|---:|---:|---:|---:|
| 1 | 3 | −1.5 | −2 | 3 |
| 2 | 4 | −0.5 | −1 | 0.5 |
| 3 | 6 | 0.5 | 1 | 0.5 |
| 4 | 7 | 1.5 | 2 | 3 |

The product sum Sxy is 7. Summing squared deviations separately gives Sxx = 5 and Syy = 10.

1. Sample covariance = 7/(4 − 1) = 7/3.
2. Correlation r = Sxy / √(Sxx × Syy) = 7/√50 ≈ 0.990.
3. For the least-squares regression of y on x, slope b = Sxy/Sxx = 1.4 minutes per additional batch. Intercept a = 5 − 1.4 × 2.5 = 1.5.
4. Predicted y = 1.5 + 1.4x. For three batches the prediction is 5.7 minutes. Residual = observed − predicted = 6 − 5.7 = 0.3 minute.

Least squares chooses the line minimizing the sum of squared vertical residuals. A strong correlation in four trials cannot establish a causal mechanism. Predicting 100 batches would also extend far outside the observed range.

## Important — quantify uncertainty

Standard deviation describes spread among observations. Standard error describes how an estimator varies across samples. For independent observations with population SD σ, the sample mean has standard error σ/√n. Quadrupling n halves this standard error.

Suppose a random sample of 64 has mean 50 and the population SD is known to be 8. Assuming a normal sampling distribution, a 95% confidence interval is 50 ± 1.96 × 8/√64 = [48.04, 51.96]. The procedure covers the fixed population mean in about 95% of repeated samples under its assumptions. For unknown σ with a small independent sample from a normal population, use the sample SD and a t critical value with n − 1 degrees of freedom.

A hypothesis test starts with a null hypothesis, an alternative and a significance level. A p-value is the probability under the null model of a result at least as extreme as observed in the direction specified by the test. Reject the null when the p-value is below the chosen threshold. A larger p-value leaves insufficient evidence to reject it.

## Original written practice

**Question 1.** In the fitted example, what changes if time is measured in seconds?

**Model answer.** Multiply the intercept and slope by 60. The line becomes 90 + 84x seconds. Correlation remains the same under positive rescaling.

**Question 2.** The null claim says a process meets its target. Define Type I and Type II errors and interpret p = 0.03 at a preselected 5% significance level.

**Model answer.** Type I rejects a true null, incorrectly flagging a compliant process. Type II fails to reject a false null, missing a deviation. Since 0.03 < 0.05, reject the null under the test assumptions. This does not give a 3% probability that the null is true.
