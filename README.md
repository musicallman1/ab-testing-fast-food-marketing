# A/B Testing Analysis: Fast Food Marketing Promotions

**[View the full A/B Test Report (Google Doc)](https://docs.google.com/document/d/1s_NykYjR4rIQtQmPBAca8SxVUSQ_tBa05RwwD0068lc/edit)**

## Objective
A fast food chain ran three different marketing promotions across randomly assigned store
locations and wants to know which one actually drives more sales — and whether it's worth
scaling any of them beyond the test. This analysis uses hypothesis testing to determine
whether the differences in sales between promotions are statistically meaningful or just
noise.

## Data Source
[Fast Food Marketing Campaign A/B Test dataset](https://www.kaggle.com/datasets/chebotinaa/fast-food-marketing-campaign-ab-test)
(Kaggle) — weekly sales by store location and promotion, aggregated by location and
promotion prior to testing.

## Hypotheses
- **Null hypothesis:** For each pair of promotions, there is no difference in mean sales.
- **Alternative hypothesis:** For each pair, mean sales differ.

## Methodology
- **Unit of analysis: location.** Weekly sales were summed to one total per location, so each
  location counts as a single observation (n = 43–47 per promotion), avoiding inflated sample
  sizes from treating repeated weekly measurements as independent.
- **Target metric:** Total sales per location over the 4-week promotion cycle — the clearest
  read on which promotion actually moved revenue by the end of the test window.
- **Statistical test:** Pairwise two-sample t-tests (Promotion 1 vs. 2, 1 vs. 3, 2 vs. 3), as
  specified in the project brief.
- **Multiple comparisons:** Running three tests increases the chance of a false positive
  (Type I error), so this analysis uses a **99% confidence level** (α = 0.01) instead of the
  conventional 95%.

## Key Findings

### Promotion Summary

| Promotion | Sample Size (n) | Mean Sales ($k) | Std. Dev. ($k) |
|---|---|---|---|
| 1 | 43 | 232.40 | 64.11 |
| 2 | 47 | 189.32 | 58.03 |
| 3 | 47 | 221.46 | 65.49 |

### Promo 1 vs. Promo 2
Difference in means = $43.08k, SE = 12.93, **p = 0.001** — statistically significant at 99% confidence.
**Reject the null hypothesis** — Promo 1 outperforms Promo 2.

![Promo 1 vs Promo 2](images/promo1_vs_promo2.png)

### Promo 1 vs. Promo 3
Difference in means = $10.94k, SE = 13.67, **p = 0.430** — not statistically significant.
**Fail to reject the null hypothesis** — no meaningful difference detected between Promo 1
and Promo 3.

![Promo 1 vs Promo 3](images/promo1_vs_promo3.png)

### Promo 2 vs. Promo 3
Difference in means = −$32.14k, SE = 12.76, **p = 0.014** — not statistically significant at
the 99% confidence level (though it would be at the conventional 95% level).
**Fail to reject the null hypothesis.**

![Promo 2 vs Promo 3](images/promo2_vs_promo3.png)

*Charts generated with Evan Miller's two-sample t-test calculator, where "d" denotes the
difference in means.*

## Recommendation
**Promotion 1** drove statistically significantly more sales than Promotion 2 (p = 0.001) and was statistically indistinguishable from Promotion 3 (p = 0.43). That makes it the only promotion with a confirmed advantage, and the best-supported choice to scale to additional locations or future time periods. Promotion 3 showed borderline support over Promotion 2 (p = 0.014), but that gap doesn't clear the 99% confidence threshold, so it shouldn't be treated as a confirmed effect. **Promotion 2 had the lowest mean sales** and is not recommended for further rollout without a redesign; Promotion 3 remains a reasonable fallback when Promotion 1 isn't available.

## Queries
All SQL queries are in the `/queries` folder:

| File | Purpose |
|---|---|
| `queries/promo_summary_stats.sql` | Mean, standard deviation, and sample count by promotion group |
| `queries/promo_total_sales_by_location.sql` | Total sales aggregated by location and promotion, feeding the pairwise t-tests |

## Tools
SQL in BigQuery (aggregation and summary statistics), Google Sheets (organizing query
results), and [Evan Miller's two-sample t-test calculator](https://www.evanmiller.org/ab-testing/t-test.html)
for the t-tests and confidence-interval charts, at a 99% confidence level.

## Limitations
- **Market size and store age were not controlled for.** Promotions were randomly assigned to locations, but the analysis did not account for market size or store age, which may explain some of the sales variation. A follow-up could compare promotions within each market size.
- **Conservative threshold.** The 99% confidence level reduces false positives across three comparisons, but it may miss modest real differences. The Promotion 2 vs. 3 gap (p = 0.014) would be significant under a Bonferroni-corrected 95% threshold and warrants further testing.
- **Sales, not profit.** The test measured total sales only; promotion costs and margins were not included, so the highest-sales promotion is not necessarily the most profitable.
- **Short time window.** Results reflect a 4-week cycle and may not hold over longer periods.
- **Pairwise tests only.** No overall one-way ANOVA was run before the pairwise comparisons. An ANOVA would be the standard first step with three groups and is a natural extension of this analysis.
