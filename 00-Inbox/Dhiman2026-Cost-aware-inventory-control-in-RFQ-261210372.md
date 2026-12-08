---
type: literature
status: inbox
title: "Cost-aware inventory control in RFQ markets"
authors: ["Nalin Dhiman", "Kritika Thakur"]
year: 2026
venue: "arXiv physics.soc-ph (2612.10372)"
url: https://arxiv.org/abs/2612.10372
pdf_url: https://arxiv.org/pdf/2612.10372
pdf: 00-Inbox/papers/Dhiman2026-Cost-aware-inventory-control-in-RFQ-261210372.pdf
swept: 2026-12-08
posted: 2026-12-07
origin: daily sweep script
relevance: medium
tags: [execution, options]
---

# Cost-aware inventory control in RFQ markets

## Abstract (verbatim from arXiv)
Inventory intervention links a dealer's current exposure to future quoting opportunities and trading costs. We develop a self-financing framework that treats inventory as a controlled walker and evaluates partial exchange resets through continuation values. We then isolate the contribution of the intervention rule by matching predictive information, quote-price rules, parameter packages, and admissible inventory against a conventional basis-aware band. The prospectively specified synthetic study uses an offline RFQ execution engine, equal 24-package tuning budgets, independent validation, two held-out opponent structures, and \FinalPaths{} independent price/customer paths. Across \FinalSessions{} policy executions, the primary mean PnL is \PrimaryBandMean{} for the conventional controller and \PrimaryResetMean{} for the reset controller. The paired difference is \PrimaryGap{} currency units per session, with a stratified path-bootstrap 95\% interval [\PrimaryLow{}, \PrimaryHigh{}]. The conventional controller earns more mean PnL in this comparison, while the reset controller pays lower fees, carries lower squared inventory and loading-exposure proxies, and achieves a less negative descriptive fifth PnL percentile. The analysis derives the self-financing reduction, finite-model improvement conditions, Brownian diagnostic costs, and conditional response bounds. By retaining earlier positive comparisons alongside the matched-package results, the study shows how parameter selection and exposure affect the interpretation of apparent reset gains. The resulting benchmark provides a reproducible way to distinguish intervention performance from advantages elsewhere in the trading policy.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Optimal Execution (Almgren-Chriss)]], [[Gamma Exposure and Dealer Hedging]].
