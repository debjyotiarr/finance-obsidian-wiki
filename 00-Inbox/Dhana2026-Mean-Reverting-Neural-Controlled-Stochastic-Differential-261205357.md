---
type: literature
status: inbox
title: "Mean-Reverting Neural Controlled Stochastic Differential Equations for Financial Volatility Forecasting"
authors: ["Sayan Dhana", "Aryan Bhambub", "Selvaraju Natarajana"]
year: 2026
venue: "arXiv cs.LG (2612.05357)"
url: https://arxiv.org/abs/2612.05357
pdf_url: https://arxiv.org/pdf/2612.05357
pdf: 00-Inbox/papers/Dhana2026-Mean-Reverting-Neural-Controlled-Stochastic-Differential-261205357.pdf
swept: 2026-12-04
posted: 2026-12-03
origin: daily sweep script
relevance: low
tags: []
---

# Mean-Reverting Neural Controlled Stochastic Differential Equations for Financial Volatility Forecasting

## Abstract (verbatim from arXiv)
Financial volatility forecasting remains challenging due to volatility persistence, nonstationarity, and abrupt market fluctuations. Existing structured neural stochastic differential equations (SDEs) incorporate observations through learned transformations rather than directly using changes in the observed path to drive latent dynamics. We propose a mean-reverting neural controlled stochastic differential equation (ReC-SDE) that decomposes the latent drift into learnable coordinate wise mean reversion and an observation path controlled neural term, while retaining multiplicative latent diffusion. This decomposition enables direct responses to observed fluctuations while counteracting excessive latent state growth. We further introduce a heteroskedastic extension (HReC-SDE) with a novel variance augmented diffusion mechanism that decouples the overall magnitude of stochastic variation from its coordinate-wise modulation. The mechanism combines a positive stochastic variance process motivated by continuous time GARCH diffusion limits with bounded state-dependent diffusion. Under stated assumptions, we establish finite horizon well-posedness, variance positivity, dissipativity, and initial-state perturbation bounds, together with almost sure exponential stability of ReC-SDE under stronger conditions. The proposed models achieve the two lowest mean squared errors across all evaluated financial volatility series and the best average performance ranks. HReC-SDE achieves the lowest QLIKE on most series. Ablation experiments demonstrate the effectiveness of the architectural components, while additional evaluations show the point-forecasting advantages of ReC-SDE across varying forecast horizons and missing observation settings.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
