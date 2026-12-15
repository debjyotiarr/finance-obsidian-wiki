---
type: literature
status: inbox
title: "Probabilistic mid-price forecasting with relative order book representations"
authors: ["Peiguang Zhang", "Heping Fang", "Peng Yang"]
year: 2026
venue: "arXiv q-fin.TR (2612.21695)"
url: https://arxiv.org/abs/2612.21695
pdf_url: https://arxiv.org/pdf/2612.21695
pdf: 00-Inbox/papers/Zhang2026-Probabilistic-mid-price-forecasting-with-relative-261221695.pdf
swept: 2026-12-15
posted: 2026-12-14
origin: daily sweep script
relevance: high
tags: [microstructure, orderbook]
---

# Probabilistic mid-price forecasting with relative order book representations

## Abstract (verbatim from arXiv)
Probabilistic mid-price forecasting guides liquidity provision, yet differing price scales, depth, and static-quote rates complicate calibration across stocks. Existing workflows either leak unit mismatch or collapse spreads under adaptive scaling, while models entangle coordinates with bilateral history. To separate both effects, the Relative-state Limit Order Book predictor (RelaLOB) pairs relative coordinates with window attention and a bid-ask branch. Controlled ablations and score decompositions across six Shanghai panels show RelaLOB beats z-scores and individual benchmarks mostly by calibrating movement activity. Depth shares remain informative on static quotes, whereas branch gains favor training stocks and quieter sessions over 33 days. Contrasting NASDAQ regimes bound these mechanisms: static one-tick books favor linear logit, while wider spreads and slower clocks leave RelaLOB calibrating only activity. Forecasters should therefore match complexity to quote dynamics, separate movement from direction, and apply relative inputs to risk monitoring.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Limit Order Book Shape as Signal]], [[Bid-Ask Spread Decomposition]].
