# Variation and standard scores

[Statistics](README.md) · [Core resources](../README.md)

## Essential — explain what the mean misses

Two counters have waiting times of [4,5,6] and [1,5,9] minutes. Both means are 5 minutes, but the second counter is less predictable. Range is maximum minus minimum, giving 2 and 8 minutes. It describes only the extremes.

Quartiles divide ordered data into parts. The interquartile range (IQR) is Q3 − Q1 and describes the spread of the middle half. For [1,2,3,4,5,6,7,20], using medians of the lower and upper halves gives Q1 = 2.5 and Q3 = 6.5. IQR = 4. The upper fence Q3 + 1.5 × IQR equals 12. The value 20 warrants investigation. A flag alone is no reason to delete an observation. State the quartile convention when the question leaves it open.

## Worked example — variance and standard deviation

For waits of 2, 4, 4, 6 and 9 minutes, the mean is 25/5 = 5.

| x | x − 5 | Squared deviation |
|---:|---:|---:|
| 2 | −3 | 9 |
| 4 | −1 | 1 |
| 4 | −1 | 1 |
| 6 | 1 | 1 |
| 9 | 4 | 16 |
| Total | 0 | 28 |

- Treating these as the entire population, variance = 28/5 = 5.6 minutes². Population standard deviation = √5.6 ≈ 2.37 minutes.
- Treating these as a random sample used to estimate population variance, sample variance = 28/4 = 7 minutes². Sample standard deviation = √7 ≈ 2.65 minutes.

Estimating the mean from the sample forces the deviations to sum to zero. Once four are known the fifth is fixed. This leaves four degrees of freedom. As an arithmetic check, the squared deviation sum equals Σx² − (Σx)²/n = 153 − 625/5 = 28.

## Important — compare different scales

For positive ratio-scale measurements, coefficient of variation (CV) = standard deviation / mean × 100%. A service with mean 40 and SD 4 has CV 10%. A second with mean 20 and SD 3 has CV 15%. The first has larger absolute spread but smaller relative spread. CV can be misleading when the mean is near zero or the zero point is arbitrary.

A standard score z = (x − μ)/σ tells how many population standard deviations an observation lies above or below its mean. A value of 74 with mean 62 and SD 8 gives z = 1.5. A standard score alone does not specify a percentile without distributional information.

## Original written practice

**Question 1.** Add 5 minutes to every waiting time and then express the adjusted times in seconds. What happens to the original mean of 5 and population variance of 5.6?

**Model answer.** Addition moves the mean to 10 and leaves deviations unchanged. Multiplication by 60 gives a mean of 600 seconds and multiplies variance by 60², giving 20,160 seconds².

**Question 2.** Two candidates score 80 and 75 on different tests. The respective means are 70 and 60, and standard deviations are 10 and 5. Who is further above the group mean in standard units?

**Model answer.** The first z-score is 1 and the second is 3. The second score is further above its group mean relative to the group's spread.
