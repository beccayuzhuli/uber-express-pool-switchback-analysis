# Causal Inference in Marketplace Experimentation: Uber Express POOL

This project applies causal inference and hypothesis testing to analyze Uber's Boston switchback experiment, evaluating whether increasing the maximum rider wait time from 2 to 5 minutes improves marketplace efficiency without degrading customer experience.

---

## Background

Uber ran a switchback experiment in Boston in early 2018 as part of the Express POOL product launch. Every 160 minutes, the matching algorithm alternated between a 2-minute (control) and 5-minute (treatment) maximum wait time. The central question: does longer waiting improve cost efficiency enough to justify the potential increase in rider cancellations?

---

## Analysis Overview

### Experiment Design Comparison
Contrasts Uber's three experiment types and explains when each is appropriate:
- **User-level A/B tests** — randomization at the individual level; ideal for UI/feature tests
- **Switchback experiments** — randomization over time within a single market; ideal for marketplace-wide interventions
- **Synthetic control experiments** — randomization at the city level; ideal for measuring product-level market impact

### Sequencing of Experiments
Explains why Uber launched the 12-city synthetic control experiment (product-level) before the Boston switchback (parameter-level). The product must be validated before its parameters are optimized — running both simultaneously would make it impossible to separate the effect of the product itself from the effect of the wait-time parameter.

### Hypothesis Testing on Switchback Data
Formal statistical analysis of the Boston switchback dataset across two key metrics:

- **Cancellation rate** — customer experience proxy
- **Driver payout per trip** — unit cost / efficiency proxy

Two testing approaches:

1. **Welch one-sided t-test** — transparent first-pass test; robust to unequal variances across conditions
2. **OLS regression with fixed effects + clustered standard errors** — controls for day-of-week and within-day time patterns; clusters SEs by date to account for shared demand shocks (weather, events, traffic)

Analysis is stratified by **commute vs. non-commute hours**, revealing asymmetric effects: the 5-minute wait reduces costs significantly in off-peak periods but shows no statistically significant cost benefit during rush hours.

### Decision Recommendation
Recommends against breaking the 5-week moratorium on the 12-city launch experiment mid-study. Key reasons:
- Boston results may not generalize across cities with different demand patterns and rider density
- Changing wait time mid-experiment confounds product-level and parameter-level effects, invalidating causal identification
- The disciplined approach: complete the freeze, collect clean baseline data, then run a targeted follow-up to optimize wait time with explicit guardrails (e.g., stop-loss thresholds on cancellations)

---

## Methods & Tools

- **Python** (Pandas, NumPy, Matplotlib, SciPy, Statsmodels)
- **Hypothesis Testing** — Welch one-sided t-test
- **OLS Regression** — with day-of-week and within-day block fixed effects
- **Clustered Standard Errors** — clustered by date
- **Exploratory Data Analysis** — descriptive statistics, boxplots, distribution comparison
- **Switchback Experiment Design** — 160-minute time block as unit of observation
