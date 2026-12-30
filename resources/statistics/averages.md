# Data, sampling and central tendency

[Statistics](README.md) · [Core resources](../README.md)

## Essential — identify what was measured

A **population** is the complete group of interest. A **sample** is the part observed. A numerical population characteristic is a parameter. Its sample counterpart is a statistic. If a branch studies all 400 requests received yesterday, their mean is a parameter for yesterday's requests. The same records may be a poor sample for estimating next month's workload.

| Scale | Example | Meaningful operation |
|---|---|---|
| Nominal | Branch name | Compare counts |
| Ordinal | Poor, fair, good | Rank responses |
| Interval | Temperature in degrees Celsius | Compare differences |
| Ratio | Waiting time in seconds | Compare differences and ratios |

A count is discrete. Time can vary continuously even when rounded to whole minutes. Use a bar chart for distinct categories, a histogram for intervals of a numerical variable and a line chart for a series over time. With unequal histogram bin widths, use frequency divided by width as height so area represents frequency.

## Important — choose a sample

Simple random sampling gives every possible sample of a fixed size an equal chance. Systematic sampling takes every kth record after a random start. A repeating pattern matching k can distort a particular sample. Stratified sampling draws observations from each defined subgroup. Cluster sampling selects groups and, in a one-stage design, studies all members of those selected groups.

For 600 rural and 400 urban records, a proportional stratified sample of 100 includes 60 rural and 40 urban records selected randomly within the groups. An online-only survey may omit people who cannot use the channel. Increasing its size alone cannot repair that coverage gap.

## Worked example — exact frequencies

| Minutes x | Frequency f | fx | Cumulative frequency |
|---:|---:|---:|---:|
| 2 | 3 | 6 | 3 |
| 4 | 4 | 16 | 7 |
| 5 | 2 | 10 | 9 |
| 18 | 1 | 18 | 10 |

The mean is 50/10 = 5 minutes. The fifth and sixth observations both equal 4, so the median is 4. Four minutes also occurs most often, making it the mode. Replacing 18 with 48 raises the mean by 30/10 = 3 minutes without moving the median. Use the median to describe a typical wait when a few very long waits pull the mean upward. Use the mean when estimating total time from a count.

## Important — grouped data

For intervals [0,10), [10,20), [20,30) with frequencies 4, 10, 6, use midpoints 5, 15 and 25. The estimated mean is (4 × 5 + 10 × 15 + 6 × 25)/20 = 16. Exact individual values are unavailable.

The median falls in the second interval because cumulative counts are 4, 14, 20. Interpolate with L + ((N/2 − F)/f) × h, where L is the lower class boundary, F the count before that class, f its frequency and h its width. The estimate is 10 + ((10 − 4)/10) × 10 = 16. This assumes observations are spread uniformly within that class. The modal class is [10,20) for these equal widths.

## Original written practice

**Question 1.** Twenty customers wait an average of 6 minutes and 30 others average 11 minutes. Find the overall mean.

**Model answer.** Total waiting time is 20 × 6 + 30 × 11 = 450 customer-minutes. Divide by 50 to get 9 minutes. Averaging the two means directly would give the smaller group too much weight.

**Question 2.** The mean of 25 entries was recorded as 42. One entry was copied as 64 instead of 46. Correct the mean.

**Model answer.** The recorded total was 1,050. Subtract the excess 18 and divide 1,032 by 25. The corrected mean is 41.28.
