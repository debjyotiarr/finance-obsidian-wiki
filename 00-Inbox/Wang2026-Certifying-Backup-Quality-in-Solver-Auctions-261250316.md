---
type: literature
status: inbox
title: "Certifying Backup Quality in Solver Auctions: Optimal Nested Calibration Paths"
authors: ["Wen-Ting Wang"]
year: 2026
venue: "arXiv q-fin.ST (2612.50316)"
url: https://arxiv.org/abs/2612.50316
pdf_url: https://arxiv.org/pdf/2612.50316
pdf: 00-Inbox/papers/Wang2026-Certifying-Backup-Quality-in-Solver-Auctions-261250316.pdf
swept: 2027-01-01
posted: 2026-12-31
origin: daily sweep script
relevance: medium
tags: [auctions, options]
---

# Certifying Backup Quality in Solver Auctions: Optimal Nested Calibration Paths

## Abstract (verbatim from arXiv)
In solver auctions, used by decentralized exchanges such as CoW Protocol, several solvers compete to execute an order. If the best response is not executed, what matters is whether other responses are present and close in quality. The same question arises in dealer requests for quotes and procurement. Response counts do not reveal whether several ranked backups are simultaneously within tolerance of the best response. We define this joint threshold target and certify it from iid calibration profiles by fixed-sequence testing along a nested chain of thresholds, fixed in advance or built from an independent training sample. Every such chain carries the same exact error guarantee, but chains differ in the tolerance they certify. We compare them by the expected weighted tolerance of what is certified, with no cost imputed to a refusal. For general testing orders this depends on joint rejection probabilities. Nesting reduces it to a sum of edge rewards involving single binomial tails, so, for a known content function, the cheapest nested chain is a maximum-weight path found by dynamic programming. The optimality is among nested chains only. The regret of a learned chain vanishes asymptotically when no candidate threshold has content equal to the target; near the target it need not. Learning also uses observations that a prespecified chain could spend on calibration. In post hoc simulation comparisons with fixed staircases calibrated on the full sample, the ranking depends on the design and on the slope of the staircase. An application to historical CoW Protocol auctions illustrates implementation.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Gamma Exposure and Dealer Hedging]], [[Opening and Closing Auctions]].
