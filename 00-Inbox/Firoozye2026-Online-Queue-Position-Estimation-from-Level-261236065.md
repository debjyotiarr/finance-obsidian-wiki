---
type: literature
status: inbox
title: "Online Queue-Position Estimation from Level-2 Order Books Using Level-3 Supervision"
authors: ["Nick Firoozye", "Philip Treleaven"]
year: 2026
venue: "arXiv q-fin.TR (2612.36065)"
url: https://arxiv.org/abs/2612.36065
pdf_url: https://arxiv.org/pdf/2612.36065
pdf: 00-Inbox/papers/Firoozye2026-Online-Queue-Position-Estimation-from-Level-261236065.pdf
swept: 2026-12-23
posted: 2026-12-22
origin: daily sweep script
relevance: high
tags: [execution, hft, intraday, orderbook]
---

# Online Queue-Position Estimation from Level-2 Order Books Using Level-3 Supervision

## Abstract (verbatim from arXiv)
Passive limit-order execution depends on the volume resting ahead in the price-level queue, which is exact in order-by-order (Level-3, L3) feeds but unobservable in aggregated depth-by-price (Level-2, L2) feeds. Existing L2 backtesters and execution engines either assume fixed heuristics based on queue fraction or ignore cancellations altogether. We cast L2 queue-position tracking as an online estimation problem supervised by L3 ground-truth labels via sequential imitation learning (DAgger), subject to an $O(1)$ per-event, sub-microsecond latency budget. Using the formally verified Rocq/OCaml matching engine of the Verified Market Simulator (Litchev et al., 2026) to reconstruct exact L3 queue states, we evaluate the approach across 71 US equities (balanced across large-, mid-, and small-tick regimes) and CME E-mini S&P 500 (ES) futures. We show that a single L2-observable signal---matching a cancellation's size against recent additions at the level, which identifies fleeting orders behind the resting order---drives most of the accuracy gain over fixed rules. Weighting the training loss by queue-position impact $d/(Q-s)$ resolves the misalignment between cancel classification and position tracking, cutting median position error across the 71-stock panel from 6.57% (best fixed rule) to 2.98%, with a 0.0550 Brier score on non-boundary interior cancellations. We also document how fixed-depth truncation (L10) induces spurious non-FIFO execution appearances when intraday range exceeds visible depth, and quantify how snapshot coalescing (1--100 ms) degrades size-matching accuracy.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Limit Order Book Shape as Signal]], [[Queue Position Value]], [[Optimal Execution (Almgren-Chriss)]], [[Latency Arbitrage]], [[Intraday Momentum]].
