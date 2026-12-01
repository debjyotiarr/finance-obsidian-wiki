---
type: literature
status: inbox
title: "High-Frequency Financial Data for Public Randomness"
authors: ["Silvia Onofri", "Andrey Shternshis", "Stefano Marmi", "Jeremy Clark"]
year: 2026
venue: "arXiv cs.CR (2611.38999)"
url: https://arxiv.org/abs/2611.38999
pdf_url: https://arxiv.org/pdf/2611.38999
pdf: 00-Inbox/papers/Onofri2026-High-Frequency-Financial-Data-for-Public-261138999.pdf
swept: 2026-12-01
posted: 2026-11-28
origin: daily sweep script
relevance: medium
tags: []
---

# High-Frequency Financial Data for Public Randomness

## Abstract (verbatim from arXiv)
A randomness beacon provides cryptographic protocols with a publicly verifiable source of unbiased randomness for tasks such as selection, challenge generation, and auditing. Financial data is an attractive entropy source for such beacons because it is publicly observable, difficult to predict, and, in some markets, generated continuously. Prior work has characterized the entropy in daily stock closing prices, limiting beacon production to once per trading day. We introduce a beacon that draws entropy from trading data across a configurable window of time, and uses an entropy-based circuit breaker to fail when entropy is insufficient. Each trade-to-trade price change contributes one bit, its sign, and we quantify the entropy of each window with a conservative lower bound, keeping a margin against manipulation of the market data. We demonstrate that Binance cryptocurrency trading markets could have enabled a beacon every 5 minutes without failing once across the entire year 2025. Finally, we adapt the security analysis of an existing delay-based beacon protocol to our use case.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
