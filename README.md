# A/B Testing Analysis — Module 2 Sprint 2 | Turing College

This project contains two A/B test analyses completed as the final assignment of Module 2 Sprint 2 at Turing College. Each analysis follows the same structure: goal definition, metric selection, SRM check, statistical testing, and a final recommendation.

For a Fast Food Marketing Campaign there is a Dashboard linked as PDF. Interactive version is available on Looker Studio (now called Data Studio) via the links below:

- **Fast Food Marketing Campaign Dashboard:** https://datastudio.google.com/reporting/d834e3d0-f5b5-4202-bf9b-32e33332b0ce

---

## Notebook 1: Fast Food Marketing Campaign

**Dataset:** [Kaggle — WA Marketing Campaign](https://www.kaggle.com/datasets/chebotinaa/fast-food-marketing-campaign-ab-test)

**File:** `Marketing_AB_test.ipynb`

### Context
A fast-food chain plans to add a new item to its menu and is testing three different marketing campaigns across randomly selected markets to determine which drives the highest sales. Weekly sales were recorded over four weeks across locations of different market sizes (Small, Medium, Large).

### Target Metric
**Mean SalesInThousands per promotion group.** Since market size is a confounding variable (larger markets generate more sales by default), the analysis is stratified by market size. Small markets are excluded due to insufficient sample size (< 30 observations per group).

### Statistical Test Used
**Two-sample independent t-test (one-tailed, Welch's correction)** — chosen because we are comparing continuous means from sample data without knowledge of population standard deviation. One-tailed because the goal is to determine which promotion generates *higher* sales, not just whether a difference exists. Welch's correction is applied to account for unequal variances between groups.

Confidence intervals are computed both analytically (using Welch's degrees of freedom) and via bootstrap (10,000 iterations) for the P1 vs P3 pair to validate robustness.

### Key Findings

**Medium markets (n = 320):**
| Comparison | Treatment Effect | p-value | 95% CI | Conclusion |
|------------|-----------------|---------|--------|------------|
| P1 vs P2 | +8.35k | < 0.001 | entirely positive | P1 > P2 ✅ |
| P1 vs P3 | +2.20k | 0.0247 | entirely positive | P1 > P3 ✅ |
| P3 vs P2 | +6.15k | < 0.001 | entirely positive | P3 > P2 ✅ |

Ranking in Medium markets: **P1 > P3 > P2**. Note: the P1 vs P3 CI starts close to zero, meaning the practical advantage of P1 over P3 could be small (~$100 in the worst case).

**Large markets (n = 168):**
| Comparison | Treatment Effect | p-value | 95% CI | Conclusion |
|------------|-----------------|---------|--------|------------|
| P1 vs P2 | positive | < 0.05 | entirely positive | P1 > P2 ✅ |
| P3 vs P1 | +1.97k | 0.25 | crosses zero | No significant difference ❌ |
| P3 vs P2 | positive | < 0.05 | entirely positive | P3 > P2 ✅ |

In Large markets, P1 and P3 are statistically equivalent — neither can be proven superior to the other.

### Recommendation
**Promotion 1 is the recommended campaign overall.** It is the winner in Medium markets (the largest and most data-rich segment) and is statistically tied with Promotion 3 in Large markets — meaning there is no segment where Promotion 3 is proven superior. Promotion 2 is consistently the weakest performer and can be eliminated. If the company operates primarily in Large markets, further testing with a larger sample is advised before a definitive choice between P1 and P3.

---

## Notebook 2: Cookie Cats — Mobile Game Gate Placement

**Dataset:** [Kaggle — Cookie Cats](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats)

**File:** `Cookies_vs_Cats.ipynb`

### Context
Cookie Cats is a mobile puzzle game by Tactile Entertainment. The game contains gates that force players to wait or make an in-app purchase before continuing. This A/B test examines what happens when the first gate is moved from level 30 (control: `gate_30`) to level 40 (treatment: `gate_40`). 90,189 players were randomly assigned to one of the two groups upon installing the game.

### Target Metrics
Two complementary binary retention metrics are tested:
- **retention_1**: Did the player return 1 day after installing? (short-term engagement)
- **retention_7**: Did the player return 7 days after installing? (long-term engagement)

### Statistical Test Used
**Chi-square test of independence** — chosen because both metrics are binary (True/False per player). The binomial test was rejected as it tests a single proportion against a fixed reference value, which is not our case. The chi-square test evaluates whether retention outcome is independent of group membership. For confidence intervals, we use the z-based formula for difference in proportions (z = 1.96 for 95% CI), justified by the very large sample size (90k+ observations). Bootstrap CI is also computed for retention_1 to validate the analytical result.


### Key Findings

**SRM note:** A statistically significant imbalance was detected (p = 0.008). Results should be interpreted with caution.

| Metric | Treatment Effect | p-value | 95% CI | Conclusion |
|--------|-----------------|---------|--------|------------|
| retention_1 | +0.59% | 0.076 | [-0.06%, +1.24%] crosses zero | Not significant ❌ |
| retention_7 | +0.82% | < 0.05 | entirely positive | gate_30 > gate_40 ✅ |


### Recommendation
**Keep the gate at level 30.** While the effect on 1-day retention is inconclusive, gate_30 produces a statistically significant improvement in 7-day retention — the more meaningful metric for long-term player engagement. There is no evidence that moving the gate to level 40 benefits the player or the business. The counterintuitive result (earlier gate = higher retention) may be interpreted by the following idea: forcing an earlier pause may increase the desire to return.

---

## Project Structure

```
.
├── Marketing_AB_test.ipynb        # Fast Food Campaign analysis
├── Cookies_vs_Cats.ipynb          # Cookie Cats analysis
├── WA_Marketing-Campaign.csv      # Fast Food dataset
├── cookie_cats.csv                # Cookie Cats dataset
├── Fast_Food_Marketing.pdf        # Fast Food dashboard (PDF)
└── README.md
```

## Dependencies

```
pandas
numpy
scipy
statsmodels
matplotlib
```
