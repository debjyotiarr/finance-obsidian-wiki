---
type: literature
status: inbox
title: "QuantCortex: Auditing Financial ML Backtests with Evaluation Contracts and Executable Checks"
authors: ["Jimmy Chan", "Kevin Lee"]
year: 2026
venue: "arXiv cs.LG (2611.39297)"
url: https://arxiv.org/abs/2611.39297
pdf_url: https://arxiv.org/pdf/2611.39297
pdf: 00-Inbox/papers/Chan2026-QuantCortex-Auditing-Financial-ML-Backtests-with-261139297.pdf
swept: 2026-12-01
posted: 2026-11-29
origin: daily sweep script
relevance: low
tags: [execution]
---

# QuantCortex: Auditing Financial ML Backtests with Evaluation Contracts and Executable Checks

## Abstract (verbatim from arXiv)
Portfolio backtests turn model decisions into returns through assumptions about trading, cash income, and costs. We examine how these assumptions shape model comparisons while using the same prices and portfolio decisions in each accounting comparison. QuantCortex separates portfolio construction from execution and valuation. Under baseline accounting, new holdings begin earning returns after execution. We study a fund rotation strategy and compare gradient boosting with simple trading rules across sector and country funds. Both studies revisit market histories available during development. Crediting a new allocation with returns from before execution can improve or worsen apparent performance and reverse strategy rankings. Cash income, trading costs, and the model seed also influence the comparisons. The rotation strategy's arithmetic decomposition traces its shortfall in mean return relative to cash to allocation and trading costs that outweigh positive contributions from passive exposure and exposure timing. Resampling consecutive dates together gives pointwise intervals for accounting effects, conditional on each study's models, portfolio decisions, and seeds. Interpreting a model's performance begins with the rules that translate its decisions into holdings and returns.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Optimal Execution (Almgren-Chriss)]].
