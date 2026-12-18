# retail-growth-slowdown-analysis
Why retail revenue growth slowed and how to grow it again: cohort and RFM analysis on a simulated dataset (Python).
# Why Retail Growth Slowed: Customer & Growth Analysis

**Role:** Customer & Growth Analyst  |  **Tools:** Python (pandas, matplotlib), cohort and RFM analysis
**Author:** Bilal Ahmad

## The question
Revenue is still growing, but each year it adds less. Find out why, and show how to grow it again, mainly from customers the business already has.

> The dataset is **simulated** for practice. It is not real company data.

## The data
- 20,350 customers (signup dates from 2019) and 203,258 orders (Jan 2024 to Oct 2026)
- Real-world mess on purpose: missing values, blank signup dates, inconsistent entries. All cleaned before analysis.

## What I found
Every finding is tagged: **Proven** (shown in the data), **Likely** (fits the data, not fully tested) or **Unknown**.

| Finding | Status |
|---|---|
| Revenue (Jan to Oct) grew +10.8% in 2025 but only +7.7% in 2026 | Proven |
| Most of the slowdown sits in Jun to Aug (+14.4% down to +6.3%); Jan to May is steady | Proven |
| New customers who ordered grew +15%, then only +1.8%; customers who left grew +17% | Proven |
| Older customers (signed up 2019 to 2023) bring less revenue every year; newer sign-ups fill the gap, by less each year | Proven |
| Order value is about the same for every group; revenue differs because of **how often** people order | Proven |
| Two RFM groups (Champions, Loyal but cooling) bring 68% of retention revenue from 40% of customers | Proven |
| Leavers had slightly more delivery problems and support contacts (small gap) | Likely |
| Customers who joined via Deal Promos leave most (26% vs 17% for Referral) | Likely |
| Why customers stop ordering | Unknown |

## What I recommend
1. **Keep them ordering:** order reminder for "Loyal but cooling" customers at about day 70 (upper estimate +320K if they ordered like Champions).
2. **Win them back:** contact valuable customers silent 100 to 200 days first, then the 824 silent 200+ days (they brought 1.08M so far).
3. **Sell more per order:** offer Electronics to the ~2,050 top-group customers who never bought it (effect unknown).
4. **Better new customers:** check Deal Promos sign-up quality, lean on Referral.

**Test before spending:** contact half of a group, leave the other half alone, compare orders after 60 to 90 days.

## Limits
- Revenue only. There is no cost data, so no profit figures.
- Simulated data: order value is almost equal everywhere, real shops vary more.
- Estimates are upper limits, not promises. Nobody has tested the ideas yet.

## Files
- `Retail_Growth_Report_screen.pdf`: the full report, 16:9 for screens
- `Retail_Growth_Report_print_A4.pdf`: same report, A4 for printing
- `pages/`: each report page as a PNG
- `notebook/`: analysis code (add your notebook here)

## Contact
dataandbusinessanalyst44@gmail.com  |  [LinkedIn](https://linkedin.com/in/bilal-ahmad-b0a1893b6)  |  [GitHub](https://github.com/bilaldataanalytics39-prog)
