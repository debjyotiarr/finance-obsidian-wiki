---
type: literature
status: inbox
title: "Implied Volatility Surface Forecasting Under Earnings-Driven Distribution Shift: Transfer from Ordinary Trading Days"
authors: ["Hyunoh Yeo", "Jaehoon Lee", "Seunghan Lee", "Jun Seo", "Junhyeok Kang", "Sungdong Yoo", "Minjae Kim", "Tae Yoon Lim", "Sangjun Han", "Dongwan Kang", "Hwanil Choi", "Soonyoung Lee", "Wonbin Ahn"]
year: 2026
venue: "arXiv cs.AI (2612.21344)"
url: https://arxiv.org/abs/2612.21344
pdf_url: https://arxiv.org/pdf/2612.21344
pdf: 00-Inbox/papers/Yeo2026-Implied-Volatility-Surface-Forecasting-Under-Earnings-261221344.pdf
swept: 2026-12-15
posted: 2026-12-14
origin: daily sweep script
relevance: medium
tags: [options]
---

# Implied Volatility Surface Forecasting Under Earnings-Driven Distribution Shift: Transfer from Ordinary Trading Days

## Abstract (verbatim from arXiv)
Forecasting models work when test days look like training days. For the implied-volatility surface this usually holds, since the surface changes little from one day to the next. The exception arrives on a schedule. An earnings announcement is known in advance, yet the surface response to it is a discontinuous change in the joint distribution over strikes and maturities. We measure that shift, forecast the shifted surface, and judge the forecast where options trade, against the quoted bid and ask. On 1,395 earnings transitions across 63 names drawn from a 319-underlying option corpus, models that are strong on ordinary days degrade $6.0$ to $7.9\times$ against matched non-event days of the same symbol and month. The model with the lowest ordinary-day error is the worst hit. Event-LoRA, a rank-8 adapter on a surface-sequence Transformer that is pretrained on pre-2022 market transitions and then frozen, comes in 22% under a linear regression fit on past earnings events, significant under two-way clustered tests and in each held-out year. It also beats a transfer-pretrained VAE+LSTM, the strongest deep comparator, with a margin that grows from 7% to 37% as event labels are cut tenfold. Tolerance to scarce labels comes from transfer, while the adapter matches full fine-tuning of the same backbone with $42\times$ fewer trainable weights. Repricing 155,206 held-out contracts at the realized spot, Event-LoRA prices closer to the market than the benchmark in units of the quoted spread, and no model places more prices inside the spread. Under a controlled counterfactual with fills at the quoted bid and ask, it lowers the break-even directional hit rate of a stated policy by 0.42 percentage points.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Implied Volatility Surface Dynamics]].
