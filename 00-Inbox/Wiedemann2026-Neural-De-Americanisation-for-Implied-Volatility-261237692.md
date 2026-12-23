---
type: literature
status: inbox
title: "Neural De-Americanisation for Implied Volatility"
authors: ["Ruben Wiedemann", "Antoine Jacquier", "Lukas Gonon"]
year: 2026
venue: "arXiv q-fin.CP (2612.37692)"
url: https://arxiv.org/abs/2612.37692
pdf_url: https://arxiv.org/pdf/2612.37692
pdf: 00-Inbox/papers/Wiedemann2026-Neural-De-Americanisation-for-Implied-Volatility-261237692.pdf
swept: 2026-12-23
posted: 2026-12-22
origin: daily sweep script
relevance: medium
tags: [microstructure, options]
---

# Neural De-Americanisation for Implied Volatility

## Abstract (verbatim from arXiv)
De-Americanisation estimates the early-exercise premium in American option quotes to obtain pseudo-European prices for implied volatility surface construction. The classical procedure fits a separate constant volatility to each contract and requires repeated numerical American pricing within a carry estimation loop. In theory, a shared local volatility function accounts for the smile and term structure when valuing early exercise, but its calibration entails a coupled, computationally demanding, and ill-conditioned inverse problem. We propose a neural approach that directly learns the map from an American option chain to pseudo-European implied volatilities and residual carry under this local volatility assumption. We formulate a prior for American option chains by combining a generative volatility surface model learned from historical market data with samplers for interest rate and carry curves, discrete dividends, and bid-ask quotes. A transformer trained on this prior approximates marginal posterior quantiles of implied volatility and carry. After training, the transformer de-Americanises a real option chain in a single forward pass. On out-of-sample 2025 chains across nineteen US equities, over 99% of contracts reprice inside the quoted spread. On near-the-money Puts beyond three months, where assuming constant volatility introduces the largest bias, this share is 98%, compared with 88% under the classical procedure. At the same time, inference on CPU is more than an order of magnitude faster, by moving numerical American pricing to offline training data generation.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Implied Volatility Surface Dynamics]], [[Bid-Ask Spread Decomposition]].
