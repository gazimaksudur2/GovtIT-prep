# Numbers, divisibility and remainders

[General mathematics](README.md) · [Core resources](../README.md)

## Essential — use prime factors

A prime number is an integer greater than 1 with exactly two positive divisors. Every integer above 1 has a unique prime factorization apart from order. In particular, 1 is neither prime nor composite.

Take 84 = 2² × 3 × 7 and 126 = 2 × 3² × 7. The highest common factor (HCF or GCD) uses the smaller exponent of each prime, giving 2 × 3 × 7 = 42. The least common multiple (LCM) uses the larger exponent, giving 2² × 3² × 7 = 252. For two positive integers, HCF × LCM = their product. Here both equal 10,584.

Euclid's method works without prime factoring. Divide 126 by 84 to leave 42, then 84 by 42 to leave zero. The last nonzero remainder is the HCF.

## Worked choices

A printer has 84 blue and 126 white sheets. To form the largest number of identical packs using every sheet, the pack count must divide both totals. Make 42 packs of two blue and three white sheets each.

Two processes repeat every 84 and 126 seconds and start together. The next common start must be a multiple of both intervals. It occurs 252 seconds later, or 4 minutes 12 seconds.

## Important — divisibility and remainder conditions

A number is divisible by 3 or 9 when its digit sum is divisible by the corresponding divisor. Test 4 using the last two digits and 8 using the last three. For 11 the alternating digit sum must be a multiple of 11, including zero. For 5,346 the alternating sum is 5 − 3 + 4 − 6 = 0.

A positive divisor d gives N = dq + r with 0 ≤ r < d. If N leaves remainder 3 when divided by 6, 8 and 10, then N − 3 is a multiple of LCM(6,8,10) = 120. Thus N = 120k + 3. The smallest positive answer is 3 unless the question sets a larger lower bound. The smallest three-digit answer is 123.

The number of positive divisors of 72 = 2³ × 3² is (3 + 1)(2 + 1) = 12. A divisor chooses one of four exponents for 2 and one of three for 3.

## Original written practice

**Question 1.** Find the greatest integer that leaves the same remainder when dividing 65, 89 and 137.

**Model answer.** The divisor must divide the differences 24 and 48. Their HCF is 24. Check 65 = 24 × 2 + 17, 89 = 24 × 3 + 17 and 137 = 24 × 5 + 17. All remainders agree.

**Question 2.** Two positive integers have HCF 12 and LCM 180. One number is 36. Find the other.

**Model answer.** The other is 12 × 180 / 36 = 60. Check that 36 and 60 have HCF 12, giving LCM 180.
