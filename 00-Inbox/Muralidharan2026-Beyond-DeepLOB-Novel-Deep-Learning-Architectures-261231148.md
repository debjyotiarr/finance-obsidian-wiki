---
type: literature
status: inbox
title: "Beyond DeepLOB: Novel Deep Learning Architectures for Mid-Price Prediction of Limit Order Book"
authors: ["Sreraman Muralidharan"]
year: 2026
venue: "arXiv cs.LG (2612.31148)"
url: https://arxiv.org/abs/2612.31148
pdf_url: https://arxiv.org/pdf/2612.31148
pdf: 00-Inbox/papers/Muralidharan2026-Beyond-DeepLOB-Novel-Deep-Learning-Architectures-261231148.pdf
swept: 2026-12-21
posted: 2026-12-18
origin: daily sweep script
relevance: high
tags: [microstructure, orderbook]
---

# Beyond DeepLOB: Novel Deep Learning Architectures for Mid-Price Prediction of Limit Order Book

## Abstract (verbatim from arXiv)
The prediction of short-term mid-price movements from the limit order book (LOB) data is a central problem in market microstructure. DeepLOB, a widely used reference architecture, processes LOB features through a shared convolutional pathway, without separate normalization of price and volume information, explicit conditioning on the instantaneous market state, or attention-based temporal aggregation. This paper investigates three novel architectures, each targeting one of these characteristics. Price volume separated LOB (PVSLOB) separates price, volume and derived features into independent streams with stream-specific normalization. Volatility gated LOB (VGLOB) conditions the learned representation on bid--ask spread and order book imbalance through feature-wise linear modulation. Sparse attention LOB (SAL) introduces sparse self-attention between the DeepLOB backbone and its recurrent layer. All models are evaluated on the FI-2010 dataset under a common protocol using seven training days, a three-day test set, prediction horizons of 10, 50 and 100 events, and three random seeds. We identify the models that perform the best across the three horizons. PVSLOB achieves the highest Macro-F1 of $92.41 \pm 0.12$ at the 100-event horizon, compared with $89.18 \pm 0.94$ for the baseline, while VGLOB achieves the largest improvement at the 10-event horizon.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Limit Order Book Shape as Signal]], [[Microstructure Noise and Price Discovery]].
