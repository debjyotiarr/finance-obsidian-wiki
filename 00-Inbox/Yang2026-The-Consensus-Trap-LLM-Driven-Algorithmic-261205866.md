---
type: literature
status: inbox
title: "The Consensus Trap: LLM-Driven Algorithmic Trading, Crowding, and Fragility in Digital Asset Markets"
authors: ["Yiyao Yang"]
year: 2026
venue: "arXiv stat.AP (2612.05866)"
url: https://arxiv.org/abs/2612.05866
pdf_url: https://arxiv.org/pdf/2612.05866
pdf: 00-Inbox/papers/Yang2026-The-Consensus-Trap-LLM-Driven-Algorithmic-261205866.pdf
swept: 2026-12-05
posted: 2026-12-03
origin: daily sweep script
relevance: medium
tags: [hft, intraday, microstructure, orderflow]
---

# The Consensus Trap: LLM-Driven Algorithmic Trading, Crowding, and Fragility in Digital Asset Markets

## Abstract (verbatim from arXiv)
Institutional traders increasingly deploy foundation large language models (LLMs) to parse real-time news and execute low-latency algorithmic strategies, yet shared model architectures risk synchronizing order flows across the market. Exploiting the public launch of GPT4 as an exogenous shock in a 24/7 digital asset market free of trading halts, we employ a triple-difference (DDD) design across 20 major digital assets, comparing news-intensive to news-sparse digital assets during acute information arrivals. We uncover a fundamental efficiency-fragility trade-off: while foundation LLMs compress effective bid-ask spreads and accelerate intraday price discovery during news shocks, they simultaneously trigger a 48.30% surge in intraday flash crash tail risk. Using explainable machine learning, including Extreme Gradient Boosting (XGBoost) and Shapley Additive Explanations (SHAP), along with non-parametric bootstrap mediation, we show that non-linear cross-asset algorithmic crowding mediates 47.22% of the tail-risk amplification, whereas granular order splitting acts as a benign liquidity-provision mechanism. At the systemic level, unsupervised regime-switching and network structure analyses reveal that AI-driven synchronization increases latent contagion-regime occupancy, intensifies cross-group return co-movement, and expands multi-asset co-crash breadth by 54.57%. These findings remain robust to macroeconomic confounders, placebo falsifications, and alternative microstructure specifications. Finally, a friction-adjusted out-of-sample backtest demonstrates that conditioning market-making exposure on real-time crowding signals substantially mitigates flash-crash drawdowns. Overall, model homogeneity in AI trading acts as a novel channel of endogenous systemic fragility, underscoring the need for crowding-aware risk controls.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Order Flow Imbalance]], [[Latency Arbitrage]], [[Intraday Momentum]], [[Bid-Ask Spread Decomposition]], [[Microstructure Noise and Price Discovery]].
