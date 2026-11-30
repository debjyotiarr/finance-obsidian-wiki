---
type: literature
status: inbox
title: "Expected Shortfall under the Asymmetric Laplace Working Likelihood in Bayesian Quantile Regression"
authors: ["Darshan Giri", "Songfeng Zheng"]
year: 2026
venue: "arXiv q-fin.RM (2611.36770)"
url: https://arxiv.org/abs/2611.36770
pdf_url: https://arxiv.org/pdf/2611.36770
pdf: 00-Inbox/papers/Giri2026-Expected-Shortfall-under-the-Asymmetric-Laplace-261136770.pdf
swept: 2026-11-30
posted: 2026-11-27
origin: daily sweep script
relevance: low
tags: []
---

# Expected Shortfall under the Asymmetric Laplace Working Likelihood in Bayesian Quantile Regression

## Abstract (verbatim from arXiv)
Bayesian quantile regression usually uses an asymmetric Laplace (AL) working likelihood, and it can be used to estimate Value-at-Risk (VaR), the $τ$-quantile of the returns for a small $τ$. Each posterior draw of the AL's location $ω$ and scale $σ$ also gives an expected shortfall (ES), the mean return at or below VaR, which under the AL is $ω-σ/(1-τ)$, so the same fit gives a credible interval for ES. For a continuous distribution ES equals the conditional Value-at-Risk (CVaR), the name we use for its true and historical values. We show that this interval is centred in the wrong place, although the posterior for VaR is centred close to the historical VaR. For daily SPY returns ($n=2512$, $τ=0.05$), the posterior mean VaR is $-0.017353$ against a historical VaR of $-0.017444$, $0.29$ posterior standard deviations away, while the posterior mean ES is $-0.018868$ against a historical CVaR of $-0.028094$, $29.7$ posterior standard deviations away. We trace this to two exact properties of the AL: its lower tail is exponential, so the expected loss beyond VaR is the constant $σ/(1-τ)$, and the fitted $σ$ is the minimised mean check loss, 35% of which comes from the returns below VaR, against 5% under the AL. In a simulation study, 95% credible intervals for ES have coverage 95.9% when the AL is the true model and 0.0% under Gaussian, Student-$t$ and bootstrap designs. We also define a diagnostic $η$, the ratio of the VaR-CVaR gap implied by a fitted AL to the true gap, which needs only the mean, VaR and CVaR of a distribution. It equals $1$ when the returns follow the AL with the same $τ$, is $0.1422$ for SPY and $0.2598$ for Gaussian returns, and is below $1$ for all $492$ series in an S&P 500 cross-section. In a quantile regression with volatility covariates, the realised mean loss beyond VaR is still about six times what the AL implies.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
