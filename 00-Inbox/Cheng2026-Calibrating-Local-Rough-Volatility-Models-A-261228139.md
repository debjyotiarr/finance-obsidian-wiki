---
type: literature
status: inbox
title: "Calibrating Local Rough Volatility Models: A Lifted Optimal-Transport Formulation Solved by Neural Operators"
authors: ["Liexin Cheng", "Xue Cheng", "Shuaiqiang Liu"]
year: 2026
venue: "arXiv q-fin.CP (2612.28139)"
url: https://arxiv.org/abs/2612.28139
pdf_url: https://arxiv.org/pdf/2612.28139
pdf: 00-Inbox/papers/Cheng2026-Calibrating-Local-Rough-Volatility-Models-A-261228139.pdf
swept: 2026-12-18
posted: 2026-12-17
origin: daily sweep script
relevance: low
tags: []
---

# Calibrating Local Rough Volatility Models: A Lifted Optimal-Transport Formulation Solved by Neural Operators

## Abstract (verbatim from arXiv)
We develop a method for repeatedly calibrating local stochastic volatility models to European option prices using rough Heston as a reference model. A finite-factor Markovian approximation of the rough variance dynamics leads to a semimartingale optimal transport problem with option prices as equality constraints and deviations from the reference characteristics as a cost. We derive the dual Hamilton-Jacobi-Bellman equation and an explicit feedback formula for the optimal spot variance. A physics-informed DeepONet learns the family of dual solutions offline. Differentiating the learned operator with respect to the dual variables gives a pricing map that can be reused as quotes change. We test the method on model-generated quotes for local Heston and three- and five-factor local lifted Heston models. Independent simulations of the recovered models indicate good agreement with target option prices across a range of parameter regimes.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
