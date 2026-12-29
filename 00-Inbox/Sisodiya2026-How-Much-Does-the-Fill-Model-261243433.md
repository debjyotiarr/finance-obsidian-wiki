---
type: literature
status: inbox
title: "How Much Does the Fill Model Matter? Fill Realism, Volume Matching and Placebo Tests in Market-Making Simulations on Binance Perpetuals"
authors: ["Anand Sisodiya"]
year: 2026
venue: "arXiv q-fin.TR (2612.43433)"
url: https://arxiv.org/abs/2612.43433
pdf_url: https://arxiv.org/pdf/2612.43433
pdf: 00-Inbox/papers/Sisodiya2026-How-Much-Does-the-Fill-Model-261243433.pdf
swept: 2026-12-29
posted: 2026-12-27
origin: daily sweep script
relevance: high
tags: [market-making, orderbook]
---

# How Much Does the Fill Model Matter? Fill Realism, Volume Matching and Placebo Tests in Market-Making Simulations on Binance Perpetuals

## Abstract (verbatim from arXiv)
Backtests of passive market making depend on their fill model and on the baseline they are compared with. Using Tardis five-level order-book snapshots and trades for Binance perpetual futures, we show that a depth-imbalance quote-skewing rule looks profitable for BTCUSDT under a naive fill model (+341 USDT on five held-out days) but loses about 191 USDT once quotes are tick-aware and queue position is modelled. A volume-matched control shows that most of the gain over a vanilla quoter comes from trading less. In two frozen tests on BTCUSDT and ETHUSDT, an improvement over this control was not confirmed for both assets jointly. A third frozen test, on SOLUSDT, BNBUSDT, XRPUSDT and DOGEUSDT, supported a pooled improvement of 0.108 bps per fill. However, a time-shifted placebo signal reproduces about 80% of this improvement. An exploratory decomposition traces most of the placebo effect to signal-dependent widening, while skewing alone shows a small signal-specific improvement of about 0.028 bps per fill. All realistic specifications we tested lose money at zero fee. We recommend reporting fill-model sensitivity, volume-matched baselines and placebo signals.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Market Maker Inventory Control]], [[Queue Position Value]].
