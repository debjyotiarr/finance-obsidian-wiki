---
type: literature
status: inbox
title: "Does News Sentiment Add to Return Forecasts? A Leakage-Controlled Walk-Forward Evaluation with Market-Aligned Labels"
authors: ["Sohom Mandal"]
year: 2026
venue: "arXiv q-fin.TR (2611.40394)"
url: https://arxiv.org/abs/2611.40394
pdf_url: https://arxiv.org/pdf/2611.40394
pdf: 00-Inbox/papers/Mandal2026-Does-News-Sentiment-Add-to-Return-261140394.pdf
swept: 2026-12-01
posted: 2026-11-30
origin: daily sweep script
relevance: medium
tags: []
---

# Does News Sentiment Add to Return Forecasts? A Leakage-Controlled Walk-Forward Evaluation with Market-Aligned Labels

## Abstract (verbatim from arXiv)
Does news sentiment help predict stock returns? This paper tests a simple idea on market data: add a causal headline-sentiment signal to a standard set of price-based features and check, under strict out-of-sample rules, whether next-day return forecasts improve. Sentiment is zero when there is no news and otherwise carried forward with exponential decay after a one-day publication lag, so it never uses future information. Using 4,843 headlines and daily prices for NVIDIA (NVDA) and JPMorgan Chase (JPM), every threshold, scaler and hyperparameter is fitted on training data only, and models are evaluated on expanding walk-forward windows against a random-walk forecast, a historical mean, AR(1), ridge regression and LightGBM. Over 476 out-of-sample days in 2019-2020, no model beats the zero-return forecast with statistical confidence on the pooled sample, and adding sentiment changes mean squared error by less than 0.6% in either direction (all p-values above 0.6). The only significant gain over the random walk is for NVDA with linear models, concentrated in the 2020 market crash. A long/short rule on the ridge forecasts earns a large return for NVDA over a short, unusual period but loses money for JPM. On a three-class market-impact label, a majority-class rule reaches 74% accuracy but only 0.33 balanced accuracy, showing why accuracy alone is misleading. The pipeline is short, fully reproducible, and ends with concrete extensions.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
