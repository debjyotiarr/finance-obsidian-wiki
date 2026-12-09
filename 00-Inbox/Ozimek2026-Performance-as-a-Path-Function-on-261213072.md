---
type: literature
status: inbox
title: "Performance as a Path: Function-on-Scalar and Scalar-on-Function Regression for Comparing Trading-Strategy Backtest Paths"
authors: ["Krzysztof Ozimek"]
year: 2026
venue: "arXiv q-fin.ST (2612.13072)"
url: https://arxiv.org/abs/2612.13072
pdf_url: https://arxiv.org/pdf/2612.13072
pdf: 00-Inbox/papers/Ozimek2026-Performance-as-a-Path-Function-on-261213072.pdf
swept: 2026-12-09
posted: 2026-12-08
origin: daily sweep script
relevance: low
tags: []
---

# Performance as a Path: Function-on-Scalar and Scalar-on-Function Regression for Comparing Trading-Strategy Backtest Paths

## Abstract (verbatim from arXiv)
Standard - or more modern, probabilistic - strategy evaluation compresses an entire backtest into a handful of scalar statistics (performance measures), or random variables built around them, discarding information about a strategy's own performance trajectory, and about how two strategies' performance paths co-evolve conditionally on a scalar- or path-valued regressor. This paper introduces a path-based framework for comparing trading-strategy performance using functional data analysis (FDA), implemented through function-on-scalar regression (FoSR) and scalar-on-function regression (SoFR). We demonstrate it on the reference-relative performance paths of three illustrative long/flat strategies - a model-driven entry rule, an uninformed random baseline, and a buy-and-hold reference - simulated over a five-year S&P 500/SPY holdout and cut into 62 non-overlapping windows. FoSR regresses each window's whole reference-relative performance curve on the reference's own within-window maximum drawdown; SoFR regresses each window's end-of-window performance on the reference's own within-window cumulative-return curve. Across both regressions and two complementary path-summary statistics (signed mean and root-mean-square), the uninformed single-seed random strategy is consistently 2.4-3.0x more reactive to reference-path conditions than the model-driven strategy - a contrast invisible to endpoint statistics alone. The exercise is offered as a demonstration of a novel path-based strategy-assessment methodology, not as a claim of validated trading skill.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
