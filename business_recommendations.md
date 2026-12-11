# Telco Churn — Executive Summary

**The headline number:** roughly **1 in 4 customers** churn (~26.5%). The analysis points to three drivers and four customer segments, and shows where retention spend will earn back the most.

## Top 3 churn drivers

1. **Short tenure — especially the first 12 months.** Customers with under a year of tenure churn at roughly 50%; customers past four years churn under 10%. Cohen's *d* on tenure is **−0.86 (a large effect)** and the difference is overwhelmingly significant. The first year of life is where the company is hemorrhaging revenue.
2. **Month-to-month contracts.** Month-to-month customers churn at **42.7%**, vs **11.3%** on one-year contracts and **2.8%** on two-year contracts — a 15× spread, confirmed by a chi-square test (p ≈ 7 × 10⁻²⁵⁷). Contract length is the single biggest *controllable* lever the company has.
3. **High monthly bills, fiber-optic plans, and missing protection add-ons.** Churners pay about $13/month more than stayers on average (p < 0.001), fiber customers churn at ~42% versus ~19% for DSL, and the absence of OnlineSecurity / TechSupport is a top predictor in both the logistic regression and the random forest. Premium plans are priced at a level the value story does not yet support.

## Recommended segments to prioritize

K-means surfaced four natural customer groups:

| Segment | Size | Churn rate | Priority |
|---|---|---|---|
| **At-risk newcomers** (short-tenure, month-to-month, fiber) | ~2,700 | **~47%** | **#1 — biggest revenue at stake** |
| **Mid-tier price-sensitive** (moderate-tenure DSL, often month-to-month) | ~700 | ~25% | **#2 — high-leverage, low-cost wins** |
| **High-value loyalists** (long-tenure, two-year fiber, high spend) | ~2,100 | ~15% | **#3 — protect, don't poke** |
| Low-spend phone-only loyalists (no internet, long tenure) | ~1,500 | ~7% | Upsell, not retention |

## Three concrete retention tactics

1. **First-year onboarding program — aimed at At-risk newcomers.** 30-/60-/90-day proactive check-ins for every new fiber customer, with OnlineSecurity and TechSupport bundled free for the first 12 months and a one-month bill credit for accepting a one-year contract migration. This segment alone contributes the majority of all churn; even a 5-point reduction here is worth more than any other initiative in the deck.
2. **Contract-migration campaign — aimed at Mid-tier price-sensitive customers.** A targeted offer of "stay on this same plan for 12 months, get one month free." Month-to-month customers in this segment churn at ~3× the rate of those on annual contracts, so each migration measurably reduces expected churn at very low marginal cost.
3. **Loyalty protection — aimed at High-value loyalists.** Pace price increases carefully, ship a priority-support badge and a free hardware refresh at year three or five, and run NPS follow-ups. This segment is the most profitable in the book; their average monthly spend (~$92) and long tenure mean each defection is the most expensive single loss the company can take.

## Expected business impact

- The retention model (logistic regression, AUC ≈ 0.84) can rank customers by churn probability, letting the retention team **target the riskiest 20–30% of the base** instead of treating everyone equally.
- A modest **5-percentage-point reduction in churn among At-risk newcomers** (from ~47% to ~42%) translates to roughly **130 saved customers per period in this dataset** at an average revenue of ~$74/month — and scales directly with the live customer base.
- Contract migration is essentially **free margin**: every month-to-month customer moved to a one-year plan reduces their churn risk by ~30 percentage points while preserving ARPU.
- The combined effect — front-loaded onboarding plus contract migration plus loyalty protection — is the difference between a 26% baseline churn rate and a realistic mid-teens target.
