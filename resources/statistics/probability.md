# Probability and distributions

[Statistics](README.md) · [Core resources](../README.md)

## Essential — choose the right denominator

For equally likely outcomes, probability is favourable outcomes divided by possible outcomes. The complement rule gives P(at least one) = 1 − P(none). The addition rule is P(A or B) = P(A) + P(B) − P(A and B). Subtract the overlap once because it was counted twice.

Consider 100 fictional applications.

| Channel | Incomplete | Complete | Total |
|---|---:|---:|---:|
| Online | 12 | 48 | 60 |
| Counter | 4 | 36 | 40 |
| Total | 16 | 84 | 100 |

- P(online or incomplete) = (60 + 16 − 12)/100 = 0.64.
- P(incomplete given online) = 12/60 = 0.20. The condition restricts the denominator to online forms.
- P(online given incomplete) = 12/16 = 0.75. Bayes' rule obtains the same result as 0.20 × 0.60 / 0.16.

Events are independent if P(A and B) = P(A)P(B). Here 0.12 differs from 0.60 × 0.16, so channel and incompleteness are associated. Mutually exclusive events cannot occur together. Two mutually exclusive events with positive probabilities cannot be independent.

## Worked example — sampling without replacement

A box holds five approved and three pending forms. Select two at random without replacement. The probability of two approved forms is (5/8)(4/7) = 5/14. After a successful first draw, both the numerator and denominator fall.

For a group of r from n distinct items, the combination count is n! / (r!(n−r)!). Here there are 8 × 7 / 2 = 28 pairs, of which 5 × 4 / 2 = 10 are approved pairs. With distinct roles such as chair and secretary, order matters and there are 8 × 7 = 56 assignments.

## Important — choose a distribution

A random variable assigns a numerical value to an outcome. For discrete X, expected value is ΣxP(X=x). Variance is E(X²) − E(X)². If X is 0 with probability 0.7 and 2 with probability 0.3, E(X) = 0.6 and variance = 1.2 − 0.36 = 0.84. An expected value need not be an observable outcome.

| Model | Use when | Mean and variance |
|---|---|---|
| Binomial | Count successes in n independent trials with constant success probability p | np and np(1−p) |
| Poisson | Count events with a constant average rate and independent increments in a fixed interval | Both equal the interval mean λ |
| Normal | Model a continuous, symmetric bell-shaped distribution | μ and σ² |

For five independent requests each with probability 0.2 of delay, exactly two delays can occupy ten pairs of positions. Probability = 10 × 0.2² × 0.8³ = 0.2048. The expected number is 5 × 0.2 = 1. The binomial formula for exactly k successes is C(n,k) × pᵏ × (1−p)^(n−k).

For Poisson counts, P(X=k) = e^(−λ) × λᵏ/k!. If the mean is six per hour, the mean for 20 minutes is two. The probability of zero is e⁻² ≈ 0.1353. For a normal distribution, roughly 68%, 95% and 99.7% lie within one, two and three standard deviations of the mean respectively.

## Original written practice

**Question 1.** With the eight forms above, find the probability of at least one pending form in two draws without replacement.

**Model answer.** The only excluded outcome is two approved forms. Subtract 5/14 from 1 to get 9/14.

**Question 2.** Four independent devices each work with probability 0.9. What is the probability that exactly three work?

**Model answer.** The failed device can be chosen in four ways. Multiply 4 × 0.9³ × 0.1 = 0.2916. The result excludes the case where all four work.
