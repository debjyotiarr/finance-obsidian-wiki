---
type: literature
status: inbox
title: "Adverse Selection and Fill Timing in Limit Orders: A Dynamic Competing-Risks Framework"
authors: ["Chun Hin Cheung", "Guanqiao Feng", "Shravanth Srinivas", "Bhiksha Ramakrishnan"]
year: 2026
venue: "arXiv q-fin.TR (2612.12087)"
url: https://arxiv.org/abs/2612.12087
pdf_url: https://arxiv.org/pdf/2612.12087
pdf: 00-Inbox/papers/Cheung2026-Adverse-Selection-and-Fill-Timing-in-261212087.pdf
swept: 2026-12-09
posted: 2026-12-07
origin: daily sweep script
relevance: high
tags: [execution, market-making, orderbook]
---

# Adverse Selection and Fill Timing in Limit Orders: A Dynamic Competing-Risks Framework

## Abstract (verbatim from arXiv)
Passive limit order execution exposes traders to adverse selection: informed counterparties fill orders just before unfavorable price moves. Prior work models fill timing or toxicity separately, and dominant Transformer-based approaches incur $O(L^{2})$ re-evaluation cost prohibitive for live order management. We present a dynamic competing-risks survival framework that jointly models when an order fills and whether the fill will be adversely selected, re-evaluating both as the limit order book updates. Within this framework, we compare four sequence encoders: GRU, Transformer, GRU-Transformer, and Mamba. All improve fill-timing discrimination substantially over an uninformed baseline, while toxicity detection proves horizon-dependent: gains are large at short markout horizons and vanish where a long horizon coincides with a scarce toxic class. No encoder leads on both objectives. The linear-time Mamba encoder is the strongest operational candidate: it is fastest at the small batch sizes characteristic of live order management, and in a passive-order backtest it delivers the largest reduction in toxic cost.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Limit Order Book Shape as Signal]], [[Adverse Selection]], [[Optimal Execution (Almgren-Chriss)]].
