---
type: literature
status: inbox
title: "One Order, One Vote: How GRPO's Reward Normalization Reweights an Execution Desk, Measured Exactly"
authors: ["Nilay Tiwari"]
year: 2026
venue: "arXiv q-fin.TR (2612.09851)"
url: https://arxiv.org/abs/2612.09851
pdf_url: https://arxiv.org/pdf/2612.09851
pdf: 00-Inbox/papers/Tiwari2026-One-Order-One-Vote-How-GRPO-261209851.pdf
swept: 2026-12-08
posted: 2026-12-06
origin: daily sweep script
relevance: high
tags: [execution, market-making]
---

# One Order, One Vote: How GRPO's Reward Normalization Reweights an Execution Desk, Measured Exactly

## Abstract (verbatim from arXiv)
Reinforcement learning is widely used in quantitative finance, from execution and market making to hedging and LLM agents. Group Relative Policy Optimization (GRPO) standardizes rewards within each training instance before every update. We show that this default quietly changes what a trading desk optimizes. An execution desk cares about total, dollar-weighted cost, so large and risky orders should dominate training. GRPO's update is invariant to each order's cost scale: every order gets one vote, resembling inverse-volatility (naive risk-parity) weighting. We make this precise in the Almgren-Chriss model of optimal execution, where the expected cost, gradient, variance, and optimal schedule are available in closed form. In a noise-free benchmark where one schedule model serves every order, the exact GRPO limit costs the desk 5.0% more than its optimum, and trained GRPO raises total risk-adjusted execution cost by 12.7% (95% CI 4.6-19.6%) relative to an unbiased estimator (RLOO). The loss falls on the three most urgent orders, which carry half of the desk's cost, while the average order does no worse. The theory identifies which orders pay (correlation 0.998, or 0.993 without the three largest losers). Its prediction holds at practical group sizes, though trained GRPO overshoots it on the most urgent orders. With market price noise, the effect shrinks to +2.1% (not significant), consistent with the exact prediction of +2.6%. Normalizing once across the whole book removes the effect, and pass/fail execution benchmarks largely neutralize it. Whether execution quality is judged per order or per dollar is a business decision; it should not be made silently by an optimizer default.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Market Maker Inventory Control]], [[Optimal Execution (Almgren-Chriss)]].
