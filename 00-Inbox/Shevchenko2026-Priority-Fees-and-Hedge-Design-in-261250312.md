---
type: literature
status: inbox
title: "Priority Fees and Hedge Design in Cross-Venue Arbitrage between Centralized and Decentralized Exchanges"
authors: ["Artem E. Shevchenko", "Yury A. Yanovich"]
year: 2026
venue: "arXiv q-fin.TR (2612.50312)"
url: https://arxiv.org/abs/2612.50312
pdf_url: https://arxiv.org/pdf/2612.50312
pdf: 00-Inbox/papers/Shevchenko2026-Priority-Fees-and-Hedge-Design-in-261250312.pdf
swept: 2027-01-01
posted: 2026-12-31
origin: daily sweep script
relevance: medium
tags: [execution]
---

# Priority Fees and Hedge Design in Cross-Venue Arbitrage between Centralized and Decentralized Exchanges

## Abstract (verbatim from arXiv)
Arbitrage between centralized (CEX) and decentralized (DEX) exchanges is often modelled as if both legs were executed simultaneously at quoted prices. In practice, the CEX leg can be filled immediately, while the DEX leg waits for block inclusion. We study this mismatch in a model where the trader chooses a priority fee and a linear CEX hedge after observing an arbitrage signal. The priority fee changes the confirmation-time distribution and the hedge changes the exposure during the wait. A mean-variance benchmark gives closed-form rules for both controls. The hedge is a projection on the CEX instrument. An interior fee equates marginal gas cost with the value of shorter exposure. When prices have zero drift and execution delays are independent of price shocks, a higher fee shortens exposure to residual risk while leaving the optimal hedge ratio unchanged. For a power-law execution intensity, we derive the threshold below which the trader bids the minimum fee. We illustrate the sensitivity of the fee rule to network conditions using Binance and Uniswap prices and eight historical Ethereum base-fee distributions.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Optimal Execution (Almgren-Chriss)]].
