---
type: literature
status: inbox
title: "Option Pricing and Market Calibration of Merton-Garman Stochastic Volatility via Feynman Path Integrals and Neural Surrogates"
authors: ["Cláudia Nunes", "Pedro Teigão"]
year: 2026
venue: "arXiv q-fin.MF (2612.09638)"
url: https://arxiv.org/abs/2612.09638
pdf_url: https://arxiv.org/pdf/2612.09638
pdf: 00-Inbox/papers/Nunes2026-Option-Pricing-and-Market-Calibration-of-261209638.pdf
swept: 2026-12-08
posted: 2026-12-06
origin: daily sweep script
relevance: medium
tags: [market-making, options]
---

# Option Pricing and Market Calibration of Merton-Garman Stochastic Volatility via Feynman Path Integrals and Neural Surrogates

## Abstract (verbatim from arXiv)
We develop a hybrid path-integral and neural-surrogate framework for option pricing and market calibration under the Merton-Garman stochastic volatility model. Building on a Hamiltonian formulation and Feynman path integrals, we derive a semi-analytical pricing method that analytically integrates over the asset-price path, reducing the original path integral to a lower-dimensional numerical problem involving only the stochastic volatility process. We benchmark this approach against standard Monte Carlo simulation and show that, for comparable statistical accuracy, it delivers a 3.7- to 15-fold speedup while reducing memory usage by approximately 50%, with the largest gains for deep out-of-the-money options and long maturities. A systematic sensitivity analysis further reveals how the model parameters shape the implied volatility surface. To accelerate market calibration, we train neural-network surrogates that emulate the pricing operator, replacing computationally expensive forward evaluations with a single network inference while providing closed-form Greeks through automatic differentiation. Applying this framework to sixteen trading days of S&P 500 index option data, we compare four calibration objectives reflecting the priorities of market makers, risk managers, structurers, and exotics desks. We show that the choice of calibration objective materially influences which regions of the implied volatility surface are fitted most accurately. Together, these results demonstrate that combining semi-analytical path-integral pricing with neural surrogates provides a scalable framework for fast option valuation, real-time market calibration, and application-aware fitting of stochastic volatility models.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Market Maker Inventory Control]], [[Implied Volatility Surface Dynamics]].
