---
type: literature
status: inbox
title: "Conditional Extreme Market Risk Forecasting from Intraday Return Curves"
authors: ["Mohamed Chaouch", "Amina Angelika Bouchentouf"]
year: 2026
venue: "arXiv stat.ME (2611.38974)"
url: https://arxiv.org/abs/2611.38974
pdf_url: https://arxiv.org/pdf/2611.38974
pdf: 00-Inbox/papers/Chaouch2026-Conditional-Extreme-Market-Risk-Forecasting-from-261138974.pdf
swept: 2026-12-01
posted: 2026-11-28
origin: daily sweep script
relevance: medium
tags: [intraday, microstructure]
---

# Conditional Extreme Market Risk Forecasting from Intraday Return Curves

## Abstract (verbatim from arXiv)
We develop a semiparametric framework for forecasting extreme conditional Value-at-Risk (VaR) and Expected Shortfall (ES) using intraday return curves rather than daily summary statistics. Under a functional location-scale model, the conditional mean and volatility of next-day returns are estimated by local linear regression, while extreme tail risk is estimated through the Hill estimator and Weissman extrapolation applied to standardized residuals. We establish consistency and asymptotic normality under stationary, ergodic functional processes and show that location and scale estimation is asymptotically negligible relative to the extreme-value step. Monte Carlo experiments confirm that the feasible estimator approaches its oracle counterpart as probability levels become more extreme and tails become heavier, whereas operator estimation remains a significant source of error at moderate levels. A decade-long out-of-sample application to the iShares S&P 500 Value ETF using one-minute bid-ask data shows that the functional model achieves the most accurate unconditional coverage among five competing specifications at the 99.5% level. During market stress, it is the only model passing both conditional coverage and dynamic quantile tests. Its advantage thus lies in the timing rather than the average magnitude of extreme forecasts: GARCH-EVT achieves a lower average joint VaR-ES loss, while the functional model remains conservative in calm markets. These findings highlight the ability of intraday price curves to improve tail-risk forecast dynamics during stress episodes and motivate hybrid specifications combining parametric volatility filters with functional high-frequency information.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Intraday Momentum]], [[Bid-Ask Spread Decomposition]].
