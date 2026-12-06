# A/B Test Report: Do Ads Increase Conversions?

## 1. Decision
Keep the ads campaign running , as long as the ads cost over the PSA cost is lower than the value of the extra conversion(do check the Risks).

## 2. Evidence
The ad group converted at 2.55% and the PSA group converted at 1.79%. The difference in them is 0.77 percentage points (95% CI is in range of 0.60 to 0.94 percentage points), which is a relative lift of about 43%. The p value from the z-test is 1.7e-13, far below 0.05, so we reject null hypothesis (H0): the gap is very unlickely to be just luck

## 3. Size of the impact
for every 100,000 users who see ads instead of the PSA, we expect about 769 extra conversions (range: about 595 to 943). The effect is real, and it is small in absolute terms but large compared with the PSA baseline.

The data has no revenue. If you still want a money number, it must be our own assumption for example: if one conversion is worth Rs 20, then 769 extra conversions is about Rs 15,380 per 100,000 users (before the extra cost of ads).

## 4. Confidence and limits
- The test was very well powered (power is almost 1), so it could easily catch a gap of this size.
- The data has no information from before the experiment, so we cannot fully prove users were randomly assigned.
- So in this data ads did better than neutral content, but it does not tell us which ad design is best.
- The group split is 96% ads and 4% PSA by design, so a sample ratio check does not apply.
- Day and hour results are only descriptive. For example, Tuesday looked best (about 111% lift) and Thursday worst (about 7%), but each day has only about 3,000 PSA users, and we checked many segments, so one segment can look special by luck. The night group had only 735 PSA users.
- Conversion increases when total_ads in both groups increase, so it is a pattern, not proof that more ads cause more conversions.

## 5. Risks
- Cost of ads vs PSA is not in the data. If ads cost much more than psa, then the small gain may not be worth it.
- Conversion is the only metric. We do not know the value of a conversion.
- Segment numbers are noisy, so we should not move budget to one day or hour based on this test.

## 6. Next steps
- Run a follow up test with a 50/50 split.
- Test two ad designs against each other.
- Track cost and revenue, not only conversion.