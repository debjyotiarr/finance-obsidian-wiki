---
type: literature
status: inbox
title: "Model Order Selection for Overparameterized Hidden Markov Models"
authors: ["Ghaleb Khalil", "Tim Leung"]
year: 2026
venue: "arXiv stat.ML (2611.38469)"
url: https://arxiv.org/abs/2611.38469
pdf_url: https://arxiv.org/pdf/2611.38469
pdf: 00-Inbox/papers/Khalil2026-Model-Order-Selection-for-Overparameterized-Hidden-261138469.pdf
swept: 2026-12-01
posted: 2026-11-28
origin: daily sweep script
relevance: medium
tags: [orderbook]
---

# Model Order Selection for Overparameterized Hidden Markov Models

## Abstract (verbatim from arXiv)
In an overparameterized HMM, additional fitted states may be weakly occupied, behaviorally redundant, or unstable rather than representing new dynamics. Therefore, selecting the optimal number of hidden states requires distinguishing nominal states from genuinely distinct latent structure. We propose a novel method called the Behavioral-Complexity Model-Order Selection (BCMOS). It combines posterior state occupancy with a similarity measure that incorporates both emission and transition behaviors. The method yields an effective behavioral state count \(K_{\mathrm{BEH}}\) that is evaluated across candidate orders $K$ to form an effective-complexity curve and converted into a nominal model-order estimate using segmented regression and stability of the estimated breakpoint across a grid of behavioral weights. The diagnostic experiments and theoretical analysis identify scalar compression as an important limitation of the current procedure. Applying this methodology to the MSFT limit order book dataset, BCMOS selects a parsimonious interior order \(K=15\), while BIC attains its minimum at the upper candidate boundary \(K=30\). Overall, behavioral complexity provides a complementary perspective on HMM order selection by focusing on the emergence of distinct latent structure rather than likelihood improvement alone.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: [[Limit Order Book Shape as Signal]].
