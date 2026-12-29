---
type: literature
status: inbox
title: "When Backtests Lie: Execution Assumptions in Learned Market Making"
authors: ["Sunny Zhang", "Katherine Shaw", "Manas Kohli", "Bosco Yu"]
year: 2026
venue: "arXiv cs.LG (2612.42444)"
url: https://arxiv.org/abs/2612.42444
pdf_url: https://arxiv.org/pdf/2612.42444
pdf: 00-Inbox/papers/Zhang2026-When-Backtests-Lie-Execution-Assumptions-in-261242444.pdf
swept: 2026-12-29
posted: 2026-12-26
origin: daily sweep script
relevance: high
tags: [execution, hft, market-making, orderbook]
---

# When Backtests Lie: Execution Assumptions in Learned Market Making

## Abstract (verbatim from arXiv)
Learned market-making policies are judged by replaying historical order books through a simulator, so their reported edge is only as reliable as that simulator's execution model. We study this on 95 sessions of order-by-order (MBO) data for E-mini S&P 500 futures (ES). We pair a learned market model with a simulator that tracks our exact position in each FIFO queue. A single data-feed convention can reverse a backtest's conclusion. The feed prints a fill record for an aggressing order at the trade price before removing it from its old resting price; a queue simulator that treats that record as a resting fill hands our orders phantom fills just as the market moves away. These rare fills (2-5%) are very favourable: a depth-ladder strategy goes from -\$2.3k to +\$4.8k per day, and its edge on a pre-registered holdout from +0.017 to +0.158 ticks per fill. Our simulator and the default L3 FIFO setup of the open-source HftBacktest make the same mistake; after the correction they agree on 99.94% of fills. Under correct execution, no passive ES strategy we tested has positive gross edge, even at 0.1 ms latency, and gradient-boosted trees add no predictive signal over a ridge baseline. A cross-market signal (ES leading Micro E-mini) gives a significant edge per order (+0.046 ticks) that disappears once the policy must hold inventory under a position limit. Across six strategies and four execution models, the execution model alone moves validation edge per fill by up to 0.41 ticks, more than any two strategies differ under one model. Assumptions forced by missing data matter as much as bugs: estimating queue position from L2 data, as any backtester without order IDs must, overstates edge per fill by up to 0.03 ticks on held-out days, as large as the phantom-fill effect. We propose cheap diagnostics for such errors and argue that execution realism, not model capacity, is the binding constraint.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Limit Order Book Shape as Signal]], [[Market Maker Inventory Control]], [[Queue Position Value]], [[Optimal Execution (Almgren-Chriss)]], [[Latency Arbitrage]].
