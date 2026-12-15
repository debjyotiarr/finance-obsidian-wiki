---
type: literature
status: inbox
title: "Passive-Action Residual Flow Matching for Agent-Responsive Limit Order Book Simulation"
authors: ["Ximan Sun", "Yanhui Ren", "Zhipeng Cao"]
year: 2026
venue: "arXiv cs.LG (2612.19711)"
url: https://arxiv.org/abs/2612.19711
pdf_url: https://arxiv.org/pdf/2612.19711
pdf: 00-Inbox/papers/Sun2026-Passive-Action-Residual-Flow-Matching-for-261219711.pdf
swept: 2026-12-15
posted: 2026-12-12
origin: daily sweep script
relevance: high
tags: [orderbook]
---

# Passive-Action Residual Flow Matching for Agent-Responsive Limit Order Book Simulation

## Abstract (verbatim from arXiv)
A limit order book simulator may need to support new order sizes after its no-action dynamics have been calibrated. We introduce Passive-Action Residual Flow Matching (PAR-FM), which generates a stochastic no-action trajectory and an action-dependent deviation from the same market history and initial noise. An action gate allows the response model to be updated while the passive generator stays fixed. In ABIDES, we adapt pretrained models to four previously unseen market-order sizes and evaluate their responses against paired simulator outcomes. With 128 adaptation contexts, updating only the PAR-FM adapter gives a normalized new-action mean absolute error of 0.4788 and zero no-action drift. Fully updating a joint conditional flow model gives a lower error of 0.4707 and a drift of 0.3236. Across three adaptation budgets, PAR-FM reduces its own pre-adaptation error by 10.7--13.7\%. In a separate ABIDES label-fraction study, the joint model has lower error at 1--25\% supervision. On LOBench-derived snapshots and FI-2010, we evaluate passive fidelity and train action responses using prescribed behavioral constraints. These public-data diagnostics measure how the model behaves under those constraints. The paired ABIDES experiments quantify response accuracy within the specified simulator.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Limit Order Book Shape as Signal]].
