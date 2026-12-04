---
type: literature
status: inbox
title: "VolSDEFactor: Learning Symbolic Factors for Stochastic Volatility Forecasting"
authors: ["Sayan Dhan", "Selvaraju Natarajan"]
year: 2026
venue: "arXiv cs.LG (2612.03947)"
url: https://arxiv.org/abs/2612.03947
pdf_url: https://arxiv.org/pdf/2612.03947
pdf: 00-Inbox/papers/Dhan2026-VolSDEFactor-Learning-Symbolic-Factors-for-Stochastic-261203947.pdf
swept: 2026-12-04
posted: 2026-12-02
origin: daily sweep script
relevance: low
tags: []
---

# VolSDEFactor: Learning Symbolic Factors for Stochastic Volatility Forecasting

## Abstract (verbatim from arXiv)
Accurate financial volatility forecasts help investors assess market risk and make informed investment decisions. While symbolic factor discovery has advanced stock return prediction, its integration with stochastic volatility modelling remains less explored. We propose VolSDEFactor, a framework that integrates symbolic factor discovery with stochastic volatility forecasting. A grammar masked policy uses a shared structure aware Transformer to generate formulas conditioned on partial expressions, retained factors, and their fitted decoder coefficients. The discovered factors parameterize a local Ornstein-Uhlenbeck process whose analytic conditional moments yield forward volatility forecasts. The policy learns from improvements in cross-sectional forecasting performance after refitting trial factor pools. Empirically, VolSDEFactor achieves the highest mean IC and ICIR and the lowest QLIKE across four Chinese equity universes compared with ten baselines, while using 97% fewer formula discovery attempts and a 60% smaller factor pool capacity compared with recent symbolic alpha discovery baselines.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
