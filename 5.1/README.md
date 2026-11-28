---
created: 2026-11-28T12:31
updated: 2026-11-28T12:41
---
# Will the Customer Accept the Coupon?

## Project summary

This project explores whether contextual and behavioral information can distinguish customers who accept driving coupons from those who do not. The analysis uses the UCI coupon survey dataset and covers all coupon types, with deeper investigations of bar and coffee-house coupons.

## Data

The dataset contains 12,684 survey observations and 26 fields describing driving context, demographics, prior venue visits, coupon attributes, and whether the respondent accepted the coupon.

## Key questions

- What proportion of drivers accepted a coupon?
- How does acceptance vary across coupon types and temperatures?
- Do repeat bar visitors accept bar coupons more often?
- How do passenger type, age, occupation, marital status, and income affect bar-coupon acceptance?
- How do passenger context, coffee-house frequency, time, and expiration affect coffee-house coupon acceptance?

## How to run

Open [prompt.ipynb](prompt.ipynb) in Jupyter or VS Code, then run all cells. The notebook reads [data/coupons.csv](data/coupons.csv).

## Main findings

- Across all 12,684 observations, 56.8% accepted a coupon.
- Bar coupons had a 41.0% acceptance rate overall.
- Drivers who reported visiting bars three or fewer times per month accepted bar coupons at 37.1%, while drivers visiting bars more than three times per month accepted them at 76.9%.
- A targeted bar-coupon profile of frequent bar visitors, non-kid passengers, and non-widowed drivers accepted at 71.3%, compared with 29.6% for the rest.
- Coffee-house coupons had a 49.9% acceptance rate. Acceptance was highest with friends (59.7%) and lowest when alone (43.8%), although passenger type is descriptive rather than causal.
- Prior coffee-house behavior also mattered: 68.6% of frequent visitors (4-8 monthly) and 65.8% of very frequent visitors (more than 8 monthly) accepted, compared with 18.9% of drivers who never visit.
- Coffee-house acceptance was highest for 10 PM or 10 AM one-day coupons and lowest for 10 PM two-hour coupons. This suggests that timing and expiration interact with receptiveness.

These findings describe survey behavior; they are not causal and should be validated with a controlled campaign before operational use.

## Repository contents

- [prompt.ipynb](prompt.ipynb): completed analysis notebook
- [data/coupons.csv](data/coupons.csv): source dataset
- [README.md](README.md): nontechnical project summary
