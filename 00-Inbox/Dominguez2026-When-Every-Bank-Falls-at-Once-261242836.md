---
type: literature
status: inbox
title: "When Every Bank Falls at Once: Common Shocks, Training Seeds, and Graph Attention in Bank-Stock Panels"
authors: ["Alejandro Rodriguez Dominguez"]
year: 2026
venue: "arXiv cs.LG (2612.42836)"
url: https://arxiv.org/abs/2612.42836
pdf_url: https://arxiv.org/pdf/2612.42836
pdf: 00-Inbox/papers/Dominguez2026-When-Every-Bank-Falls-at-Once-261242836.pdf
swept: 2026-12-29
posted: 2026-12-26
origin: daily sweep script
relevance: low
tags: []
---

# When Every Bank Falls at Once: Common Shocks, Training Seeds, and Graph Attention in Bank-Stock Panels

## Abstract (verbatim from arXiv)
Attention weights in graph neural networks are increasingly read as monitoring signals, yet the events a monitor exists to catch, such as a market-wide fall, often reach every node at once. This paper characterises how additive graph attention responds to such common shocks. We show that the response is governed by a single scalar determined by the trained attention weights and the direction of the shock. Under an exact common shift, its sign fixes whether attention concentrates or flattens, for a shift of any size and for every Schur-concave measure of concentration, while the magnitude of the response depends in addition on how attention mass is distributed across the regimes of the activation. Because training can reach either sign at comparable loss, independently trained models with similar forecasting error can read the same shock in opposite directions. We further show that divergence-based readouts depend on their reference distribution and need not follow concentration, derive a bound under which the results survive shocks that are only approximately common, and establish a contraction result for layer normalisation that offers an explanation for the weakening of the mechanism in the later blocks of deep networks. Preregistered tests on server metrics and bank-stock panels support the sign rule in shallow models and locate its limits in deep ones. The analysis yields a diagnostic that is computed from the weights before deployment, and it motivates validating attention-based monitors across shock directions, training seeds and network blocks rather than by average accuracy alone.

## Why staged
Auto-staged by the daily sweep (keyword filter, unreviewed). Possible related notes: no obvious match.
